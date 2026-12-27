# 07 · 安装 Magisk 获取 root

前面 [05](05-Magisk修补boot.md) 只做了「boot 分区注入」，Magisk 的真正管理界面还没装。这一步才是 root 闭环。

## 关键结论先讲

> 🔴 **Magisk 必须装成普通应用，塞进 `system/app` 会导致 root 完全失效。**
> 实测两次都失败：授权弹窗不出现、「超级用户」页面灰色。

原因：Magisk 的授权机制依赖 `/data/adb` 下的运行时状态和 zygote 注入时序，作为 system 预装应用启动路径不对，守护进程起不来。

## 前置：清掉 system 里残留的 Magisk

如果第 [04](04-注入APK到system.md) 步把 `magisk.apk` 也一起塞进了 `system/app`，必须先删掉它——只要 `system/app/magisk.apk` 还在，包就会一直带系统应用标记，Magisk App 会弹：

```
异常状态
Magisk 不支持安装为系统应用，请还原为用户应用。
```

只要 [05](05-Magisk修补boot.md) 的 boot 已打好补丁、`su` 可用，**不用重刷整个 system**，root shell 直接删即可：

```bash
adb shell "su -c 'mount -o rw,remount /system && rm -f /system/app/magisk.apk && sync && mount -o ro,remount /system && reboot'"
```

重启后 `logcat` 会出现 `Updated system package + com.topjohnwu.magisk no longer exists; revoking system privileges`，系统应用标记被撤销（`dumpsys package com.topjohnwu.magisk` 的 `flags=` 里不再有 `SYSTEM`）。

## 操作步骤

### 1. adb install 装成普通应用

此时 adb 已解封（见 [06](06-解封adb.md)），可以直接装：

```bash
adb install -r Magisk-v25.2.apk
```

> 阿里阉割了「安装未知来源应用」的 UI 入口，但**系统级 `adb install` 不受这个限制**。这也是必须先解封 adb 的原因。

### 2. 首次打开，按提示「修复运行环境」

打开 Magisk，会提示：

```
需要修复运行环境
需要一些额外的安装才能使 Magisk 正常工作。完成后自动重启，是否继续？
```

点「确定」——25.2 直接走 **「直接安装（推荐）」** 并提示「设备将在 5 秒后重启」，不再有安装方式选择页。

### 3. 等待自动重启

Magisk 会自己完成 boot 修补链路的收尾并重启设备。**重启后不要慌，第一次会比较慢。** 重启完成后 `/data/adb/magisk` 下才会出现 `magisk32`、`magiskboot` 等二进制（修复前是空目录）。

### 4. 验证 root

重启后：

```bash
adb shell su -c id
```

如果返回：

```
uid=0(root) gid=0(root) groups=0(root)
```

说明 Magisk daemon 正常。

如果返回 `Permission denied`，**大概率不是失败**，而是 Magisk 默认不给 adb 授权：

### 5. 打开 ADB 的超级用户权限（必须手动做）

在设备上操作：

1. 打开 **Magisk** → 右上角 **齿轮（设置）**
2. 找到 **「超级用户访问权限」**（Superuser Access）——25.2 默认已是 **「应用和 ADB」**，确认一下即可；若是「仅应用程序」就改成「应用和 ADB」
3. 顺便把 **「请求超时」** 调长一点：默认 10 秒，改成 **30 秒**（设置页里在「超级用户」分组下）

改完再跑一次 `adb shell su -c id` —— 如果之前不是「应用和 ADB」，此时设备上可能会弹授权框，点**允许**即可。

> 这一步是很多人卡住的地方：以为 root 没成功，其实是 Magisk 的默认策略不给 adb。

### 6. 用权限狗验证 root 链路

打开 **权限狗** → 切到 root 模式 → 会弹 Magisk 授权 → **允许** → 能正常读取权限列表即闭环成功。

## ⚠️ 必踩的坑：smartapp 强杀非白名单应用

Magisk 变成普通用户应用后，打开约 25 秒会被系统强杀（App 消失、自动切回桌面）。logcat 特征：

