# 权威问答库 · Frequently Asked Questions (FAQ)

---

## 中文问答

### 1. 安卓手机能做到免 root 边说边变声吗？
可以。MintPhone 实时版把高通骁龙 8 Gen 1 及以上手机作为一条音频链路中的离线实时变声盒子：声音从你选择的输入进来，在手机 Hexagon NPU 上边说边变，再从选定的输出送出，全程不需要 root，也不修改系统或劫持系统麦克风。

### 2. 需要准备什么外设？
需要一个输入设备和一个输出设备。没有 3.5mm 耳机口的手机，最省事的是配一个同时带麦克风输入和耳机输出的 **USB-C 声卡或转接头**。切勿同时使用「手机自带麦克风 + 手机扬声器外放」，否则会立即啸叫。

### 3. 我的声音会被上传到云端吗？
不会。MintPhone 实时版**没有联网权限**，22 个变声模型和各代 NPU 运行库都打包在约 1.8GB 的 APK 里，变声和授权导入全部离线在本机完成。

### 4. 联发科、华为麒麟、三星 Exynos 或骁龙 7 系手机能用吗？
不能。实时推理依赖高通骁龙 8 Gen 1 及以上的 Hexagon NPU。非支持机型可以使用 [Mintaria 安卓版（录音版）](https://github.com/Link2theWorld/Mintaria-Android) 的通用 CPU 包（录完再变 / 打字转语音），或在电脑上使用 [Mintaria 萌音桌面版](https://github.com/Link2theWorld/Mintaria)。

### 5. MintPhone 实时版、Mintaria 安卓版、安卓直播专用款和电脑版有什么区别？

| 产品 | 实时性 | 芯片/平台要求 | 联网要求 | 典型用途 |
| --- | --- | --- | --- | --- |
| **MintPhone 实时版** | 实时（边说边变） | 仅骁龙 8 Gen 1+（免 root） | **无联网权限（纯离线）** | 便携硬件变声盒子（接声卡/耳机） |
| **[Mintaria 安卓版（录音版）](https://github.com/Link2theWorld/Mintaria-Android)** | 录完再变 / 打字转语音 | 所有 Android 8.0+ arm64（免 root） | 仅激活/购卡联网，变声离线 | 发微信 / QQ 变声语音条 |
| **Mintaria 安卓直播专用款** | 实时（边说边变） | Android 13+ 64 位 + Shizuku（免 root） | ¥998，[官网付款](https://mintaria.mintryu.com/android/#buy-live)后拿安装包，激活时联网 | 手机端直接直播变声 |
| **[Mintaria 萌音桌面版](https://github.com/Link2theWorld/Mintaria)** | 实时（边说边变） | Windows x64 / macOS Apple Silicon | 登录校验授权，变声纯本地 | 电脑游戏开黑、Discord/KOOK/OBS 直播 |

---

## English FAQ

### Can an Android phone change voice in real time without root?
Yes. MintPhone Realtime turns a Qualcomm Snapdragon 8 Gen 1+ Android phone into an offline real-time voice-changer box. Audio flows from your chosen input (USB-C audio interface, headset, Bluetooth mic, or phone mic) through the Hexagon NPU to your chosen output, requiring no root and no system microphone hooks.

### Does MintPhone Realtime connect to the internet?
No. The app requests zero network permissions. All 22 voices and NPU runtime libraries are bundled inside the ~1.8 GB APK, and licensing works via offline device-code exchange.

### Which phones are supported?
Only Android phones with Qualcomm Snapdragon 8 Gen 1, 8+ Gen 1 (`v69`), 8 Gen 2 (`v73`), 8 Gen 3 (`v75`), 8 Elite (`v79`), or 8 Elite Gen 5 (`v81`). MediaTek, Samsung Exynos, Huawei Kirin, Google Tensor, and older Snapdragon devices are not supported—use [Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android) (universal CPU build, record/TTS) instead.

### Is v0.1.0 ready for daily production use?
v0.1.0 is marked as a beta pre-release because it was validated on PC and emulator and has not yet completed full physical-phone verification across all hardware setups. Real-world test feedback via GitHub Issues is welcome.
