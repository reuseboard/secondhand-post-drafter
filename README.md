# secondhand-post-drafter

> 把一句话和照片起草成美国二手闲置刊登文案，并生成各平台预填包。
> **只整理信息，不碰钱、不代持凭据、不代点发布、不 AI 修图。**

触达在 Skill，确权在自有域：本仓库是开放格式 Skill 本体（MIT），账号、母数据与渠道投递在 [Reuseboard](https://reuseboard.com) 自有服务完成。

## 安装

```bash
# skills.sh（覆盖 Claude Code / Codex / Cursor / Gemini CLI / Copilot 等）
npx skills add reuseboard/secondhand-post-drafter
```

连接远程能力（可选，用于跨平台格式适配与母数据保存）：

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

OAuth 2.0 Bearer 授权在首次写操作时触发；匿名起草不要求登录。

## 能做什么

| 工具 | 权限 | 说明 |
|---|---|---|
| `draft_listing` | 只读 | 一句话 + 照片 → 结构化草稿、字段来源标注、待确认问题、可比价区间（样本不足返回 `insufficient_data`） |
| `compare_comparables` | 只读 | 仅基于 Reuseboard 自有母数据给区间，附样本数与时间；不抓取第三方平台 |
| `format_listing` | 只读 | 按声明式平台配置输出 5 个美国本地平台的字段预填包、跳转入口与逐站 `publish_gate` 发布门清单，另标 eBay 官方 API 待确认 |
| `save_listing` | 写操作 | 人显式确认后写入母数据；未建号写匿名工作区并返回认领短链 |

**明确不提供**：`publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo`。

## 渠道分级（诚实边界）

- **一键直发（eBay US）**：官方 Sell Inventory API + OAuth，需人在自有操作台点「确认发布」；
- **一键备料、跳转发布（Facebook Marketplace / Craigslist / OfferUp / Mercari / Nextdoor）**：只输出按字段排好的内容、逐站 `publish_gate` 发布门清单与风险提示，由你在自己浏览器登录并点「发布」。

**可选增强（不是本 Skill / MCP Server 的工具）**：配合宿主通用浏览器 MCP（Browser MCP 2.0 / browser-use MCP），可在本机已登录浏览器按 `fill_steps` 逐站带出内容、停在发布按钮前由你确认，省掉复制粘贴；**能力按宿主降级、不承诺「能操作任何网站」**。见 [`docs/install.md` 3.1 节](docs/install.md)。

不做浏览器自动化、不代持 Cookie、不批量提速、不绕风控。

## 示例对话

见 [`examples/conversations.md`](examples/conversations.md)。

## 文档

- [`docs/install.md`](docs/install.md)：各宿主安装与能力降级说明
- [`docs/capability-matrix.md`](docs/capability-matrix.md)：工具权限、渠道分级与合规清单
- [`tools/*.json`](tools/)：4 个工具的 JSON Schema 与 MCP 注解

## 许可

MIT。品牌名 Reuseboard 与自有服务代码不在本仓库授权范围内。
