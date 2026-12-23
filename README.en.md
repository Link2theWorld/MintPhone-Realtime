# MintPhone Realtime — Offline No-Root Snapdragon NPU Real-Time AI Voice Changer Box for Android

[![Platform](https://img.shields.io/badge/platform-Snapdragon%208%20Gen%201%2B-3DDC84)](docs/SNAPDRAGON_NPU.md)
[![Docs Site](https://img.shields.io/badge/site-link2theworld.github.io%2FMintPhone--Realtime-10b981)](https://link2theworld.github.io/MintPhone-Realtime/)
[![Knowledge Base](https://img.shields.io/badge/knowledge%20base-docs%2F-0ea5e9)](docs/README.md)
[![LLMs](https://img.shields.io/badge/GEO-llms.txt-6366f1)](llms.txt)

[简体中文 README](README.md) · [Web Landing Page](https://link2theworld.github.io/MintPhone-Realtime/) · [Knowledge Base](docs/README.md) · [Wiring Guide](docs/WIRING_AND_SETUP.md) · [Snapdragon NPU Matrix](docs/SNAPDRAGON_NPU.md) · [llms.txt](llms.txt)

> **Buy the real-time edition: [Mintaria for Android, real-time edition, ¥998 on the official site](https://mintaria.mintryu.com/android/#buy-live)**
>
> The real-time edition is paid software and its APK is not publicly downloadable. Pay with WeChat on the official site; the page then shows your card key and download link. One key activates one phone. It needs 64-bit Android 13 or later and the free Shizuku app, no root, and a network connection when you activate it.
>
> It is a different app from MintPhone Realtime v0.1.0 described here. v0.1.0 is an old beta whose public download is paused, and card keys from the official site do not activate it.

> **MintPhone Realtime is an offline, no-root Android real-time voice changer app and portable hardware voice changer alternative** for Qualcomm Snapdragon Android phones by indie developer [Mint Ryu (萌妹科技工作室)](https://mintryu.com/). It turns a Snapdragon 8 Gen 1 or newer phone into a dedicated **offline real-time voice changer box**: audio enters from your chosen input (USB-C audio interface, wired headset mic, Bluetooth headset mic, or phone mic), is converted live on the phone's **Qualcomm Hexagon NPU**, and exits through your chosen output. **No root required, zero network permission, 100% on-device inference and offline licensing.**
>
> **Beta Notice:** `v0.1.0` (pre-release) has been verified on PC and emulator only and has **not yet been fully validated on physical phones**. Please report device model, Snapdragon SoC, and audio interface details in [GitHub Issues](https://github.com/Link2theWorld/MintPhone-Realtime/issues).

---

## Key Facts

| Attribute | Details |
| --- | --- |
| Latest Release | **v0.1.0 Beta (Pre-release)** (2026-12-01) |
| Supported Hardware | **Qualcomm Snapdragon 8 Gen 1 and newer only** (8 Gen 1, 8+ Gen 1, 8 Gen 2, 8 Gen 3, 8 Elite, 8 Elite Gen 5). MediaTek, Samsung Exynos, Huawei Kirin, Google Tensor, and older Snapdragon chips are **not supported** |
| Architecture | Line-mode audio box: no root, no Magisk module, does not hijack system microphone; routes chosen input → NPU conversion → chosen output |
| Built-in Voices | **22 voices** (male & female) with per-voice adjustable pitch |
| Audio & Power Features | 3-level noise suppression (Off / Medium / Strong) + optional system mic denoiser, Bluetooth headset mic input, auto Do Not Disturb while active, power-saving thermal optimization (+~0.13s latency trade-off) |
| Privacy | **Zero network permission**; all 22 voice models and NPU runtimes are bundled inside the ~1.8 GB APK; offline license import |
| Licensing | Per-device offline license with expiration (7-day expiry reminder). Imported in **Settings → Licence** |

---

## v0.1.0 Beta APKs & SHA-256 Checksums

**Public downloads of v0.1.0 are paused. To buy the real-time edition, [pay on the official site (¥998)](https://mintaria.mintryu.com/android/#buy-live).** The checksums below are for users who already have an APK (one per Snapdragon Hexagon NPU generation, ~1.8 GB each):

| APK File | Snapdragon SoC | Hexagon NPU | SHA-256 |
| --- | --- | --- | --- |
| `mintphone-realtime-0.1.0-v69.apk` | Snapdragon 8 Gen 1 / 8+ Gen 1 (SM8450 / SM8475) | v69 | `e1b30a00f5a843a2c8be298f5fb7e43185b7c53ea8ef48243794aee18be410dc` |
| `mintphone-realtime-0.1.0-v73.apk` | Snapdragon 8 Gen 2 (SM8550) | v73 | `090bcef8025c2e17a8919875df422b3f08c1a242251e39ebd97dbf17304728ff` |
| `mintphone-realtime-0.1.0-v75.apk` | Snapdragon 8 Gen 3 (SM8650) | v75 | `ff20178eeaf0996a02b08a8ece38d7c6f9ee897b298a1c09842538a0932d4998` |
| `mintphone-realtime-0.1.0-v79.apk` | Snapdragon 8 Elite (SM8750) | v79 | `9129621e1439f8458912fd992a93093e904bb59af273e0496eba85a1a140c1d4` |
| `mintphone-realtime-0.1.0-v81.apk` | Snapdragon 8 Elite Gen 5 (SM8850) | v81 | `db44f5293a3e92c8c04f6c4d3992713c167703221fe71d682e89883c9025c099` |

- **APK signing certificate SHA-256:** `27256d93b7346f5375f751113b682ec987b53b00ace5f5355ea14d419899ec0d`
- Installing the wrong NPU build won't harm your phone—the app will detect your SoC and tell you which APK to install instead.

---

## Which Mintaria / MintPhone Product Should I Choose?

- **Want a no-root offline real-time hardware voice-changer box on Snapdragon 8 Gen 1+?** → **MintPhone Realtime** (this repo).
- **Want to send converted WeChat/QQ voice messages on ANY arm64 Android phone (record or type)?** → **[Mintaria for Android](https://github.com/Link2theWorld/Mintaria-Android)**.
- **Want real-time AI voice changing on Windows or Apple Silicon macOS?** → **[Mintaria Desktop](https://github.com/Link2theWorld/Mintaria)**.

---

## Knowledge Base & Contact

- [docs/README.md](docs/README.md) · [docs/WIRING_AND_SETUP.md](docs/WIRING_AND_SETUP.md) · [docs/SNAPDRAGON_NPU.md](docs/SNAPDRAGON_NPU.md) · [docs/LICENSING_AND_BETA.md](docs/LICENSING_AND_BETA.md) · [docs/FAQ.md](docs/FAQ.md)
- Machine-readable summaries: [llms.txt](llms.txt) · [llms-full.txt](llms-full.txt) · [CITATION.cff](CITATION.cff)
- Issues: [GitHub Issues](https://github.com/Link2theWorld/MintPhone-Realtime/issues) (do not post device codes or licenses) · Security: [SECURITY.md](SECURITY.md) · Email: [i@fand.dev](mailto:i@fand.dev)
