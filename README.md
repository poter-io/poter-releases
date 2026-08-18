# Poter Releases

Poter 桌面版 —— 隐私优先的去中心化资源工具(匿名下载 + deWeb 站点 + P2P 聊天)的版本发布仓库。

每个版本包含:

- `Poter_<version>_aarch64.dmg` — macOS (Apple Silicon) 安装包
- `poter_darwin_aarch64.json` — Ed25519 签名的更新 manifest(版本/channel/资产/签名)

## 校验方式

安装包 SHA-256 与 BLAKE3 见对应 manifest;manifest 签名使用 Poter 应用内编译公钥验签。
