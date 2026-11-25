# 淋浴插件（LinYu Plugins）

淋浴插件的投稿、审查和发布记录。安卓客户端从 [Gitee 插件仓库](https://gitee.com/yehu-imei/linyu-plugins)获取已发布的插件。 [淋浴项目](https://github.com/yehu-imei/linyu)

## 已发布插件

| 插件 | 版本 | 用途 |
| --- | --- | --- |
| [绑定寝室](https://raw.githubusercontent.com/yehu-imei/linyu-plugins/main/packages/room-binding-1.1.0.zip) | 1.1.0 | 为首页和桌面小组件筛选寝室设备 |

在安卓端打开「设置 → 插件管理 → ＋ → 去插件市场」即可安装。手动下载的插件包可通过「从文件安装」导入。

## 投稿

- [提交插件或新版](https://github.com/yehu-imei/linyu-plugins/issues/new?template=plugin-submission.md)，填写信息并把 ZIP 拖进 Issue 正文。
- 也可以 Fork 本仓库并提交 PR，附上可审查的配置和资源。 [查看 PR](https://github.com/yehu-imei/linyu-plugins/pulls)

现有的[绑定寝室清单](plugins/room-binding/manifest.json)可用作示例。当前绑定寝室包使用 ZIP 根目录的 `manifest.json`，也支持直接导入该 JSON。插件需要新的客户端能力时，请在投稿中写明。

维护者审核后将正式包和 [`catalog.json`](catalog.json) 同步到 Gitee。客户端按目录中的 SHA-256 校验下载包。
