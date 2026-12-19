# MUMU AUDIO ROUTER

**L/R Swap** — Windows 左右声道互换音频路由控制面板。

本仓库仅用于发布安装程序，不公开源代码。

## 下载安装

[下载 MUMU AUDIO ROUTER v1.0.1 安装程序（Setup.exe）](https://github.com/mumu20030802/MUMU-AUDIO-ROUTER/releases/download/v1.0.1/MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe)

- 文件名：`MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe`
- 大小：约 106 MB（单文件安装器，内嵌 .NET 运行时、VB-CABLE 驱动包与 WebView2 引导程序）
- SHA-256：`C9321954B27A72D7EE88F9DB699E2BC75336B70CCB11D4E7D6BFC7ED4DBA9F30`

## 安装

1. 双击 `MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe`。
2. 在 Windows 用户账户控制（UAC）提示中选“是”。
3. 等待安装完成。安装器会自动安装到 `C:\Program Files\LR-Swap`，注册后台服务 `Mm3aLrSwapSvc`，创建桌面、开始菜单与登录启动快捷方式，并打开控制面板。
4. 在控制面板的“设备选择”中确认取音源、应用输出入口和最终输出设备，点击“应用变更”即可使用。

说明：

- 需要 Windows 10/11 x64 和管理员权限。
- 再次运行安装器可覆盖升级，并保留现有设备选择与开关状态。
- 安装程序未做数字签名。首次运行如出现“Windows 已保护你的电脑”，请点“更多信息”→“仍要运行”。
- 首次安装 VB-CABLE 后若虚拟音频端点尚未出现，请重启 Windows 后等待几秒再试。

## 功能

- L/R Swap 主开关与托盘控制
- 虚拟声卡取音源 → 应用输出入口 → 最终输出设备的三段路由
- WDM-KS 按所选输入端点设备格式原样转发，不重采样、不转换编码
- 深色 / 浅色 Liquid Glass 主题、自由拖动、置顶图钉

> 发布版本号 v1.0.1；控制面板内部版本为 v1.8.2。安装程序未附源代码。