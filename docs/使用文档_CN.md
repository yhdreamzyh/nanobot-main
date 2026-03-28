# nanobot 使用文档（中文）

## 1. 安装前准备
- Python 3.11 或更高版本。
- 建议先确认命令可用：`python --version`、`pip --version`。
- 可选：Docker / Docker Compose（用于容器部署）。

## 2. 安装方式

### 2.1 从源码安装（开发模式）
在项目根目录执行：
```bash
pip install -e .
```

### 2.2 从 PyPI 安装（稳定版）
```bash
pip install nanobot-ai
```

### 2.3 使用 uv 安装
```bash
uv tool install nanobot-ai
```

安装后验证：
```bash
nanobot --version
```

## 3. 5 分钟快速开始

### 步骤 1：初始化
```bash
nanobot onboard
```
这一步会创建或刷新：
- 配置文件：`~/.nanobot/config.json`
- 工作区：`~/.nanobot/workspace`

### 步骤 2：配置 API Key 与模型
打开 `~/.nanobot/config.json`，至少设置：
- `providers.<provider>.apiKey`
- `agents.defaults.model`

示例：
```json
{
  "providers": {
    "openrouter": {
      "apiKey": "sk-or-v1-REPLACE_ME"
    }
  },
  "agents": {
    "defaults": {
      "provider": "openrouter",
      "model": "anthropic/claude-opus-4-5"
    }
  }
}
```

### 步骤 3：自检
```bash
nanobot status
```
确认 `Config`、`Workspace`、`Model` 显示正常。

### 步骤 4：单轮对话
```bash
nanobot agent -m "Hello"
```

### 步骤 5：交互对话
```bash
nanobot agent
```
退出方式：`exit`、`quit`、`/exit`、`/quit`、`:q` 或 `Ctrl+D`。

## 4. 常用 CLI 命令

| 命令 | 说明 |
|---|---|
| `nanobot onboard` | 初始化或刷新配置与工作区 |
| `nanobot onboard --wizard` | 交互式引导配置 |
| `nanobot agent -m "..."` | 单次消息调用 |
| `nanobot agent` | 进入持续交互模式 |
| `nanobot gateway` | 启动网关（常驻） |
| `nanobot status` | 查看配置、工作区、模型状态 |
| `nanobot channels status` | 查看渠道启用状态 |
| `nanobot channels login <channel>` | 渠道认证登录 |
| `nanobot provider login openai-codex` | OAuth Provider 登录 |

## 5. 关键参数与默认值
- `agents.defaults.workspace`: `~/.nanobot/workspace`
- `agents.defaults.model`: `anthropic/claude-opus-4-5`
- `agents.defaults.provider`: `auto`
- `agents.defaults.maxTokens`: `8192`
- `agents.defaults.contextWindowTokens`: `65536`
- `agents.defaults.maxToolIterations`: `40`
- `agents.defaults.timezone`: `UTC`
- `gateway.port`: `18790`
- `channels.sendProgress`: `true`
- `channels.sendToolHints`: `false`
- `tools.exec.enable`: `true`
- `tools.restrictToWorkspace`: `false`

## 6. 多实例使用（推荐）
当你需要不同机器人实例（不同渠道或模型）时，建议每个实例独立配置与工作区：

```bash
nanobot onboard -c ~/.nanobot/config-telegram.json -w ~/.nanobot/workspace-telegram
nanobot onboard -c ~/.nanobot/config-discord.json -w ~/.nanobot/workspace-discord
```

运行时显式指定：
```bash
nanobot gateway -c ~/.nanobot/config-telegram.json
nanobot agent -c ~/.nanobot/config-discord.json -m "test"
```

## 7. 渠道与插件使用
- 查看可用渠道：
```bash
nanobot channels status
nanobot plugins list
```
- 渠道登录（如需要二维码或设备认证）：
```bash
nanobot channels login weixin
nanobot channels login whatsapp
```
- 渠道启停由配置中的 `channels.<name>.enabled` 控制。

## 8. Docker 部署

### 8.1 Docker Compose
```bash
docker compose run --rm nanobot-cli onboard
docker compose up -d nanobot-gateway
docker compose run --rm nanobot-cli status
docker compose logs -f nanobot-gateway
```

### 8.2 纯 Docker
```bash
docker build -t nanobot .
docker run -v ~/.nanobot:/root/.nanobot --rm nanobot onboard
docker run -d --name nanobot-gateway -v ~/.nanobot:/root/.nanobot -p 18790:18790 --restart unless-stopped nanobot gateway
```

## 9. 常见问题排查
- 报错 `No API key configured`：检查 `config.json` 是否填写了对应 provider 的 `apiKey`。
- `gateway` 端口异常：确认是否显式传了 `--port`，它会覆盖配置文件端口。
- 重新启动后配置丢失：容器模式是否挂载了 `~/.nanobot:/root/.nanobot`。
- 使用 `-c` 初始化后读取错配置：后续 `agent/gateway/status` 也要带同一 `-c`。
- 渠道收不到消息：先检查 `channels.<name>.enabled` 和 `allowFrom`。

## 10. 安全建议
- 生产环境建议：
  - 启用 `tools.restrictToWorkspace`。
  - 非必要关闭 `tools.exec.enable`。
  - 关闭 `channels.sendToolHints`。
  - 为每个渠道配置精确 `allowFrom` 白名单。
  - 使用最小权限账号运行并保护 `~/.nanobot` 目录权限。

---
如果你要二次开发渠道插件，可参考：`docs/CHANNEL_PLUGIN_GUIDE.md`。
