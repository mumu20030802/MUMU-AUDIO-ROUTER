# MUMU AUDIO ROUTER

**L/R Swap** — Windows 左右声道互换音频路由控制面板。

本仓库仅用于发布安装程序，不公开源代码。

## 下载安装

[下载 MUMU AUDIO ROUTER v1.0.2 安装程序（Setup.exe）](https://github.com/mumu20030802/MUMU-AUDIO-ROUTER/releases/download/v1.0.2/MUMU-AUDIO-ROUTER-v1.0.2-Setup.exe)

- 文件名：`MUMU-AUDIO-ROUTER-v1.0.2-Setup.exe`
- 大小：约 200 MB（单文件安装器，内嵌 .NET 8 运行时、VB-CABLE 官方驱动包与 Microsoft WebView2 引导程序）
- SHA-256：`6AB94942978C89180A8FCC1CE3F618E7D7E035BBFDEC851C0C121D774E4DAB24`
- 系统要求：Windows 10/11 x64，管理员权限；无需预装 .NET

## v1.0.2 版本说明

- 控制面板、安装器、卸载器与应用列表版本统一为 **v1.0.2**
- 控制面板底部“用户须知”右侧新增 **关于**，显示版本号和开源组件引用
- **WDM-KS 直通优先**：支持的输出设备继续按取音源的实际设备格式原样转发，不重采样、不转换位深
- **WASAPI 兼容输出**：没有匹配 WDM-KS 输出的 USB DAC（例如钰龙）会出现在“最终输出设备”列表中，并带“（WASAPI 兼容）”标记
- **自动软件重采样**：WASAPI 兼容模式会把音频重采样到最终输出端点在 Windows 中的采样率，再交给 Windows 共享音频引擎。取音源 48000 Hz、DAC 44100 Hz 或 96000 Hz 等不同采样率也可以直接使用，不需要先把两端改成相同采样率
- **关闭窗口不停止交换**：最小化、点击关闭按钮或按 Alt+F4 只把控制面板收起到托盘，L/R Swap 与音频路由继续工作。需要真正退出时，右键托盘图标选择“退出并释放虚拟声卡”，程序会停止音频引擎、隐藏虚拟声卡相关端点并恢复原来的默认物理输出
- 控制面板进程被强制结束时，后台会在租约约 5 秒超时后自动完成释放；再次打开控制面板会自动重新接管
- 自定义安装位置、自动创建 `MUMU AUDIO ROUTER` 文件夹；如果所选位置的同名文件夹已被其他文件占用，会自动改用其中的 `Program` 子文件夹
- 安装器、卸载器采用深色 Liquid Glass 界面；卸载器自动寻找安装位置，无需手动选择
- 修复 DWM 合成透明命中测试（整窗点击穿透）；支持窗口自由拖动与置顶图钉

## 安装步骤

1. 双击 `MUMU-AUDIO-ROUTER-v1.0.2-Setup.exe`。
2. 在 Windows 用户账户控制（UAC）提示中选“是”。
3. 在“安装位置”选择上级文件夹，可点击“选择文件夹…”。界面会显示“实际安装目录”。
   - 默认安装到 `C:\Program Files\MUMU AUDIO ROUTER`
   - 安装器会自动检查/安装 VB-CABLE 与 WebView2 Runtime，注册并启动后台服务 `Mm3aLrSwapSvc`，创建桌面、开始菜单与登录启动快捷方式
4. 点击“开始安装”，等待完成。安装完成后会自动启动控制面板。
5. 在控制面板的“设备选择”中确认取音源、应用输出入口和最终输出设备，点击“应用变更”。

## 设备怎么选

| 项目 | 推荐选择 |
| --- | --- |
| 虚拟声卡取音源 | `CABLE Output (VB-Audio Point)` |
| 应用输出入口 | `MUMU AUDIO Input (VB-Audio Virtual Cable)`；未改名的机器显示为 `CABLE Input (VB-Audio Virtual Cable)` |
| 最终输出设备 | 普通 WDM-KS 设备直接选择；只有 WASAPI 兼容选项的 DAC（如钰龙）选择带 `（WASAPI 兼容）` 的条目 |

- 钰龙等没有 WDM-KS 输出的 DAC：在“最终输出设备”里选择“（WASAPI 兼容）”条目即可。软件会自动把 48000 Hz 等取音源采样率转换到钰龙在 Windows 中的采样率。
- 如果某个音乐软件单独把输出设成了钰龙，它会绕过本软件。请在该软件的音频设置或 Windows 设置 → 系统 → 声音 → 音量合成器中，把输出改为“默认”或 `MUMU AUDIO Input (VB-Audio Virtual Cable)`；同时建议关闭钰龙的独占模式（声音控制面板 → 播放 → 钰龙 → 属性 → 高级 → 取消“允许应用程序独占控制该设备”）。

## 关闭、最小化与退出

- **最小化 / 关闭窗口 / Alt+F4**：只隐藏到托盘，左右声道互换继续工作。
- **完全退出并恢复设备**：右键托盘 MUMU 图标 → **退出并释放虚拟声卡**。后台会停止音频流、隐藏 VB-CABLE 的虚拟端点，并把默认输出还给接管前的物理设备。
- 再次打开控制面板会自动接管并恢复路由。
- 如果界面进程崩溃或被强制结束，约 5 秒后后台租约失效并自动恢复默认输出。

## 一键卸载

- 开始菜单 → **卸载 L-R Swap** → 点击“一键卸载”
- 或：Windows 设置 → 应用 → 已安装的应用 → **MUMU AUDIO ROUTER** → 卸载
- 卸载器会自动寻找安装位置，不需要手动选择
- 默认保留 VB-CABLE 虚拟声卡与开关设置；可勾选“同时卸载 VB-CABLE 虚拟声卡驱动（需要重启）”或“同时删除开关设置与日志”
- 卸载会停止后台服务、恢复默认音频路由，并删除程序文件、快捷方式和应用列表项

## 功能

- L/R Swap 主开关与托盘控制（托盘图标右下角蓝点 = 交换开启，灰点 = 原样直通）
- 三段设备路由：虚拟声卡取音源 → 应用输出入口 → 最终输出设备
- WDM-KS 输出按输入源实际设备格式直通；WASAPI 兼容输出使用独立 WDM-KS 输入流与 WASAPI 输出流，并在需要时进行线性插值重采样
- 深色 / 浅色 Liquid Glass 主题、自由移动窗口、置顶图钉
- “关于”弹窗记录版本号与开源引用：
  - NAudio 2.2.1 — MIT · Mark Heath
  - PortAudio V19 — MIT · Ross Bencina / Phil Burk
  - .NET 8 / Windows Desktop Runtime — MIT · Microsoft
  - System.ServiceProcess / System.IO.Pipes — MIT · Microsoft
  - 第三方组件：Microsoft Edge WebView2、VB-CABLE Virtual Audio Cable（VB-Audio Software）

## 音频格式边界

- WDM-KS 路径按输入端点实际设备格式原样转发，不重采样、不转换位深。
- WASAPI 兼容路径会把音频重采样到输出端点在 Windows 中的采样率，随后交给 Windows 共享混音器；还可能发生格式转换，因此不承诺 bit-perfect。
- Q: 软件能读取每个播放软件原始文件各自的采样率/位深吗？ A: 不能。普通 Windows 共享输出在进入虚拟声卡之前已被混音器统一格式；只有播放器明确使用 WASAPI 独占/ASIO 到虚拟设备等特定条件才可能保留其原生格式。

## 发布内容

当前 Release 仅提供安装程序 `MUMU-AUDIO-ROUTER-v1.0.2-Setup.exe`，不提供源代码或源码压缩包。完整免责声明与设备设置请安装后在控制面板中查看“用户须知”和“关于”。

- 安装程序未做数字签名。首次运行如出现“Windows 已保护你的电脑”，请点“更多信息”→“仍要运行”。
- 安装 VB-CABLE 后若虚拟音频端点没有立即出现，请重启 Windows 后等待几秒再试。
- 再次运行安装器可覆盖升级，并保留现有设备选择与开关状态。
