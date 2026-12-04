# MintPhone 实时版 · 安卓手机实时 AI 变声器（免 root，骁龙 NPU 本机变声）

[![最新版本](https://img.shields.io/github/v/release/Link2theWorld/MintPhone-Realtime?include_prereleases&label=%E6%9C%80%E6%96%B0%E7%89%88%E6%9C%AC)](https://github.com/Link2theWorld/MintPhone-Realtime/releases)
[![平台](https://img.shields.io/badge/platform-Android%20%E9%AA%81%E9%BE%99%208%20Gen%201%2B-3DDC84)](https://github.com/Link2theWorld/MintPhone-Realtime/releases)
[![官网](https://img.shields.io/badge/%E5%AE%98%E7%BD%91-mintryu.com-ff6fae)](https://mintryu.com/)

**MintPhone 实时版是一款安卓手机实时变声 App**：边说边变，把手机当「变声盒子」用。声音从你接的输入进来，在手机的高通骁龙 NPU 上实时转换成另一个声音，再从你选的输出送出去。不需要 root，不改系统，App 不联网，声音只在手机里处理。开发者是独立开发者 [Mint Ryu](https://mintryu.com/)。

> 只想录一段话变声后发微信、QQ 语音，用 [Mintaria 安卓版（录音版）](https://github.com/Link2theWorld/Mintaria-Android) 更方便，所有安卓手机都能装。
> 电脑上实时变声请用 Windows 版 [Mintaria 萌音](https://github.com/Link2theWorld/Mintaria)。

[下载最新版](https://github.com/Link2theWorld/MintPhone-Realtime/releases) · [录音版 Mintaria 安卓版](https://github.com/Link2theWorld/Mintaria-Android) · [电脑版 Mintaria](https://github.com/Link2theWorld/Mintaria) · [作者主页](https://mintryu.com/)

所有版本都发在本仓库的 **Releases** 里。点右上角 **Star** 收藏，需要更新通知可选 **Watch → Custom → Releases**。

## 当前状态：测试版

这一版只在电脑和模拟器上验证过，**还没有在真手机上完整试过**，所以在 GitHub 上标成了预发布（Pre-release）。遇到装不上、打不开、没声音、声音卡顿、蓝牙麦克风接不通，请告诉作者是什么手机、接的什么设备。

## 关键信息

| 项目 | 说明 |
| --- | --- |
| 当前版本 | 0.1.0 测试版 |
| 手机 | 只支持高通骁龙 8 Gen 1 及以上（8 Gen 1、8+ Gen 1、8 Gen 2、8 Gen 3、8 Elite、8 Elite Gen 5） |
| 怎么用 | 实时变声：输入（USB-C 声卡、耳机麦克风、蓝牙耳机麦克风或手机麦克风）→ 手机 NPU 变声 → 输出（声卡、耳机等） |
| 声音 | 22 个变声声音（男声、女声），每个声音的音高可以自己调 |
| 降噪 | 关 / 中 / 强三档，也可以打开手机自带的降噪 |
| 隐私 | App 没有联网权限，录音和变声都在手机本机完成 |
| root | 不需要 root，不接管系统麦克风 |
| 授权 | 需要授权才能变声，绑定一台手机，有有效期 |

## 下载

最新版：**[0.1.0](https://github.com/Link2theWorld/MintPhone-Realtime/releases/tag/v0.1.0)**

按芯片选一个下载，每个约 1.8GB：

| 安装包 | 适用手机 |
| --- | --- |
| `mintphone-realtime-0.1.0-v69.apk` | 骁龙 8 Gen 1、8+ Gen 1 |
| `mintphone-realtime-0.1.0-v73.apk` | 骁龙 8 Gen 2 |
| `mintphone-realtime-0.1.0-v75.apk` | 骁龙 8 Gen 3 |
| `mintphone-realtime-0.1.0-v79.apk` | 骁龙 8 Elite |
| `mintphone-realtime-0.1.0-v81.apk` | 骁龙 8 Elite Gen 5 |

选错了，打开 App 会告诉你应该换哪一个。

## 安装和接线

1. 把安装包下载到手机，点开安装。系统提示「不允许安装未知来源的应用」时，按提示允许一次。第一次打开会请求麦克风和通知权限，请允许。
2. 手机需要一个输入和一个输出。没有 3.5mm 耳机口的手机，推荐用一个同时有输入和输出的 USB-C 声卡或耳机转接头。App 的首次引导里有接线说明。
3. 接好以后，在 App 里选好「输入设备」和「输出设备」，可以试音。**输入用手机自己的麦克风、输出用手机扬声器时会啸叫**，请戴耳机或换设备。

## 授权

1. 打开 App，进「设置 → 授权」，点「复制」设备码，发给作者。
2. 收到许可后粘贴进去，点「导入」。

授权页会写到期日。到期前 7 天 App 会提醒，到期后不能变声，把设备码再发一次、导入新的许可就能接着用。换手机、卸载重装、清除 App 数据、恢复出厂设置之后，都要重新授权一次。

## 常见问题

**安卓手机能边说边变声吗？**
能。MintPhone 实时版在骁龙 8 Gen 1 及以上手机的 NPU 上实时变声，说话的同时从输出设备送出变好的声音。

**要 root 吗？**
不要。实时版不接管系统麦克风，而是把手机放进一条音频链路：声音从你选的输入进来，变声后从你选的输出出去。

**需要准备什么设备？**
一个输入和一个输出。没有耳机口的手机，最省事的是一个同时有输入和输出的 USB-C 声卡或耳机转接头。输入用手机麦克风、输出用手机扬声器会啸叫，请戴耳机。

**联发科、三星 Exynos、华为麒麟的手机能用吗？**
不能。实时变声靠高通骁龙的 NPU，只支持骁龙 8 Gen 1 及以上。这些手机可以用 [录音版](https://github.com/Link2theWorld/Mintaria-Android) 的通用包，录完再变。

**我的声音会被上传吗？**
不会。App 没有联网权限，变声全部在手机里完成，授权也是离线导入。

**安装包为什么这么大？**
22 个声音的模型和各代 NPU 的运行库都打包在 App 里，完全离线，所以每个包约 1.8GB。

**怎么确认下载的安装包没有被篡改？**
只从本页的 Releases 下载。每个版本的 Release 里都有 `SHA256SUMS.txt`，可以和下载的文件对一下。签名证书 SHA-256（所有版本相同）：

```
27256d93b7346f5375f751113b682ec987b53b00ace5f5355ea14d419899ec0d
```

## 版本列表

| 版本 | 类型 | 说明 |
| --- | --- | --- |
| [v0.1.0](https://github.com/Link2theWorld/MintPhone-Realtime/releases/tag/v0.1.0) | 测试版 | 22 个声音，降噪三档，可选蓝牙耳机麦克风，变声时自动勿扰，更省电 |

---

作者：MINT RYU · [mintryu.com](https://mintryu.com/)

---

## English

**MintPhone Realtime is a real-time AI voice changer for Android phones.** It turns a Snapdragon phone into a voice-changer box: audio comes in from the input you choose (USB-C audio interface, headset or Bluetooth mic, or the phone's own mic), is converted on the phone's Qualcomm NPU as you speak, and goes out to the output you choose. No root required, no network permission; everything runs on the phone.

- **Latest release:** [0.1.0 (beta, pre-release)](https://github.com/Link2theWorld/MintPhone-Realtime/releases/tag/v0.1.0), not yet fully tested on real phones
- **Phones:** Qualcomm Snapdragon 8 Gen 1 and newer only (one APK per NPU generation: v69, v73, v75, v79, v81)
- **Features:** 22 voices with adjustable pitch, three-level noise suppression, Bluetooth mic input, auto Do Not Disturb while converting
- **Licence:** a per-device offline licence is required; send the device code from Settings → Licence to the author
- **Record-then-convert version for any Android phone:** [Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android); **Windows version:** [Mintaria](https://github.com/Link2theWorld/Mintaria)

This repository hosts the product page, release notes and APKs; the application source code is not public.

## 联系 · Contact

问题和建议请提 [Issue](https://github.com/Link2theWorld/MintPhone-Realtime/issues)，也欢迎 Pull Request；其他事情请发邮件到 [i@fand.dev](mailto:i@fand.dev)。

Questions and suggestions: open an [issue](https://github.com/Link2theWorld/MintPhone-Realtime/issues); pull requests are welcome. Anything else: [i@fand.dev](mailto:i@fand.dev).
