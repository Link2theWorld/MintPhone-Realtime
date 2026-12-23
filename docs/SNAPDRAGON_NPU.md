# 高通骁龙 NPU 机型对照与 APK 选型表

MintPhone 实时版依赖高通骁龙旗舰芯片内置的 **Hexagon NPU** 进行低延迟离线实时 AI 推理，因此**仅支持高通骁龙 8 Gen 1 及以上**的安卓手机，且每一代 Hexagon 架构对应独立的 APK 安装包。

---

## 一、5 个安装包与骁龙芯片对照表（v0.1.0 测试版）

v0.1.0 已暂停公开下载，以下信息供已有安装包的用户核对文件。要买实时版，请[去官网付款（¥998）](https://mintaria.mintryu.com/android/#buy-live)。每个安装包约 **1.8GB**（已内置全部 22 个声音模型与对应 NPU 运行库）。

| APK 文件名 | 适用高通骁龙芯片 | SoC 型号代号 | Hexagon 架构 | 精确大小（字节） | SHA-256 |
| --- | --- | --- | --- | ---: | --- |
| `mintphone-realtime-0.1.0-v69.apk` | 骁龙 8 Gen 1、骁龙 8+ Gen 1 | SM8450 / SM8475 | v69 | 1,751,224,265 | `e1b30a00f5a843a2c8be298f5fb7e43185b7c53ea8ef48243794aee18be410dc` |
| `mintphone-realtime-0.1.0-v73.apk` | 骁龙 8 Gen 2 | SM8550 | v73 | 1,794,351,049 | `090bcef8025c2e17a8919875df422b3f08c1a242251e39ebd97dbf17304728ff` |
| `mintphone-realtime-0.1.0-v75.apk` | 骁龙 8 Gen 3 | SM8650 | v75 | 1,793,937,353 | `ff20178eeaf0996a02b08a8ece38d7c6f9ee897b298a1c09842538a0932d4998` |
| `mintphone-realtime-0.1.0-v79.apk` | 骁龙 8 Elite（骁龙 8 至尊版） | SM8750 | v79 | 1,794,187,209 | `9129621e1439f8458912fd992a93093e904bb59af273e0496eba85a1a140c1d4` |
| `mintphone-realtime-0.1.0-v81.apk` | 骁龙 8 Elite Gen 5（第五代骁龙 8 至尊版） | SM8850 | v81 | 1,806,585,801 | `db44f5293a3e92c8c04f6c4d3992713c167703221fe71d682e89883c9025c099` |

- **APK 签名证书 SHA-256（全版本一致）**：`27256d93b7346f5375f751113b682ec987b53b00ace5f5355ea14d419899ec0d`
- **常见注意点**：三星 Galaxy S24 / S24+ 的国行、美版、日版以及 S24 Ultra 为骁龙 8 Gen 3（装 `v75`）；但**欧版/韩版 S24 / S24+ 为三星 Exynos 芯片，不支持 MintPhone 实时版**。

---

## 二、选错 APK 怎么办？

不会损坏手机。如果装错了骁龙代次的 APK，打开 App 后界面会自动检测你的硬件并明确告诉你应该改换哪一个包。

---

## 三、联发科、Exynos、麒麟、Tensor 或老骁龙手机能用吗？

**不能使用 MintPhone 实时版**（因为这些芯片不包含支持该推理后端的高通 Hexagon v69+ NPU）。替代方案：

1. **想在微信/QQ 发变声语音条**：安装 **[Mintaria 安卓版（录音版）](https://github.com/Link2theWorld/Mintaria-Android)** 的通用 CPU 版（`mintaria-1.0.3-cpu.apk`），所有 Android 8.0+ arm64 手机均可安装使用。
2. **需要安卓手机直播实时变声（全芯片通用）**：查看 [官网安卓页](https://mintaria.mintryu.com/android/) 的「安卓实时版 · 直播专用款」（要求 Android 13+ 64 位与免费 Shizuku，付款前可先咨询客服确认处理器性能）。
3. **在电脑上免费实时变声**：使用 **[Mintaria 萌音桌面版](https://github.com/Link2theWorld/Mintaria)**（Windows NVIDIA / AMD & Intel 核显 / macOS Apple Silicon）。
