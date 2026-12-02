---
AIGC:
    Label: "1"
    ContentProducer: 001191440300708461136T1XGW3
    ProduceID: 8e574b1ea47050801ac8685f056d818e_eb76a7c7ebb311f1961f525400f8a581
    ReservedCode1: geYH4ICX/Rnf9ucfpKD76Oii3K2PQ6OdipYsU6pME6xxUmphIMgeGgHzArl5jbvLPzVeaLf6WSv1Fp8rfnHkJXRyk7xPD8p0uPh8Zzb6QybDYmMqktl5+zKl7o0e8PO+HwW48/JNWpi5Eai65uv9u6v88a1Er8zwhemdW7hY3b9fylm1YpA4+lHoykE=
    ContentPropagator: 001191440300708461136T1XGW3
    PropagateID: 8e574b1ea47050801ac8685f056d818e_eb76a7c7ebb311f1961f525400f8a581
    ReservedCode2: geYH4ICX/Rnf9ucfpKD76Oii3K2PQ6OdipYsU6pME6xxUmphIMgeGgHzArl5jbvLPzVeaLf6WSv1Fp8rfnHkJXRyk7xPD8p0uPh8Zzb6QybDYmMqktl5+zKl7o0e8PO+HwW48/JNWpi5Eai65uv9u6v88a1Er8zwhemdW7hY3b9fylm1YpA4+lHoykE=
---

# Morning Defender

Linux 桌面的轻量安全防护，基于 ClamAV 病毒扫描 + Falco 实时行为监控。

- 下载页：https://morning-defender.pages.dev
- 支持系统：Debian 13 / Ubuntu 22.04 及以上，amd64

## 安装

```bash
sudo apt install -y ./morning-defender_0.6.0-m3_amd64.deb
```

安装完成后 Falco 主动防御与病毒库自动更新（freshclam）默认开启，无需额外配置。

## 校验

```bash
sha256sum morning-defender_0.6.0-m3_amd64.deb
```

SHA256：`33b96ae742d8f41e9c22955c200629a1c993bbe8a0b20139e1820c0df546ae10`

## 说明

实时监控（clamonacc）默认未开启，需要时手动配置。
安装包体积 52.93 MB，托管在本仓库的 Releases 中，页面部署在 Cloudflare Pages。
*（内容由AI生成，仅供参考）*
