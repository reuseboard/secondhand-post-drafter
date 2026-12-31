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

远程 MCP 使用**静态 Bearer token**（服务方带外发放，客户端在 `Authorization` 头注入）：不带 token 请求 `/mcp` 返回 401；**未实现 OAuth 授权服务器、未启用 DCR**（`oauth_dcr:false`），不是 OAuth 授权码流程。15 个客户端的配置写法见 [`docs/clients.md`](docs/clients.md)。匿名起草可在本地用 `SKILL.md` 完成；`save_listing` 写操作要求人显式确认，未建号时落匿名 workspace、登录后可用认领短链找回。

## 能做什么

| 工具 | 权限 | 说明 |
|---|---|---|
| `draft_listing` | 只读 | 一句话 + 照片 → 结构化草稿、字段来源标注、待确认问题、可比价区间（样本不足返回 `insufficient_data`） |
| `compare_comparables` | 只读 | 仅基于 Reuseboard 自有母数据给区间，附样本数与时间；不抓取第三方平台 |
| `format_listing` | 只读 | 按声明式平台配置输出 5 个美国本地平台的字段预填包、跳转入口与逐站 `publish_gate` 发布门清单，另标 eBay 官方 API 待确认 |
| `save_listing` | 写操作 | 人显式确认后写入母数据；未建号写匿名工作区并返回认领短链 |

**明确不提供**：`publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo`。

## 自有操作台：把「起草之后」接上

Skill 负责触达与起草，账号、渠道状态与收尾在 `https://reuseboard.com` 自有操作台完成（不新增 MCP 工具）：

| 环节 | 操作台能力 | 边界 |
|---|---|---|
| 登录 / 跨设备找回 | 邮箱一次性 magic link（服务端只存 SHA-256 哈希）、HttpOnly 签名会话 cookie、匿名工作区认领 | 无密码；不索取平台账号密码、Cookie 或已登录会话 |
| 逐站发布门 | `/publish/:id` 按 `format_listing` 的 `publish_gate` 渲染字段步骤、人工确认项、跳转入口 | 停在「发布」按钮前由人点，不代填、不代点 |
| 多渠道状态看板 | `/listings` 统计各渠道 `prepared / published / delisted / sold / error`，人工确认状态变更 | 只登记状态，不自动提交到第三方平台 |
| 售出下架 | 一处「标记售出」→ 生成逐站下架待办清单（跳转入口、核对项、停在删除按钮前） | `no_auto_submit: true`，绝不自动代下架 |
| 数据权利 | 一键导出 JSON（含渠道状态、成交信号、审计留痕）与删除账号 | 需登录会话，按 user_id 隔离 |

详见 [`docs/site-guide.md`](docs/site-guide.md)。

## 渠道分级（诚实边界）

- **一键直发（eBay US）**：官方 Sell Inventory API + OAuth，需人在自有操作台点「确认发布」；
- **一键备料、跳转发布（Facebook Marketplace / Craigslist / OfferUp / Mercari / Nextdoor）**：只输出按字段排好的内容、逐站 `publish_gate` 发布门清单与风险提示，由你在自己浏览器登录并点「发布」。

### 逐站登录 / 认证 / 风控注意事项

发布与下架都在**你本人已登录的浏览器**完成；下表是该平台的认证与条款要点，用于判断能不能用第三方辅助、以及出现异常时何时停用。本工具不代登录、不代持 Cookie、不读取会话。

| 平台 | 登录与认证 | 条款 / 风控要点 | 发布页入口 |
|---|---|---|---|
| eBay US | 卖家账号 + 官方 OAuth（A 档，待开发者审核与凭据） | 官方 Sell Inventory API 允许授权下创建刊登；首版走 Inventory API，`publishOffer` 需幂等键 | `https://www.ebay.com/sell` |
| Craigslist | 本人账号 / 邮箱验证 | 条款禁止 robots / spiders / scrapers 等自动化访问，有 3Taps 诉讼先例；纯文本排版、绝不抓取与代发 | `https://www.craigslist.org/` |
| Facebook Marketplace | Meta 账号本人登录，可能触发二次验证 | Meta 自动化数据收集政策禁止未经书面许可用 API 之外的自动化方式；无公开第三方发布 API | `https://www.facebook.com/marketplace/create/item` |
| Mercari | 本人账号登录 | 条款明禁「非平台提供的自动化方式」；成色枚举与运费需页面实测 | `https://www.mercari.com/sell/` |
| Nextdoor | 邻里社区账号本人登录 | 无公开第三方发布 API；需遵守社区发帖规则，仅作文字预填 | `https://nextdoor.com/for_sale/` |
| OfferUp | 本人账号或官方 App 登录 | 无公开第三方发布 API；不做浏览器自动化或会话代持 | `https://offerup.com/post` |

> 通用：2026 年主流平台条款普遍限制第三方自动化辅助；如出现任何异常提示，立即停用该平台预填包并改为纯手动发布。逐站字段顺序、长度与枚举由 `platform spec` 声明式给出，字段清单见 `format_listing` 的 `publish_gate.fill_steps`。

**数据口径声明**：可比价只来自 Reuseboard 自有母数据已登记的观测样本（挂牌/成交），`tracked observations, not complete coverage`，非全市场覆盖；样本少于 3 条明确返回 `insufficient_data: true`，不抓取第三方平台、不编造价格。照片仅去 EXIF/GPS 与压缩、不做 AI 美化，照片输入与用户原话不作为第三方平台抓取依据，草稿输入不留存于第三方服务。

**可选增强（不是本 Skill / MCP Server 的工具）**：配合宿主通用浏览器 MCP（Browser MCP 2.0 / browser-use MCP），可在本机已登录浏览器按 `fill_steps` 逐站带出内容、停在发布按钮前由你确认，省掉复制粘贴；**能力按宿主降级、不承诺「能操作任何网站」**。见 [`docs/install.md` 3.1 节](docs/install.md)。

不做浏览器自动化、不代持 Cookie、不批量提速、不绕风控。

## 示例对话

见 [`examples/conversations.md`](examples/conversations.md)。

## 文档

- [`docs/install.md`](docs/install.md)：各宿主安装、能力降级与账号/操作台
- [`docs/clients.md`](docs/clients.md)：15 个 MCP 客户端配置、Bearer 头注入与故障排查
- [`docs/site-guide.md`](docs/site-guide.md)：操作台使用说明（登录 → 发布门 → 看板 → 售出下架 → 导出/删除）
- [`docs/capability-matrix.md`](docs/capability-matrix.md)：工具权限、渠道分级与合规清单
- [`tools/*.json`](tools/)：4 个工具的 JSON Schema 与 MCP 注解（描述按 TDQS 口径写明何时用 / 何时不用 / 输入输出 / 与相邻工具的区别）
- [`SECURITY.md`](SECURITY.md)：安全政策、凭据边界与漏洞披露
- [`llms.txt`](llms.txt)：站点级 AI 可读说明（同源发布于 `https://reuseboard.com/llms.txt`）

## 许可

MIT。品牌名 Reuseboard 与自有服务代码不在本仓库授权范围内。
