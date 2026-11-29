# 淋浴插件

淋浴 Android 和 iOS 客户端从本仓库读取可用插件和版本。打开「设置 → 插件管理 → ＋ → 浏览插件仓库」即可安装。手动下载的插件包可通过「选择文件安装」导入。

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
| [忽略蓝牙占用](packages/ble-ignore-occupied-1.0.0.zip) | v1.0.0 | [yehu-imei](https://github.com/yehu-imei) |

## 投稿和发布

作者可在 [GitHub 插件仓库](https://github.com/yehu-imei/linyu-plugins)提交 Issue 或 PR。请附上插件名称、版本、作者、功能说明及可审查的配置文件。

插件包包含功能清单，具体功能由客户端提供。可以直接导入 [清单 JSON](plugins/room-binding/manifest.json)，也可以使用根目录含 `manifest.json` 的 ZIP。清单的 `description` 是卡片简介，`details` 是详情页说明。`authorGithubId` 可填 GitHub 数字账号 ID，供客户端取得作者当前的用户名。

线上安装读取 [catalog.json](catalog.json)，下载正式 ZIP 后核对 SHA-256。发布新版时，提交新版本的 ZIP，并更新目录中的版本、相对路径和 SHA-256。

更新这批正式插件时保留清单内的 `versionEpoch: 1`，递增 `version`。
