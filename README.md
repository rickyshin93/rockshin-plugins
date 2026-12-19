# Rockshin Plugins

Rockshin 系列应用的公开插件市场。插件随对应的应用分发，支持搭载 Apple 芯片的 Mac。

## RockshinX 0.3.0

| 插件 | 版本 | 用途与权限 |
| --- | --- | --- |
| [桌面操作](entries/rockshin.desktop/entry.json) | 0.3.0 | 输入 `/do` 在后台读取窗口、点击、拖拽、输入、打开应用或网页。支持读取终端和核对新开 Codex 的回答。 |

[下载 RockshinX](https://github.com/rickyshin93/RockshinX-Releases/releases/tag/v0.3.0) · [权限与验证记录](reviews/rockshinx-0.3.0.md)

插件随 RockshinX 安装和更新，默认开启。可在「设置 → 插件 → 插件 → 桌面操作」关闭。最低系统版本为 macOS 13，终端截图识别需要 macOS 14 或更高版本。请先核对目标窗口和授权内容，再允许应用读取或输入。

## Rockshin One 0.2.2

以下四个插件随 Rockshin One 提供，要求 macOS 13 或更高版本。

[下载 Rockshin One](https://github.com/rickyshin93/rockshin-one-releases/releases/latest) · [本版验证记录](reviews/one-0.2.2.md) · [反馈问题](https://github.com/rickyshin93/rockshin-plugins/issues)

| 插件 | 版本 | 用途与权限 |
| --- | --- | --- |
| [远程控制](entries/rockshin.remote-control/entry.json) | 1.0.1 | 在手机上查看会话、创建任务、发送指令和停止任务。按项目授权，Full Access 需在 Mac 上单独开启。 |
| [微信 ClawBot](entries/rockshin.im.weixin/entry.json) | 1.0.2 | 扫码连接微信，收发私聊消息。需要访问本渠道的账号凭据。 |
| [Lark / 飞书](entries/rockshin.im.lark/entry.json) | 1.0.0 | 通过机器人长连接收发私聊消息。需要访问本渠道的账号凭据。 |
| [会话统计](entries/rockshin.example.counter/entry.json) | 1.0.0 | 只读统计忙碌的 Agent 会话，可离线试用。 |

## 从手机使用 One

1. 打开 One 的「设置 → 插件」，安装并启用「远程控制」，选择默认 Agent（Codex 或 Claude），再选择一个消息渠道。
2. 打开微信卡片开关，扫码并在手机上确认。倒计时结束前可刷新二维码或取消绑定。One 显示「连接成功 · 等待配对」后进行下一步。Lark 或飞书用户需先为机器人开启长连接、私聊接收与回复权限，打开卡片开关，选择服务并填写应用凭据，或使用已保存的账号。
3. 私聊机器人，发送 One 显示的 `/pair …` 指令。在 Mac 上确认发送者，为指定项目选择权限。初次使用建议先选「仅看状态」。
4. 发送 `/projects` 查看已授权项目。需要执行任务时，在 Mac 上选择「允许操作」，再用 `/list` 查看会话，或用 `/new P1` 按默认选择为项目 P1 新建会话。用 `/new claude P1` 或 `/new codex P1` 可单独指定本次的 Agent。

每个插件独立运行。Full Access 允许 Agent 在项目目录外操作，请按需启用。真实账号的消息投递仍待验证。

## 如何安装和更新

本仓库公开展示条目、权限和审核记录。One 从应用自带的签名目录安装插件。升级到 0.2.2 后，请在「设置 → 插件 → 已安装」中按提示原地更新。四个插件包已重新构建，从 0.2.1 升级时即使插件版本号不变也会显示「插件包已变更」。无需卸载，更新会保留钥匙串中的账号凭据。重新启用远程控制，连接渠道并按提示配对。

RockshinX includes Desktop by default. Rockshin One installs its bundled plugins from **Settings → Plugins**. This directory provides metadata and verification records for both apps.

## 维护与反馈

[维护指南](CONTRIBUTING.md) 说明变更审核与撤销流程。反馈问题时请提供应用版本、插件 ID、操作步骤和脱敏后的错误信息。请勿上传聊天记录、二维码、凭据或配对码。
