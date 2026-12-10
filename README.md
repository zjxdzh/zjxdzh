# 你好，我是 zjxdzh

Android × AI Agent。把桌面级运行时搬进手机，并做成能日常使用的小工具。

我做两个生态的插件：Operit 上的 ToolPkg（一个自己主导的桌宠、两个参与共建的侧栏），以及 DeepSeek Harness 本身的桌面插件。

## 作品

### DeepSeek 查余额桌宠 · 主要开发者

Operit 平台的 ToolPkg 插件（`com.deskpet`）。桌面宠物形态的 DeepSeek 余额查询工具：启动即唤醒，长按 2 秒隐藏；台词与皮肤完全可自定义，包内附面向 AI 的改包指南，用户可以让 AI 自己拆包换形象。

| | |
| --- | --- |
| 最新版本 | v1.8.1 |
| 首次发布 | 2026-09-12 |
| 市场数据 | **4,041** 次下载 · 26 赞 · 28 条评论 |
| 技术要点 | 从 Operit 本机模型配置读取 API Key，余额请求只发往 `api.deepseek.com/user/balance`，不外传、不落盘 |
| 迭代记录 | 1.0.0 → 1.8.1：悬浮窗兼容、坐标 bug、按压/释放音效、移除 `pet_move` 工具、自定义计价修复 |

发布者凭证 —— Operit 应用内「包管理」页面，作者与分享者均为本账号：

[![Operit 包管理页面：作者 zjxdzh、分享者 zjxdzh，下载量 4041，点赞 26，评论 28](assets/deskpet-market.jpg)](https://github.com/zjxdzh/zjxdzh/blob/main/assets/deskpet-market.jpg)

*点击查看原图。同一账号在 OperitForge 亦留有 [v1.0.0 / v1.0.1 的 GitHub 发布记录](https://github.com/zjxdzh/OperitForge/releases)。*

### 现在在干嘛 · 主要开发者

DeepSeek Harness 的桌面插件（`local-now-desktop`）。输入框上方点一下，用当前对话自己的模型读这一轮的记录，两三句话说明 agent 在做什么、为什么、做到哪一步；也可以直接敲 `/now`。

| | |
| --- | --- |
| 仓库 | [zjxdzh/local-now-desktop](https://github.com/zjxdzh/local-now-desktop) |
| 首次发布 | 2026-12-10 · v0.1.0 |
| 实现 | Host 端注册 `/now` 命令并折叠本轮会话事件（目标、最近发言、12 个动作、todo 计划、轮次与用时），客户端在 `conversation.input.dock` 槽位渲染胶囊与结果卡片 |
| 设计取舍 | 只在点按时调用一次模型，不轮询、不后台消耗额度；旁白只依据本轮事件，不新增外部服务 |
| 安装 | `dsh plugin --profile web add github:zjxdzh/local-now-desktop` |

## 参与共建

### DeepSeek Harness 运行时侧栏 · 共同署名作者（2026-08 起）

Operit 官方示例插件 `com.operit.sidebar_deepseek_harness`，把 DeepSeek Harness 的 Web Runtime 跑在本机 Linux 回环地址上，由侧栏 WebView 承载官方 Web UI，并提供服务状态与启停控制。

上游 manifest 的作者字段为：

```
AAswordsman & luojiaping & 空悲切 & zjxdzh
```

- 署名出处：[`examples/sidebar_deepseek_harness/manifest.json`](https://github.com/AAswordman/Operit/blob/main/examples/sidebar_deepseek_harness/manifest.json)
- 我负责的部分：插件打包与版本发布、宿主 API 适配、兼容性验证
- 我发布的版本：[v0.1.0](https://github.com/zjxdzh/OperitForge/releases/tag/package-com-operit-sidebar-deepseek-harness-v0.1.0)（2026-08-14）→ [v0.7.2](https://github.com/zjxdzh/OperitForge/releases/tag/package-com-operit-deepseek-harness-v0.7.2)（2026-09-11）→ [v0.7.3](https://github.com/zjxdzh/OperitForge/releases/tag/package-com-operit-deepseek-harness-v0.7.3)（2026-09-13）
- 该插件发布资产的累计下载：8,941 次（v0.7.2，项目数据，非个人数据）

### 侧边栏酒馆 · 维护与发布

`com.operit.sidebar_sillytavern`，在侧栏中直接打开本地 SillyTavern。

- 上游示例：[`examples/sidebar_sillytavern`](https://github.com/AAswordman/Operit/tree/main/examples/sidebar_sillytavern)
- 我发布：[v0.1.1](https://github.com/zjxdzh/OperitForge/releases/tag/package-com-operit-sidebar-sillytavern-v0.1.1)（2026-09-15，846 次下载）
- 我负责的部分：版本维护与发布

## 时间线

| 日期 | 事件 |
| --- | --- |
| 2026-08-03 | 提出平板模式边缘侧滑呼出侧边栏的功能提案 → [#871](https://github.com/AAswordman/Operit/issues/871) |
| 2026-08-14 | DeepSeek Harness 运行时侧栏在 Operit 落地 → [commit a4a9264](https://github.com/AAswordman/Operit/commit/a4a9264108dd7ca81360d2037e3c4a91b615ac84) |
| 2026-08-14 | 发布该侧栏包首个版本 v0.1.0 |
| 2026-09-11 | 发布 v0.7.2（8,941 次下载） |
| 2026-09-12 | 桌宠首次发布 |
| 2026-09-15 | 侧边栏酒馆 v0.1.1 |
| 2026-12 | 桌宠迭代至 v1.8.1，市场 4,041 下载 |
| 2026-12-10 | 发布「现在在干嘛」桌面插件 v0.1.0 → [local-now-desktop](https://github.com/zjxdzh/local-now-desktop) |

## 开源贡献

- [AAswordman/Operit #871](https://github.com/AAswordman/Operit/issues/871) — 平板模式边缘侧滑呼出/收起侧边栏。含复现环境、使用场景、期望行为与替代方案，被标记 `UI-UX`、`area:ui-layout`，由维护者认领并讨论。

## 关注方向

Android 应用与自动化 · AI Agent 运行时移植 · ToolPkg / MCP 生态

---

发布资产归档在 [OperitForge](https://github.com/zjxdzh/OperitForge)（由 Operit 发布流程自动生成，仅存放 release 资产）。数据截至 2026-12。
