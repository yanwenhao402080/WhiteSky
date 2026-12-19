# 白昼微风 · WhiteSky

![白昼微风五人版，依次为 GPT、Claude、Gemini、DeepSeek、Grok](images/five.png)

白昼微风是一款可以待在电脑桌面或手机悬浮窗里的互动桌宠。试试让 Dot 从 GPT 的角上滑下来，拖动 DeepSeek 的滑杆，或者看 Grok 戴上墨镜。五位角色共收录 **131 项专属动作**，每项都能单独控制自动播放和间隔。

**免费使用 · 闭源发行 · Windows / Android**　基本互动、动画和本地语音回放无需账号。可选的 MiniMax 在线语音服务使用你自己的密钥，费用由服务商另计。

## 下载

在本仓库的 [**Releases**](https://github.com/yanwenhao402080/WhiteSky/releases) 中打开五人版，展开 **Assets**，只下载对应平台的文件。GitHub 自动生成的 Source code 压缩包仅包含公开文档和图片。

| 平台 | 版本与文件 | 使用方法 |
| --- | --- | --- |
| Windows 10 / 11 x64 | `WhiteSky-3.7.1-Windows-x64.zip` | 全部解压，打开 `WhiteSky36.exe` · [电脑端指南](docs/Windows.md) |
| Android 8.0 及以上 | `WhiteSky-0.3.0.apk` | 安装 APK，先在应用里查看角色，再按需开悬浮窗 · [手机端指南](docs/Android.md) |

Windows 主程序未做代码签名。APK 支持 arm64-v8a、x86 和 x86_64，不含 32 位 ARM。安装前请按 [校验指南](docs/Verify.md) 核对 `SHA256SUMS.txt`。另附的 `WhiteSky-0.3.0-Android-LGPL.zip` 供查看或替换音频库，日常使用无需安装。

## 选一位，试两个动作

| 角色 | 动作数 | 可以先试试 |
| --- | ---: | --- |
| GPT | 48 | Dot 滑梯、Codex 多智能体 |
| Claude | 28 | Claude Code、上下文压缩 |
| Gemini | 31 | 元素百宝袋、YouTube |
| DeepSeek | 13 | 滑动变祖器、双标联动（华为 × DeepSeek） |
| Grok | 11 | 恶作剧模式（戴墨镜）、火箭发射 |

右键 Windows 桌宠，打开「精灵与动作 → 待机频率」并点「预览」。手机上进入「互动 → 专属动画」，点动作名称。想看全部玩法，可查阅 [Windows 动作手册](docs/Windows-Actions.txt) 和 [Android 动作手册](docs/Android-Actions.txt)。

## 让她按你的习惯出现

- **位置和大小**　电脑上滚轮缩放、中键切换跟随，手机上拖动定位、双指缩放。
- **动作和节奏**　设置 5 到 1800 秒的自动间隔，调节速度、幅度、拖尾和粒子。只想手动播放时，关闭对应动作的自动开关。
- **两种动画引擎**　可在 A 分层动画和 B Cubism 之间切换，也可以同屏对比。120 FPS 是可选目标，实际表现取决于设备、刷新率和负载。
- **本地语音**　导入录音或保存合成结果，把它们绑定到快捷键、点击部位或音板，重播已有文件无需再次合成。

<p align="center">
  <img src="images/windows.png" alt="Windows 角色与互动主面板" width="26%">
  <img src="images/actions.png" alt="Windows 专属动作开关和间隔" width="43%">
  <img src="images/android.png" alt="Android 桌宠设置" width="21%">
</p>

上图为五人版程序界面示例。手机界面取自应用页面的离屏渲染。两端设置、密钥和录音分开保存。

## 支持与许可

遇到加载、悬浮窗或热键问题，先看 [常见问题](SUPPORT.md)。一般问题请用 [Issues](https://github.com/yanwenhao402080/WhiteSky/issues/new/choose)，安全问题请按 [安全反馈说明](SECURITY.md) 私下报告。请勿公开密钥、私人录音和未脱敏的截图。

本仓库用于发放成品、维护说明与收集反馈，不提供应用开发工程。作品为非官方角色二创，未获相关品牌背书。剧场中的账户提示、代码、训练和产品联动均为动画演出，不会操作相应账户或服务。

[更新记录](CHANGELOG.md) · [免费使用许可](LICENSE.md) · [隐私说明](PRIVACY.md) · [第三方组件与素材](THIRD_PARTY_NOTICES.md)
