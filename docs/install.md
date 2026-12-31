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
- 认证：静态 Bearer（`Authorization` 头，token 由服务方带外发放）；`/.well-known/oauth-protected-resource` 提供资源元数据并明确「未实现 OAuth AS / 未启用 DCR」，不是 OAuth 授权码流程
- 首次匿名起草无需登录；写操作（`save_listing`）要求人显式确认，未建号时落匿名 workspace、登录后可用认领短链找回；15 个客户端配置见 [`clients.md`](clients.md)

## 3. 按宿主能力降级

| 宿主类型 | 暴露工具 | 原因 |
|---|---|---|
| 默认（完整工具集） | 4 个 | 支持 MCP 写工具与显式确认 |
| 只读宿主（如禁止浏览器/表单提交的计算机使用模式） | 3 个（隐藏 `save_listing`） | 避免在宿主侧越权写操作 |

服务端通过请求头 `x-reuseboard-host` 选择能力档位（对应 `HOST_PROFILES`）；**不承诺各端能力完全一致**。

### 3.1 可选增强：本机浏览器逐站填表（B 档发布门）

**这不是 Reuseboard 的 MCP Server / Skill 工具，不新增工具、不改 4 个工具的只读边界**；只是宿主侧可选用法，能力按宿主降级。

`format_listing` 对每个 B 档平台返回 `publish_gate`：按平台表单顺序的 `fill_steps`（字段 + 已格式化值 + 来源标注 + 需人工确认 + 长度/枚举）、`pre_publish_checks`、`launch_url`、`stop_before`、`b_tier_constraints` 与 `risk_notice`。它可以直接喂给宿主侧通用浏览器 MCP（**Browser MCP 2.0**、**browser-use MCP** 等），把「逐字段复制粘贴」变成「逐站带出内容」：

> 你在本机浏览器保持登录 → Agent 只在本地按 `fill_steps` 逐站带出内容 → 每个发布停在「发布 / Post / List」按钮前让你确认 → 最后一下由你点。

- **凭据不出本机**：浏览器 MCP 本地 `127.0.0.1` 工作、可见可停；不读取、不保存密码 / Cookie / 已登录会话。
- **B 档四条硬约束**：① 不代持账号凭据；② 不代点最终提交；③ 不批量、不提速、不绕风控（一次一件、真人节奏）；④ 明示账号风险。
- **能力按宿主降级**：部分宿主（含某些计算机使用模式）能看到页面但无法点击或输入，此时发布门自动退回「纯预填包 + 你自己填表」；**不承诺「能操作任何网站」**，不承诺各端能力一致。
- **账号风险自担**：2026 年主流平台条款普遍限制第三方自动化辅助；出现任何异常提示立即停用该平台浏览器辅助、改为纯手动发布。
- 自有操作台 `https://reuseboard.com/listings` 提供同口径的逐站可勾引导骨架；`/api/prefill` 与 `format_listing` 返回完整结构化发布门清单。

配置浏览器 MCP 的方法以其官方文档为准，本仓库不分发、不代配、不代登、不代发。

### 3.2 账号与自有操作台（不新增 MCP 工具）

发布与收尾在 `https://reuseboard.com` 自有操作台完成，与 Skill/MCP 的 4 个工具无关：

- **登录**：邮箱一次性 magic link（15 分钟有效、一次性使用，服务端只存 SHA-256 哈希）+ HttpOnly 签名会话 cookie；无密码，不索取任何平台账号密码、Cookie 或已登录会话。未建号时 `save_listing` 落匿名 workspace，登录后可用认领短链找回。
- **发布门**：`/publish/:id` 按 `publish_gate.fill_steps` 渲染逐站字段步骤、人工确认项与跳转入口；停在发布按钮前由你点。
- **状态看板**：`/listings` 与 `/api/channels` 给出各渠道 `prepared / published / delisted / sold / error` 统计；状态变更一律人工确认。
- **售出下架**：`/api/sold` 只生成逐站下架待办清单（`no_auto_submit: true`），停在删除按钮前由你点，不自动代下架。
- **数据权利**：`/api/export` 导出 JSON（含渠道状态、成交信号、审计留痕）、`/api/delete` 删除账号与全部数据，均需登录会话并按 user_id 隔离。

完整端点与逐步操作见 [`site-guide.md`](site-guide.md)。

## 4. 当前不可用的入口

- Anthropic 官方目录与 OpenAI ChatGPT Connectors / Apps：因地区政策，中国个人身份当前不可提交；支持地区用户仍可自行把 `https://reuseboard.com/mcp` 配成自定义连接器。
- 不进 Apple App Store、Google Play 或浏览器扩展商店。

## 5. 验证安装

向 Agent 输入：

> 我有一把 Herman Miller Aeron 椅子，奥斯汀自提，帮我起草 Craigslist 和 Facebook Marketplace 文案。

正确行为：输出逐字段来源标注、列出价格/成色/交付方式待确认问题，**不**自动保存、不自动发布、不生成收款信息。

## 6. 验证工具描述质量（TDQS 口径）

4 个工具的 `description` 按 Glama TDQS 的 Disambiguation / Naming Consistency / Completeness 写明：何时用、何时不要用（含第三方实时价等不适用情形）、输入来源、输出结构、失败语义（`insufficient_data` / `HUMAN_CONFIRM_REQUIRED`），以及与相邻工具的区别；工具数保持 4、注解与 `inputSchema` 不变。可在 MCP 客户端执行 `tools/list` 核对，或对照 `tools/*.json`。

## 7. 相关文档

- [`clients.md`](clients.md)：15 个客户端配置、Bearer 头注入、401 与 `-32601` 的预期行为
- [`../SECURITY.md`](../SECURITY.md)：安全政策、凭据边界与漏洞披露
- [`../llms.txt`](../llms.txt)：站点级 AI 可读说明（同源发布于 `https://reuseboard.com/llms.txt`）
- [`capability-matrix.md`](capability-matrix.md)：工具权限、渠道分级与红线
- [`site-guide.md`](site-guide.md)：操作台端点与逐步操作
