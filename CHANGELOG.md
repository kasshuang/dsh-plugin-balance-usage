# 更新日志

## 1.0.3 — 2026-12-28

- 修复 DSH 0.4 插件详情页提示“插件声明的详细介绍文件无效”的问题：`locale/en.json` 与 `locale/zh.json` 的 `meta.detail` 改为包内 Markdown 路径 `docs/DETAIL.en.md` / `docs/DETAIL.zh.md`，并将原介绍正文迁移到对应语言文件。
- `docs/DETAIL.md` 仍保留为详细设计与取舍说明。

## 1.0.2 — 2026-12-28

- 适配 DSH 0.4.x：客户端把账户远程服务声明为 `remote:account`，修复在 DSH 0.4.0-rc.1 上侧栏账号会话无法注入的问题。
- `engines.dsh` 与 `dsh.compatibility.dsh` 增加 `>=0.4.0-rc.1 <0.5.0-0` 支持范围。
- 更新 `market/index.json` 与 `market/awesome-dsh-plugin-entry.yml` 到 1.0.2，并补齐 dsh-plugin-profile-sync 已发布版本记录。

## 1.0.1

- 「主线」与折叠分组从浏览器 localStorage 迁到 `~/.dsh/plugin-settings/balance-usage.json`（Host 侧读写），配合 `dsh-plugin-profile-sync` 可在换机后沿用同一套设置；localStorage 保留为离线兜底。
- 新增 Host 路由 `GET/POST /plugins/balance-usage/prefs`，与用量路由同样只接受同源请求。

## 1.0.0

首个公开版本。

- 侧栏底部入口：显示账户余额与今日 Token 用量，窄轨模式收为图标 + 状态点。
- 入口数字自动刷新：面板关着 30 秒、开着 15 秒，窗口重获焦点或标签页回到前台时立即补刷，不必点开面板就能看到余额与用量变化。
- 面板：充值 / 赠送余额、今日 / 累计用量、输入 / 输出 / 缓存读取（含缓存命中率）、近 14 天柱状图。
- 按运营商 / 模型分组，可折叠；星标设置「主线」，决定侧栏显示的数字。
- 桌面版在应用内以主内容区标签页打开官方用量页（复用宿主账号态）；Web 版回退新标签页。
- 跟随主题令牌（浅色 / 深色 / 跟随系统）与界面语言（中 / 英），支持键盘操作与焦点管理。
- 用量由本机会话日志聚合，不上传数据。
