# 淋浴插件（LinYu Plugins）

淋浴插件的投稿、审查和发布记录。Android 和 iOS 客户端通过 [Gitee 插件仓库](https://gitee.com/yehu-imei/linyu-plugins)获取插件。[淋浴项目](https://github.com/yehu-imei/linyu)

## 插件下载

| 插件 | 版本 | 作者 |
| --- | --- | --- |
| [绑定寝室](packages/room-binding-1.0.0.zip) | v1.0.0 | [yehu-imei](https://github.com/yehu-imei) |
| [附近设备](packages/nearby-devices-1.0.0.zip) | v1.0.0 | [yehu-imei](https://github.com/yehu-imei) |
| [消费趋势](packages/consumption-trend-1.0.0.zip) | v1.0.0 | [XiaoLoad](https://github.com/XiaoLoad) |
| [屏幕常亮](packages/keep-screen-on-1.0.0.zip) | v1.0.0 | [MengQingSSSS](https://github.com/MengQingSSSS) |
| [背景装扮](packages/background-1.0.0.zip) | v1.0.0 | 王鹏辉 |
| [运行日志](packages/runtime-log-1.0.0.zip) | v1.0.0 | [Cainite07](https://github.com/Cainite07) |
| [自动代扣](packages/auto-deduct-1.0.0.zip) | v1.0.0 | [yehu-imei](https://github.com/yehu-imei) |
| [抢占开阀（开发中）](packages/ble-ignore-occupied-1.0.0.zip) | v1.0.0 | [yehu-imei](https://github.com/yehu-imei) |

在 App 打开「设置 → 插件管理 → ＋ → 浏览插件仓库」安装，或用「选择文件安装」导入下载的 ZIP。每个插件的详细说明可以在 App 内查看。

插件包包含功能清单，具体功能由客户端提供。清单中的 `author` 是作者显示名，`authorGithubId` 可填 GitHub 数字账号 ID，客户端据此取得当前用户名。`description` 用于卡片简介，`details` 用于详情页。

## 投稿

- [提交插件或新版](https://github.com/yehu-imei/linyu-plugins/issues/new?template=plugin-submission.md)，填写信息并把 ZIP 拖进 Issue 正文。
- 也可以 Fork 本仓库并提交 PR，附上可审查的配置和资源。 [查看 PR](https://github.com/yehu-imei/linyu-plugins/pulls)

现有的[绑定寝室清单](plugins/room-binding/manifest.json)可用作示例。当前绑定寝室包使用 ZIP 根目录的 `manifest.json`，也支持直接导入该 JSON。插件需要新的客户端能力时，请在投稿中写明。

维护者审核后将正式包和 [`catalog.json`](catalog.json) 同步到 Gitee。客户端按目录中的 SHA-256 校验下载包。

更新这批正式插件时保留清单内的 `versionEpoch: 1`，递增 `version`，再更新下载路径和校验值。
