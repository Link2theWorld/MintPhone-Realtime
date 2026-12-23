# 安全政策、隐私边界与 APK 校验 · Security Policy

## 1. 零联网隐私保证

- MintPhone 实时版 **不申请联网权限**，所有语音采集、Hexagon NPU 实时推理与变声输出均 100% 在手机本机执行。
- 授权采用纯离线设备码与许可导入机制，不上传任何语音或使用数据。
- 不需要 root 权限，不安装 Magisk/KernelSU 模块，不修改系统分区。

## 2. 官方 APK 完整性与签名校验

请仅从 [GitHub Releases](https://github.com/Link2theWorld/MintPhone-Realtime/releases) 下载安装包，并与 Release 中的 `SHA256SUMS.txt` 或 [README.md](README.md#下载-v010测试版与-sha-256-校验) 核对文件 SHA-256：

```bash
shasum -a 256 mintphone-realtime-0.1.0-v75.apk
# Windows PowerShell:
Get-FileHash .\mintphone-realtime-0.1.0-v75.apk -Algorithm SHA256
```

所有官方版本的 APK 签名证书 SHA-256 均为：

```text
27256d93b7346f5375f751113b682ec987b53b00ace5f5355ea14d419899ec0d
```

## 3. 报告安全问题

**请勿在公开 Issue 中发布设备码、离线许可内容或安全漏洞利用细节。**

请通过 [GitHub Security Advisories](https://github.com/Link2theWorld/MintPhone-Realtime/security/advisories/new) 或邮件 `i@fand.dev` 私密联系作者。
