<p align="center"><img src="icon.png" width="96" alt="XDR LightCheck"></p>

# XDR LightCheck · 环境光助手

**Windows 11 x64 · Apple Studio Display XDR (2026)**

Check both ambient light sensors and diagnose MI_08 driver failures. [English instructions](#english)

独立检测两路环境光传感器，显示照度及平均值，针对特定驱动故障提供修复。无需安装 Display Companion。

**[1.3 Beta 2](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/tag/v1.3.0-beta.2)**　[下载程序 / EXE](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/download/v1.3.0-beta.2/XDR-LightCheck.exe) · [ZIP](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/download/v1.3.0-beta.2/XDR-LightCheck-1.3-Beta2.zip) · [SHA-256](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/download/v1.3.0-beta.2/SHA256.txt)

**Language**　English · 简体中文 · 繁體中文 · Deutsch · Français · Español · Português (Brasil) · Português (Portugal) · 日本語 · 한국어

## 使用方法

1. 保留一台目标 XDR 的 USB 数据连接。完全退出 Display Companion 和其他传感器工具，收起至托盘仍会运行。
2. 下载 EXE 或解压 ZIP，核对程序的 SHA-256 后以普通用户身份打开。启动只检测，不会自动更换驱动。
3. 默认跟随 Windows 显示语言，无法匹配时使用英语。点击右上角固定的 **Language** 切换语言，程序会记住选择。选择「跟随系统」可恢复自动识别。
4. 读数是检测时的快照。点击「重新检测」更新。**两路读数正常就无需修复。** 找不到接口时检查 USB 数据连接，访问失败时先排查其他软件占用。
5. 如需排查，使用「查看记录」或「导出记录」。记录保存在本机，分享前请检查个人信息。

![中文版，模拟读数](preview-1.3-zh-CN.png)

## 修复前请阅读

- 本测试版未签名，实机修复和回退尚未完成端到端验证。仅适用于上述 XDR，不适用于普通 Studio Display、Pro Display XDR 或其他品牌。
- 仅在工具确认符合条件时选择「修复驱动」。首次修复要求 USB VID 05AC、PID 1116、MI_08、系统 input.inf、HidUsb、Code 10 且接口 GUID 未注册。请先阅读确认提示，更改驱动需要管理员权限。
- 工具记录原驱动绑定信息，切换到 Windows 自带的 WinUSB，注册接口并请求重启该接口。记录并非完整备份。更改会保留，可能影响其他 HID 应用。工具不附带第三方驱动。
- 操作中请勿拔线或关机。若提示重启，请保存工作，正常重启后重新检测。中断后请在原电脑连接原设备，仅在记录与状态匹配时继续或恢复驱动。恢复后可能再次出现 Code 10。无法验证时请停止操作并保存记录。

## English

1. Connect one target XDR with USB data. Fully quit Display Companion and other sensor utilities, including tray apps.
2. Download the EXE or extract the ZIP. Verify the EXE against the SHA-256 file and run as a standard user. Startup only scans.
3. The app follows the Windows display language and falls back to English. The **Language** button stays in English in every locale. Your choice is saved. Select the system option to resume automatic selection.
4. Select **Scan again** for a fresh snapshot. **No repair is needed if both readings are available.** Check USB data connectivity for a missing interface and close competing apps for access errors. Review local logs for personal information before sharing.

![English interface with simulated readings](preview-1.3-en-US.png)

### Before changing drivers

This unsigned beta targets only the 2026 Studio Display XDR. End-to-end hardware repair and rollback testing is pending. Initial repair requires USB 05AC:1116 MI_08 with input.inf, HidUsb, Code 10 and no registered interface GUID.

Read the confirmation before approving administrator access. Repair records the original binding, selects Windows’ built-in WinUSB, registers the interface and requests an interface restart. The record is not a full backup. Changes persist and may affect other HID clients. No third-party drivers are bundled.

Do not unplug or power off during repair. If prompted, restart Windows and scan again. After interruption, reconnect the same device to the same PC. Continue or restore only with a matching record and device state. Restoring the original driver may bring back Code 10. If verification fails, stop and save the log.

Independent utility, unaffiliated with Apple or Microsoft.
