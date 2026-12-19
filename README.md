# MUMU AUDIO ROUTER

**L/R Swap** — Windows 左右声道互换音频路由控制面板。

本仓库仅用于发布安装程序，不公开源代码。

## 下载安装

[下载 MUMU AUDIO ROUTER v1.0.1 安装程序（Setup.exe）](https://github.com/mumu20030802/MUMU-AUDIO-ROUTER/releases/download/v1.0.1/MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe)

- 文件名：`MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe`
- 大小：约 200 MB（单文件安装器，内嵌 .NET 8 运行时、VB-CABLE 官方驱动包与 Microsoft WebView2 引导程序）
- SHA-256：`B434847AA4210DEDC9708C5E7AAEF50284A2C3714DD6334EB88CD93BC1DD29B9`
- 系统要求：Windows 10/11 x64，管理员权限；无需预装 .NET

## 本版更新（v1.0.1）

- 控制面板、安装器、卸载器与应用列表版本统一为 **v1.0.1**
- 控制面板底部“用户须知”右侧新增 **关于**，显示版本号与开源组件引用
- 安装位置可自定义：选择上级文件夹后自动创建 `MUMU AUDIO ROUTER` 子文件夹，并实时显示实际安装目录
- 如果所选位置下已有的 `MUMU AUDIO ROUTER` 文件夹被其他文件占用，会自动改用其中的 `Program` 子文件夹，不覆盖已有文件
- 安装器改为纯图形界面，不再弹出黑色命令行窗口；内置 VB-CABLE 官方驱动包与 WebView2 引导程序
- 安装器、卸载器采用深色 Liquid Glass 界面；卸载器自动寻找安装位置，无需手动选择
- 修复 DWM 合成透明命中测试（点击穿透）；支持窗口自由拖动与置顶图钉

## 安装步骤

1. 双击 `MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe`。
2. 在 Windows 用户账户控制（UAC）提示中选“是”。
3. 在“安装位置”选择上级文件夹，可点击“选择文件夹…”。界面会显示“实际安装目录”。
   - 默认安装到 `C:\Program Files\MUMU AUDIO ROUTER`
   - 进入安装目录后，安装器会自动检查/安装 VB-CABLE 与 WebView2 Runtime，注册并启动后台服务 `Mm3aLrSwapSvc`，创建桌面、开始菜单与登录启动快捷方式
4. 点击“开始安装”，等待完成。安装完成后会自动启动控制面板。
5. 在控制面板的“设备选择”中确认取音源、应用输出入口和最终输出设备，点击“应用变更”即可使用。

说明：

- 再次运行安装器可覆盖升级，并保留现有设备选择与开关状态。
- 安装程序未做数字签名。首次运行如出现“Windows 已保护你的电脑”，请点“更多信息”→“仍要运行”。
- 安装 VB-CABLE 后若虚拟音频端点没有立即出现，请重启 Windows 后等待几秒再试。

## 一键卸载

- 开始菜单 → **卸载 L-R Swap** → 点击“一键卸载”
- 或：Windows 设置 → 应用 → 已安装的应用 → **MUMU AUDIO ROUTER** → 卸载
- 卸载器会自动寻找安装位置，不需要手动选择
- 默认保留 VB-CABLE 虚拟声卡与开关设置；可勾选“同时卸载 VB-CABLE 虚拟声卡驱动（需要重启）”或“同时删除开关设置与日志”
- 卸载会停止后台服务、恢复默认音频路由，并删除程序文件、快捷方式和应用列表项

## 功能

- L/R Swap 主开关与托盘控制（托盘图标右下角蓝点 = 交换开启，灰点 = 原样直通）
- 三段设备路由：虚拟声卡取音源 → 应用输出入口 → 最终输出设备
- 按所选输入端点实际设备格式使用 WDM-KS 转发，不重采样、不转换编码
- 深色 / 浅色 Liquid Glass 主题、自由移动窗口、置顶图钉
- “关于”弹窗记录版本号与开源引用：
  - NAudio 2.2.1 — MIT · Mark Heath
  - PortAudio V19 — MIT · Ross Bencina / Phil Burk
  - .NET 8 / Windows Desktop Runtime — MIT · Microsoft
  - System.ServiceProcess / System.IO.Pipes — MIT · Microsoft
  - 第三方组件：Microsoft Edge WebView2、VB-CABLE Virtual Audio Cable（VB-Audio Software）

## 音频格式边界

服务在自身处理阶段按所选输入端点的实际设备格式原样转发，不主动重采样或改变位深。Windows 混音器、VB-CABLE 及设备驱动仍可能带来延迟、共享混音或内部转换；本软件不承诺全链路 bit-perfect，也未实现“每个应用独立原生格式端到端不变”。

## 发布内容

当前 Release 仅提供安装程序 `MUMU-AUDIO-ROUTER-v1.0.1-Setup.exe`，不提供源代码或源码压缩包。完整免责声明请安装后在控制面板中查看“用户须知”。
