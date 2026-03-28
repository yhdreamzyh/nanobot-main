# nanobot 项目说明（中文）

## 1. 项目目标与复杂度分析
`nanobot` 是一个轻量级个人 AI 助手框架，目标是把“大模型能力 + 工具调用 + 多聊天渠道接入”整合为一个可本地运行、可扩展、可长期运行的统一系统。

从代码结构看（`nanobot/`、`bridge/`、`tests/`、`docs/` 等），项目属于中等复杂度：
- 模块多，但职责边界清晰（CLI、Agent、Channel、Provider、Config、Tools）。
- 功能面广（多渠道、MCP、Web 搜索、Cron、Docker、插件机制）。
- 上手门槛不高，默认可通过 `nanobot onboard` + `nanobot agent` 快速跑通。

## 2. 项目定位
- 面向开发者和高级用户的 AI 助手框架。
- 支持命令行交互、网关常驻、多种聊天平台接入。
- 支持工具调用（文件、命令、Web、MCP、子代理、定时任务）。
- 适合构建私有 AI 助手、团队机器人、自动化工作流入口。

## 3. 核心能力
- 多 Provider 模型接入：OpenAI 兼容、Anthropic、Azure OpenAI、OAuth 类 Provider 等。
- 多渠道消息接入：Telegram、Feishu、Slack、Discord、微信生态、WhatsApp 等。
- 统一 Agent Loop：消息接收 -> 上下文构建 -> 模型推理 -> 工具调用 -> 回传。
- 会话与记忆：会话历史管理、上下文窗口控制、记忆整理。
- 工具系统：读写文件、目录、命令执行、网页搜索/抓取、消息转发、MCP、Spawn 子代理。
- 运维支持：Docker / Compose / Linux service 运行方式。

## 4. 架构概览
典型运行链路如下：
1. 渠道或 CLI 接收用户消息。
2. `MessageBus` 将消息送入 `AgentLoop`。
3. `AgentLoop` 构建上下文并调用模型。
4. 模型触发工具调用时，通过 `ToolRegistry` 执行并回填结果。
5. 最终回复通过总线返回对应渠道。

关键模块对应目录：
- `nanobot/cli/`：命令行入口（onboard、agent、gateway、status、channels、provider）。
- `nanobot/agent/`：核心推理循环、上下文、工具调度、子代理。
- `nanobot/channels/`：各聊天平台适配器与管理器。
- `nanobot/providers/`：模型服务适配与路由。
- `nanobot/config/`：配置模型、加载与路径逻辑。
- `nanobot/session/`：会话持久化。
- `nanobot/security/`：网络访问与安全策略。

## 5. 配置模型（五层）
根配置结构为：
- `agents`：默认模型、workspace、温度、工具迭代上限、时区。
- `channels`：全局消息发送行为和各渠道配置段。
- `providers`：各模型服务的 `apiKey/apiBase/extraHeaders`。
- `gateway`：监听地址、端口、心跳策略。
- `tools`：Web、exec、workspace 限制、MCP 服务器配置。

默认配置文件路径：`~/.nanobot/config.json`
默认工作区路径：`~/.nanobot/workspace`

## 6. 适用场景
- 个人知识助手与命令行开发助手。
- 多平台统一机器人（例如 Telegram + Feishu + Slack）。
- 需要 MCP 外部工具生态接入的 Agent 系统。
- 对隐私和可控性有要求的本地/自托管场景。

## 7. 生产使用建议（摘要）
- 建议开启：`tools.restrictToWorkspace = true`。
- 非必要关闭：`tools.exec.enable`。
- 严格配置渠道白名单（`allowFrom`），避免全开放。
- API Key 不要入库，使用环境隔离与定期轮换。
- Docker 长期运行时持久化 `~/.nanobot` 并做好备份。

## 8. 版本与兼容性
- 包名：`nanobot-ai`
- Python 要求：`>=3.11`
- 当前源码版本（`pyproject.toml`）：`0.1.4.post6`

---
如需直接上手，请继续阅读同目录 `使用文档_CN.md`。
