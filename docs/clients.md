# MCP 客户端配置

本页给出把 `https://reuseboard.com/mcp` 接入常见 MCP 客户端的写法。远程传输为 **streamable-http**，鉴权为**静态 Bearer**：服务端只从 `Authorization: Bearer <token>` 读取并与 `MCP_BEARER_TOKEN` 比对，**不提供 query 参数 token、不支持 OAuth 授权码流程、未启用 DCR**（`oauth_dcr:false`）。

> 配置字段以各客户端官方文档为准；下表「配置入口」是常见位置，不同版本可能改名。若客户端不支持自定义请求头，请用其提供的 header / 环境变量机制注入 `Authorization`，或先只在本地用 Skill 起草（不连远程 MCP 也能用 `SKILL.md`）。

## 通用配置片段

```json
{
  "mcpServers": {
    "reuseboard": {
      "type": "http",
      "url": "https://reuseboard.com/mcp",
      "headers": {
        "Authorization": "Bearer <YOUR_MCP_BEARER_TOKEN>"
      }
    }
  }
}
```

部分客户端用 `transport: "streamable-http"` 代替 `type: "http"`，或用 `command` + `args` 启动本地桥接；核心三要素不变：**URL、`Authorization` 头、streamable-http 传输**。`<YOUR_MCP_BEARER_TOKEN>` 由服务方带外发放，不在本仓库、不在对话里粘贴，也不要提交到任何 git 仓库。

## 15 个客户端的配置入口

| # | 客户端 | 配置入口 | 备注 |
|---|---|---|---|
| 1 | Claude Code | `claude mcp add --transport http reuseboard https://reuseboard.com/mcp --header "Authorization: Bearer <token>"` | 也可用项目级 `.mcp.json` 的 `mcpServers` |
| 2 | Claude Desktop | `claude_desktop_config.json` → `mcpServers` | 远程 HTTP 支持随版本变化，必要时用本地桥接 |
| 3 | Cursor | `~/.cursor/mcp.json` 或项目 `.cursor/mcp.json` → `mcpServers` | 支持 `headers` |
| 4 | VS Code (Copilot agent mode) | 工作区 `.vscode/mcp.json` → `servers` / `mcpServers` | 字段名为 `type: "http"` 或 `transport` |
| 5 | Windsurf | `~/.codeium/windsurf/mcp_config.json` → `mcpServers` | 支持自定义 header |
| 6 | Cline | VS Code 扩展设置 → MCP Servers → 配置文件 `mcp_settings.json` | 填 `url` + `headers` |
| 7 | Roo Code | 扩展 MCP 设置 → `mcp_settings.json` | 同 Cline 谱系 |
| 8 | Zed | `settings.json` → `context_servers` | 需按其 schema 填 `url` 与 header |
| 9 | Continue | `config.yaml` / `config.json` → `mcpServers` | 支持 streamable-http |
| 10 | Gemini CLI | `~/.gemini/settings.json` → `mcpServers` | 支持 `httpUrl` / `headers` |
| 11 | Codex CLI | `~/.codex/config.toml` → `[mcp_servers.reuseboard]` | TOML 写法，需带 bearer 头 |
| 12 | LibreChat | `librechat.yaml` → `mcpServers` | 支持自定义 header |
| 13 | Cherry Studio | 设置 → MCP 服务器 → 添加（类型选 HTTP / streamable） | 图形界面填 URL 与 header |
| 14 | 5ire | 设置 → MCP / Tools → 添加 HTTP server | 图形界面填 URL 与 header |
| 15 | Open WebUI | 经 MCP-to-OpenAPI 桥接或外部 MCP 代理接入 | 非原生直连，需桥接层转发 `Authorization` |

## 验证与故障

1. 不带 `Authorization` 请求 `/mcp` 应返回 **401 Unauthorized** 且带 `WWW-Authenticate: Bearer resource_metadata="https://reuseboard.com/.well-known/oauth-protected-resource"`；这是鉴权生效的正常表现，不是服务故障。
2. 客户端 `tools/list` 应只出现 4 个工具：`draft_listing`、`compare_comparables`、`format_listing`、`save_listing`。调用 `publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo` 一律返回 `-32601`（永不注册）。
3. `/api/health` 的 `capabilities.oauth_dcr` 为 `false`；若某客户端强制要求 OAuth 授权码 / DCR，说明该客户端与此静态 Bearer 部署暂不兼容，改用 `SKILL.md` 本地起草或等待真 OAuth AS 升级。
4. 工具描述与 JSON Schema 见 [`../tools/`](../tools/)，能力与红线见 [`capability-matrix.md`](capability-matrix.md)，站点级 AI 说明见 [`../llms.txt`](../llms.txt)。
