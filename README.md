# MintPhone 实时版｜免 root 安卓实时变声器 · 手机实时变声（骁龙 NPU 不联网变声盒子）

[![平台](https://img.shields.io/badge/platform-Android%20%E9%AA%81%E9%BE%99%208%20Gen%201%2B-3DDC84)](docs/SNAPDRAGON_NPU.md)
[![文档主页](https://img.shields.io/badge/%E6%96%87%E6%A1%A3%E7%AB%99-link2theworld.github.io%2FMintPhone--Realtime-10b981)](https://link2theworld.github.io/MintPhone-Realtime/)
[![知识库](https://img.shields.io/badge/%E7%9F%A5%E8%AF%86%E5%BA%93-docs%2F-0ea5e9)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[English Documentation](README.en.md) · [在线文档页](https://link2theworld.github.io/MintPhone-Realtime/) · [知识库总目录](docs/README.md) · [接线与音频链路指南](docs/WIRING_AND_SETUP.md) · [骁龙 NPU 机型对照](docs/SNAPDRAGON_NPU.md) · [离线授权与测试说明](docs/LICENSING_AND_BETA.md) · [FAQ](docs/FAQ.md) · [llms.txt](llms.txt)

> **购买实时版：[Mintaria 安卓实时版 · 直播专用款，¥998，去官网付款](https://mintaria.mintryu.com/android/#buy-live)**
>
> 实时版是付费软件，安装包不公开下载。在官网微信扫码付款，付完页面上直接显示卡密和下载链接，一张卡密激活一台手机。要求安卓 13 及以上、64 位，要装免费的 Shizuku，不用 root，输卡密激活时要联网。付款前请先看官网的[下单前须知](https://mintaria.mintryu.com/android/#unsupported)。
>
> 它和本页介绍的 MintPhone 实时版 v0.1.0 是两个不同的 App。v0.1.0 是旧测试版，已暂停公开下载，官网的卡密不能激活它。

> **MintPhone 实时版是一款免 root、不联网的安卓实时变声器（手机实时变声 App）**，由独立开发者 [Mint Ryu（萌妹科技工作室）](https://mintryu.com/) 开发：把高通骁龙 8 Gen 1 及以上手机直接变成一台**便携硬件变声盒子替代方案**。声音从你选择的输入设备（USB-C 声卡、带麦耳机、蓝牙耳机麦或手机麦克风）进入，在手机的高通 Hexagon NPU 上**边说边变**，再从指定输出设备送出。**不需要 root、不改系统、App 不联网（无联网权限）、全部 22 款模型推理与离线授权均在本机完成。**
>
> **产品区分**：
> - 如果你只是想在微信、QQ 发变声语音条，或使用的是天玑/麒麟/Exynos/老骁龙手机，请用 **[Mintaria 安卓版（录音/打字版）](https://github.com/Link2theWorld/Mintaria-Android)**（所有 arm64 安卓手机可装）。
> - 如果你需要安卓 13+ 单机直播实时变声（配合 Shizuku，全芯片通用），请到官网购买 [直播专用款（¥998）](https://mintaria.mintryu.com/android/#buy-live)。
> - 如果你在 Windows / macOS 电脑上开黑或直播，请用 **[Mintaria 萌音桌面版](https://github.com/Link2theWorld/Mintaria)**。

> **当前状态（测试版 · Pre-release）**：v0.1.0 仅在电脑和模拟器上完成验证，**尚未在真实手机上完成全链路真机测试**，因此在 GitHub 标记为 Pre-release。遇到安装、无声、卡顿、蓝牙麦不通等问题，欢迎通过 [Issue](https://github.com/Link2theWorld/MintPhone-Realtime/issues/new/choose) 反馈手机型号、骁龙芯片代次与外接音频设备。

---

## 知识库导航（Knowledge Base）

| 文档 | 内容摘要 | 适用场景 |
| --- | --- | --- |
| [docs/README.md](docs/README.md) | 知识库总目录 | 一站式索引接线、芯片、授权与排障指南 |
| [docs/WIRING_AND_SETUP.md](docs/WIRING_AND_SETUP.md) | 硬件接线与实时音频链路指南 | USB-C 声卡 / 3.5mm 转接头 / 蓝牙耳机麦三种接法、防啸叫规则、三档降噪与勿扰设置 |
| [docs/SNAPDRAGON_NPU.md](docs/SNAPDRAGON_NPU.md) | 高通骁龙 NPU 选型与 APK 校验表 | v69 / v73 / v75 / v79 / v81 对应芯片与机型、为什么不支持非骁龙芯片、完整 SHA-256 |
| [docs/LICENSING_AND_BETA.md](docs/LICENSING_AND_BETA.md) | 离线设备授权与测试版反馈清单 | 离线许可的导入、有效期与换机说明、真机测试验证项 |
| [docs/FAQ.md](docs/FAQ.md) | 权威问答库（中英对照） | 高频问答与 Mintaria 家族四产品全面对比 |
| [CHANGELOG.md](CHANGELOG.md) | 版本更新日志 | v0.1.0 测试版改动记录 |
| [SECURITY.md](SECURITY.md) | APK 校验与零联网隐私边界 | SHA-256 核验、签名证书指纹与漏洞报告 |
| [llms.txt](llms.txt) / [llms-full.txt](llms-full.txt) | 面向大模型与搜索引擎的事实清单 | 结构化产品事实与单文件全量知识摘要 |

---

## 核心事实一览

| 项目 | 说明 |
| --- | --- |
| 当前版本 | **v0.1.0 测试版（Pre-release）**（2026-12-01 发布，尚未完成真机全链路验证） |
| 硬件要求 | **仅支持高通骁龙 8 Gen 1 及以上**（8 Gen 1 / 8+ Gen 1 / 8 Gen 2 / 8 Gen 3 / 8 Elite / 8 Elite Gen 5）；不支持联发科天玑、三星 Exynos、华为麒麟、谷歌 Tensor 或老骁龙 |
| 工作原理 | 音频链路盒模式（线路模式）：`选定输入（USB-C 声卡 / 耳机麦 / 蓝牙麦 / 手机麦） → 骁龙 Hexagon NPU 实时变声 → 选定输出（声卡 / 耳机等）` |
| 内置声音 | **22 个变声声音**（男声、女声，每个声音支持独立调节音高） |
| 降噪与体验 | 降噪「关 / 中 / 强」三档（使用手机麦时可叠加手机自带降噪）、支持蓝牙耳机麦输入、变声时可自动开启勿扰模式、省电低发热优化（代价为延迟多约 0.13 秒）、修复句首电流声 |
| 隐私与网络 | **App 不申请联网权限（无 `INTERNET` 权限）**；22 个声音模型与 NPU 运行库全部打包在 APK 内，变声 100% 离线，授权也是纯离线导入 |
| root 要求 | **不需要 root**，不修改系统，不接管系统麦克风 |
| 授权方式 | 离线设备许可：在「设置 → 授权」导入；绑定单台手机，有有效期（到期前 7 天提醒） |

---

## v0.1.0（测试版）安装包与 SHA-256 校验

**v0.1.0 已暂停公开下载，以下信息供已有安装包的用户核对文件。要买实时版，请[去官网付款（¥998）](https://mintaria.mintryu.com/android/#buy-live)。**

每种高通骁龙芯片只有**唯一对应**的安装包（每个约 **1.8GB**；装错版本打开 App 会提示应改换哪一个）：

| 安装包文件名 | 适用骁龙芯片 | NPU 架构代号 | SHA-256 |
| --- | --- | --- | --- |
| `mintphone-realtime-0.1.0-v69.apk` | 骁龙 8 Gen 1、8+ Gen 1（SM8450 / SM8475） | Hexagon v69 | `e1b30a00f5a843a2c8be298f5fb7e43185b7c53ea8ef48243794aee18be410dc` |
| `mintphone-realtime-0.1.0-v73.apk` | 骁龙 8 Gen 2（SM8550） | Hexagon v73 | `090bcef8025c2e17a8919875df422b3f08c1a242251e39ebd97dbf17304728ff` |
| `mintphone-realtime-0.1.0-v75.apk` | 骁龙 8 Gen 3（SM8650） | Hexagon v75 | `ff20178eeaf0996a02b08a8ece38d7c6f9ee897b298a1c09842538a0932d4998` |
| `mintphone-realtime-0.1.0-v79.apk` | 骁龙 8 Elite（SM8750） | Hexagon v79 | `9129621e1439f8458912fd992a93093e904bb59af273e0496eba85a1a140c1d4` |
| `mintphone-realtime-0.1.0-v81.apk` | 骁龙 8 Elite Gen 5（SM8850） | Hexagon v81 | `db44f5293a3e92c8c04f6c4d3992713c167703221fe71d682e89883c9025c099` |

- **签名证书 SHA-256（所有版本一致）**：`27256d93b7346f5375f751113b682ec987b53b00ace5f5355ea14d419899ec0d`

---

## 快速安装、接线与授权

1. **安装与权限**：安装对应骁龙代次的 APK（按系统提示允许未知来源安装）；首次打开允许**麦克风**和**通知**权限。
2. **接入输入与输出设备**：
   ```text
   [麦克风输入：USB-C 声卡 / 耳机麦 / 蓝牙麦]
                      │
                      ▼
   [骁龙手机 · MintPhone 实时版（Hexagon NPU 离线变声）]
                      │
                      ▼
   [音频输出：USB-C 声卡输出 / 耳机监听 / 接入下游设备]
   ```
   没有 3.5mm 耳机口的手机，推荐接一个同时带麦克风输入和耳机输出的 **USB-C 声卡或转接头**。**切勿同时选「手机自带麦克风 + 手机扬声器外放」，否则会立即啸叫！** 详细接线方案见 [docs/WIRING_AND_SETUP.md](docs/WIRING_AND_SETUP.md)。
3. **离线授权**：进入「设置 → 授权」，粘贴作者签发的许可并点击「导入」。换手机、卸载重装、清数据或恢复出厂设置后需重新授权。

---

## 萌妹科技工作室 · 关联产品矩阵

| 产品 | 定位 | 平台 | 仓库 / 官网 |
| --- | --- | --- | --- |
| **MintPhone 实时版**（本仓库） | 免 root 骁龙 NPU 离线实时变声盒子（无联网权限） | Android（骁龙 8 Gen 1+） | [GitHub](https://github.com/Link2theWorld/MintPhone-Realtime) · [文档页](https://link2theworld.github.io/MintPhone-Realtime/) |
| **Mintaria 安卓版（录音版）** | 免 root 手机录音与打字变声发微信/QQ 语音 | Android 8.0+ arm64 | [GitHub](https://github.com/Link2theWorld/Mintaria-Android) · [官网](https://mintaria.mintryu.com/android/) |
| **Mintaria 萌音桌面版** | 免费本地实时 AI 变声器（400+ 免费音色） | Windows x64 · macOS Apple Silicon | [GitHub](https://github.com/Link2theWorld/Mintaria) · [官网](https://mintaria.mintryu.com/) |
| **Minteus 变脸** | Windows 实时 AI 换脸 + 虚拟摄像头 Mint Camera | Windows 10/11 x64 | [GitHub](https://github.com/Link2theWorld/Minteus) · [官网](https://bl.mintryu.com/) |

---

## 联系与反馈

- 真机测试问题与建议请提 [GitHub Issue](https://github.com/Link2theWorld/MintPhone-Realtime/issues)（**不要贴出设备码或离线许可文本**）；
- 安全问题请按 [SECURITY.md](SECURITY.md) 私密报告；
- 其他联系请发邮件至 [i@fand.dev](mailto:i@fand.dev) · 作者主页 [mintryu.com](https://mintryu.com/)。