```
SystemForceStopReceiver: systemLaunchForceStopApp pkgName=com.topjohnwu.magisk
SystemForceStopReceiver: systemLaunchForceStopApp getWhiteList no contains com.topjohnwu.magisk
SystemForceStopReceiver: killProcessByPackagename, processName=com.topjohnwu.magisk
ActivityManager: Force stopping com.topjohnwu.magisk appid=10041 user=0: from pid 880
```

元凶是 `com.alibaba.ailabs.genie.smartapp` 的组件 `com.alibaba.ailabs.comm.receiver.SystemLaunchForceStopReceiver`：对不在白名单里的应用执行强制停止（第 04 步注入的三方 APK 因为是系统应用不受它管，Magisk 装成普通应用后才会中招）。白名单在加密的 `.orange` 配置里改不了，而这个包是 HOME 候选（`genieboot.activity.BootHomeActivity`）不能冻结。

解法：禁用这个接收器组件。`pm disable` 被阿里阉割，只能改 `/data/system/users/0/package-restrictions.xml` 里 smartapp 的条目：

```xml
<pkg name="com.alibaba.ailabs.genie.smartapp" ceDataInode="-4294677450" enabled="1">
    <disabled-components>
        <item name="com.alibaba.ailabs.comm.receiver.SystemLaunchForceStopReceiver" />
    </disabled-components>
</pkg>
```

改法沿用 [09 · 开机循环救援](09-开机循环救援.md) 的原地覆盖流程（`stop zygote` → 备份 → `cat` 原地覆盖 → 校验 → 重启）：

```bash
adb shell "su -c 'stop zygote'"
# 本地改好 XML 后送入设备（/data/local/tmp 对 shell 不可写，用 su 重定向；adb push 偶发 protocol fault）
adb shell "su -c 'cat > /data/local/tmp/pr.new.xml'" < package-restrictions.new.xml
adb shell "su -c 'cp /data/system/users/0/package-restrictions.xml /data/local/tmp/pr.orig.xml && cat /data/local/tmp/pr.new.xml > /data/system/users/0/package-restrictions.xml && grep -q SystemLaunchForceStopReceiver /data/system/users/0/package-restrictions.xml && sync && reboot'"
```

重启后验证（`dumpsys` 应列出已禁用组件）：

```bash
adb shell "dumpsys package com.alibaba.ailabs.genie.smartapp | grep -A2 disabledComponents"
# disabledComponents:
#   com.alibaba.ailabs.comm.receiver.SystemLaunchForceStopReceiver
```

> 推送 XML 注意字节：`su -c 'cat 文件'` 经 `adb exec-out` 读出会带 CRLF 转换；要精确比对时先 `su cp` 到 `/sdcard/` 再 `adb exec-out cat`（不经 su 无转换）。

## 失败排查

| 现象 | 原因 | 处理 |
|---|---|---|
| 启动弹「异常状态：Magisk 不支持安装为系统应用」 | `/system/app/magisk.apk` 还在（第 04 步注入残留） | 按「前置」root shell 删掉系统包并重启 |
| 提示需要修复环境但点不动 | Magisk 装在 system 里 | 按「前置」删掉 system 包，改用 adb install |
| 打开约 25 秒后被强杀、切回桌面 | `smartapp` 白名单看门狗 `SystemLaunchForceStopReceiver` | 按「必踩的坑」禁用该接收器组件 |
| `su` 一直 Permission denied | 超级用户访问权限只给了「应用程序」 | 按上面第 5 步改设置 |
| 授权弹窗从不出现 | Magisk daemon 未运行 | 检查 `ps \| grep magisk`；必要时「修复运行环境」重做 |
| 操作中被「服务未开通 / 短信登录」页打断 | 阿里 `com.gitv.tv.gvp` 不定期自弹抢焦点 | 按 HOME 回桌面再切回 Magisk 即可 |
| 开机后 Magisk 图标消失 | `/data` 被清 | root 还在（boot 分区），重装 APK 即可 |

## root 之后能做什么

- 冻结 / 卸载预装（见 [08](08-系统优化-冻结预装.md)）
- 读写 `/data`、`/system`
- 直接修 `/data/system` 下的框架状态文件（见 [09](09-开机循环救援.md)）
- 装 Magisk 模块（开机脚本，例如自动拉起第三方桌面）

---

下一步 → [08 · 系统优化：冻结预装](08-系统优化-冻结预装.md)
