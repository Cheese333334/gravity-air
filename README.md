# Gravity Air

iPhone Air（iPhone18,4）+ iOS 27.0.1（24A446）桌面重力图标一键版。

本仓库保存基于 Cyanide-terminus 的 Gravity-only 补丁。GitHub Actions 会检出
固定的上游提交 `2ade2d1c2bd48c151e2f0f73f8857b12053cec05`，应用
`patches/gravity-air.patch`，在 macOS runner 上构建未签名 arm64e IPA，并上传
为 workflow artifact。

第一版严格限定 iPhone18,4 + 24A446；其他设备/build fail-closed。启用后应用需
保持存活以提供倾斜数据。失败后先重启再重试，不要在同一开机周期反复重试
RemoteCall。

许可：Cyanide 为 AGPL-3.0，Terminus 为 GPL-3.0。发布 IPA 时请同步公开对应
源码并保留上游署名。
