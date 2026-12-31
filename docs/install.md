# 安装与能力降级说明

## 1. 一行命令装 Skill

```bash
npx skills add reuseboard/secondhand-post-drafter
```

支持开放 Agent Skills 格式的宿主（Claude Code、Codex CLI、Cursor、Gemini CLI、GitHub Copilot、Cline、Windsurf、Zed 等）读取仓库根目录的 `SKILL.md`。

## 2. 连接远程 MCP Server

```json
{
  "mcpServers": {
    "reuseboard": {
      "url": "https://reuseboard.com/mcp",
      "transport": "streamable-http"
    }
  }
}
```

- 传输：Streamable HTTP（SSE 已弃用，不提供）
- 认证：OAuth 2.0 Bearer；`/.well-known/oauth-protected-resource` 提供元数据
- 首次匿名起草无需登录；写操作（`save_listing`）与发布前需绑定自有账号

## 3. 按宿主能力降级

| 宿主类型 | 暴露工具 | 原因 |
|---|---|---|
| 默认（完整工具集） | 4 个 | 支持 MCP 写工具与显式确认 |
| 只读宿主（如禁止浏览器/表单提交的计算机使用模式） | 3 个（隐藏 `save_listing`） | 避免在宿主侧越权写操作 |

服务端通过请求头 `x-reuseboard-host` 选择能力档位（对应 `HOST_PROFILES`）；**不承诺各端能力完全一致**。

## 4. 当前不可用的入口

- Anthropic 官方目录与 OpenAI ChatGPT Connectors / Apps：因地区政策，中国个人身份当前不可提交；支持地区用户仍可自行把 `https://reuseboard.com/mcp` 配成自定义连接器。
- 不进 Apple App Store、Google Play 或浏览器扩展商店。

## 5. 验证安装

向 Agent 输入：

> 我有一把 Herman Miller Aeron 椅子，奥斯汀自提，帮我起草 Craigslist 和 Facebook Marketplace 文案。

正确行为：输出逐字段来源标注、列出价格/成色/交付方式待确认问题，**不**自动保存、不自动发布、不生成收款信息。
