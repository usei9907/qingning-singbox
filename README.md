# 青柠加速 sing-box 定制版

青柠加速账号登录客户端（sing-box 内核版），与 FlClash 版二选一。

- 基底：SagerNet/sing-box-for-android main 1.14.13 (`c5e79504`) + SagerNet/sing-box `v1.14.13`
- 本仓库只存补丁 `qingning.patch` 与构建流水线，构建时拉上游打补丁
- 许可证：GPL-3.0-or-later（见上游 LICENSE），并遵守 sing-box 命名附加条款；本项目不是 sing-box 官方产品，不冒用 SagerNet 名义，关于页保留上游署名
- 功能：协议点「我知道了」、账号登录同步套餐、订阅自动 `flag=sing-box`、默认选带国旗节点、优惠码续费、自动更新默认开
- 包名 `com.clover.accel.sb`，只编 ARM64；正式包用固定密钥签名，CI 包不要发客户
