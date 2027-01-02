<p align="center"><img src="icon.png" width="88" alt="Display SensorCheck"></p>

# Display SensorCheck · 环境光助手

Windows 11 x64 · Apple Studio Display XDR (2026)

**[在 GitHub 下载正式版 · Download the latest release](https://github.com/interstellerchen-cloud/XDR-LightCheck/releases/latest)**

在 Assets 中选择 Display-SensorCheck 开头的 ZIP，解压后运行 Display-SensorCheck.exe。GitHub 自动生成的 Source code 压缩包不含可运行程序。原 XDR LightCheck 已更名，仓库地址保持不变。

### 使用说明

1. 先退出 Display Companion（包括托盘）。连接显示器的 USB 数据通道，启动助手。重新检测只读取设备状态。
2. 查看前后两路照度及平均值。读数正常时点击「完成」，无需常驻。可展开「传感器详情」查看色度坐标。
3. 仅当检测到符合条件的环境光接口故障时选择「启用环境光读取」。启用和恢复驱动需要管理员授权。当前程序未签名，Windows 可能提示未知发布者，请核对发布页上的 ZIP SHA-256。
4. 助手记录原驱动绑定并为该屏的 MI_08 接口配置 Windows 自带的 WinUSB。更改会保留，可能影响其他通过 HID 访问此接口的应用。记录并非完整系统备份。操作期间请勿拔线或关机。
5. 如需撤销，在原电脑连接同一台显示器，退出占用传感器的程序，选择「恢复原驱动」。恢复后原有 Code 10 可能重现。如 Windows 要求重启，保存工作后重启并重新检测。遇到问题可导出记录，分享前请检查内容。

仅适用于 2026 款 Studio Display XDR 的环境光接口。普通版无需使用。此版本不修改方向驱动或硬件参考模式。

### English

Use the download link above and extract the Display-SensorCheck ZIP from Assets. Exit Display Companion, including its tray process. Run Display-SensorCheck.exe and rescan. If both readings are available, select Done. No background process is required.

Only enable reading for an eligible MI_08 failure. Enabling and restoring require administrator consent. The unsigned app may show an unknown publisher. Verify the ZIP checksum on the release page. The tool records the original binding and configures the Windows WinUSB driver for the light interface. This persists and may affect other HID apps. The record is not a full backup. Keep the display connected throughout. To undo, close other sensor apps and restore the driver on the same computer and display. Code 10 may return. Restart Windows if prompted. Review exported logs before sharing.

Independent utility. Not affiliated with Apple or Microsoft.
