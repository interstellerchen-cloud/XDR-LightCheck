<p align="center"><img src="icon.png" width="96" alt="XDR LightCheck"></p>

# XDR LightCheck · 环境光助手

Windows 11 x64 上的 **Apple Studio Display XDR（2026）** 双环境光传感器检测工具。提供简体中文界面，适配不同显示缩放比例。无需安装 Display Companion。

**[下载 Windows 测试版和 SHA-256 校验值](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/tag/v1.2.0-beta.1)**

此仓库提供程序和使用说明。程序尚未进行代码签名。驱动修复和回退仍在测试中，尚未完成本版本在真实 XDR 上的端到端验证。建议先检测，读数正常时无需修复。

![双路读数示例，使用模拟数据](preview.png)

*图为模拟数据。点击「重新检测」获取新的读数。*

## 使用方法

1. 保持显示器的 USB 数据连接，完全退出 Display Companion 和其他可能占用传感器的程序。首次运行使用普通用户权限。
2. 从上方版本页下载 **XDR-LightCheck.exe**，核对 SHA-256 后打开。启动只检测，不会自动更换驱动。
3. 查看两路照度及平均值。若未检测到接口，检查 USB 数据线。若提示访问失败，先排查程序占用。只连接一台目标 XDR 再进行修复。
4. 只有符合已识别的故障条件时才使用「修复驱动」。阅读确认提示后自行决定是否授予管理员权限。如系统要求重启，请先保存工作，正常重启后重新检测。
5. 如需排查，可通过「查看记录」或「导出记录」查看详情。记录保存在本机，对外分享前请检查是否包含私人信息。

## 修复范围与风险

- 仅处理 USB VID 05AC、PID 1116 的 MI_08 环境光接口。全新修复要求系统 input.inf、HidUsb、Code 10 和未注册接口 GUID 等条件同时满足。普通 Studio Display、Pro Display XDR 和其他品牌不适用。
- 修复会记录原驱动绑定信息，为该设备实例选择 Windows 自带的 WinUSB，注册传感器接口并请求重启该接口。更改会保留，可能影响使用原 HID 驱动的其他软件。程序不附带第三方驱动，不会主动重启电脑。
- 修复过程中请勿拔线或关机。中断后请在同一台电脑上重新连接原设备，再次检测。仅对本工具记录且状态匹配的实例提供继续或回退。恢复原驱动后可能重新出现 Code 10。若无法验证恢复结果，请停止操作并保存记录。

## English

XDR LightCheck is a standalone Windows 11 x64 diagnostic utility for the two ambient light sensors on the 2026 Apple Studio Display XDR. The interface is in Simplified Chinese. This unsigned beta has not completed end-to-end hardware validation. Start without elevation and close other sensor utilities first. If readings are available, no repair is needed.

Optional repair changes the matching MI_08 device instance from a failing HID driver to inbox WinUSB and registers an interface. This persistent change requires administrator approval and may affect other HID clients. Restoring the original driver may bring back Code 10. Keep the display connected during repair.

XDR LightCheck is an independent utility and is not affiliated with Apple or Microsoft.
