# 第三方组件与素材

适用于白昼微风五人版。软件免费使用，第三方组件及素材的权利仍归各自权利人所有。以下只记录用途、署名和条款，不代表任何公司或个人对本项目的授权背书。

## 运行组件

| 组件 | 用途 | 许可与记录 |
| --- | --- | --- |
| CPython 3.12.10 Windows x64 嵌入版 | Windows B 引擎本地辅助进程 | [Python 及其随附许可](notices/CPython.txt) · [分发记录](notices/Windows-Runtime.txt) |
| live2d-py 1.1.1 | Windows 模型绑定 | © 2024 Arkueid，[MIT 许可](notices/live2d-py-MIT.txt)，仅适用于相应绑定 |
| Live2D Cubism Core，SDK 5-r.5 | Windows 绑定调用及 Android Java/JNI 模型处理 | © Live2D Inc. [Core 声明](notices/Cubism-Core.md) · [专有软件协议](https://www.live2d.com/eula/live2d-proprietary-software-license-agreement_cn.html) · [发布条款](https://www.live2d.com/en/sdk/license/) |
| Cubism Framework 着色器 | Windows 绑定随附的 FrameworkShaders | © Live2D Inc. [Live2D Open Software License](https://www.live2d.com/eula/live2d-open-software-license-agreement_en.html)，保留原始文件头 |
| jump3r 1.0.5（mp3 与 mpg） | Android 本地 MP3 编码 | [GNU LGPL 2.1 全文](notices/LGPL-2.1.txt) · [上游发行目录](https://repo.maven.apache.org/maven2/de/sciss/jump3r/1.0.5/) |

Windows 原版解释器随附第三方文件保留在 `runtime`，搜索路径配置增加了 `Lib\site-packages`。Windows 可自行安装 FFmpeg 处理部分媒体格式，发行包未捆绑 FFmpeg。MiniMax 是用户自行选择的外部服务。

### Android 音频库

jump3r 版权归 The L.A.M.E. project、Ken Händel、Vadym Vikulin、Hanns Holger Rutz 及源文件中列明的其他贡献者。库按 LGPL 2.1 及各文件标明的适用版本提供，详见其许可和免责条款。

同一 Release 的 `WhiteSky-0.3.0-Android-LGPL.zip` 包含对应第三方源码、许可、编译后的应用目标文件和重链接步骤。允许在原许可范围内修改、替换、重链接与调试。应用内提及的库源码以此附件提供。原应用签名密钥及 SDK 安装包不在其中。

## 角色、标识与图片

- GPT、Claude、Gemini、DeepSeek、Grok 为非官方拟人化角色。立绘、四张品牌图标参考图、GPT 冰水杯和 Claude 的咖啡杯、举纸、毛绒玩偶等由项目方供图。GPT 玩偶由角色设定衍生。
- OpenAI、ChatGPT、Codex、Sora、Anthropic、Google、Google DeepMind、YouTube、Android、DeepSeek、华为、NVIDIA、xAI、X、SpaceX、Tesla、Waymo 等名称、图标、展示图及对应商标归各自权利人所有。部分为程序绘制的场景表现。素材网址和处理记录见 [素材来源](notices/素材来源.txt)。
- DeepSeek 的滑动场景参考 LichtSpektrum 的 [滑动变祖器](https://lichtspektrum.github.io/liang-intensity-calibrator/)，使用站点 00 至 30 档静态图的本地转码版本。另有三张项目方提供的二创图片。均为娱乐演出，不陈述真实人物的言行或认可。
- 模型进化史的原始参考链接见 [剧场资料](notices/模型进化史与资料来源.txt)。片中的拟人化演出及版本叙事不应视为官方发布公告或当前产品规格。

### Google Android 机器人

Android is a trademark of Google LLC.

The Android robot is reproduced or modified from work created and shared by Google and used according to terms described in the [Creative Commons 3.0 Attribution License](https://creativecommons.org/licenses/by/3.0/).

[Google 品牌指引](https://developer.android.com/distribute/marketing-tools/brand-guidelines) · [机器人原图](https://developer.android.com/images/brand/Android_Robot_100.png)

### 地球纹理

使用 [Solar System Scope](https://www.solarsystemscope.com/textures/) 提供的 Earth Day Map、Earth Night Map 和 Earth Clouds，采用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) 许可。原图缩放至 1024 × 512 并重新编码为 JPEG，演出中进行球面投影、光照和云层混合。

如需补充署名或提出权利异议，请按 [反馈说明](SUPPORT.md) 联系维护者。
