# 安全政策与凭据边界

## 支持范围

公开仓库 `reuseboard/secondhand-post-drafter` 是开放格式 Skill 本体（MIT），包含 `SKILL.md`、4 个工具 JSON Schema、安装与能力矩阵文档。远程 MCP Server、自有操作台与母数据库运行在 `https://reuseboard.com`，其代码不在本仓库授权范围内。

## 我们不碰什么

- **不代持凭据**：不索取、不存储、不转发任何平台账号密码、Cookie、会话或已登录浏览器状态；本机浏览器保持登录时，凭据始终留在本机。
- **不代点发布 / 不代下架**：B 档 `fill_steps` 的 `action` 恒为 `human_fill_in_own_browser`，`stop_before` 停在「发布」按钮前；售出下架待办 `no_auto_submit: true`、`action: human_delist_in_own_browser`，停在删除按钮前。
- **不自动化、不绕风控**：无浏览器自动化集群、无无人值守批量或定时重发、无验证码 / 风控绕过、无 AI 修图、无代议价或代发消息。
- **永不注册的工具**：`publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo`，误调用返回 `-32601`。

## 凭据与数据

| 项 | 处理方式 |
|---|---|
| MCP 鉴权 | 静态 `MCP_BEARER_TOKEN`，只从 `Authorization: Bearer` 头比对；由服务方带外发放。**未实现 OAuth 授权服务器、未启用 DCR**（`oauth_dcr:false`），不冒充 AS。token 不写入仓库、不写入日志、不进对话 |
| 操作台登录 | 邮箱一次性 magic link（15 分钟、一次性），服务端**只存 token 的 SHA-256 哈希**；HttpOnly + SameSite=Lax 的 HMAC 签名会话 cookie；无密码 |
| 会话隔离 | `/api/export`、`/api/delete`、`/api/channels*`、`/api/sold` 均按会话 `user_id` 隔离，未登录返回 401 |
| 邮件发送 | 未配置 `EMAIL_API_TOKEN` 时**明确回显「链接未发送」**，绝不谎称已发送；`ALLOW_DEV_LINK` 仅用于本机验收，生产不开启 |
| 可比价 | 仅自有母数据已登记观测样本，`tracked observations, not complete coverage`；样本 < 3 返回 `insufficient_data`，不抓取第三方、不编造价格 |
| 照片 | 仅去 EXIF/GPS 与压缩，`ai_edited` 恒 false；输入不留存于第三方服务 |
| 数据权利 | 登录后可导出 JSON（含渠道状态、成交信号、审计留痕）或删除账号与全部数据，见 `/privacy` |

## 平台条款风险

2026 年主流平台条款普遍限制第三方自动化辅助。逐站登录 / 认证 / 风控注意事项见 [`README.md` 的对应表](README.md#逐站登录--认证--风控注意事项)。如出现任何异常提示，应立即停用该平台预填包并改为纯手动发布。本工具不代登录、不读取会话。

## 报告安全问题

请发邮件至 `privacy@reuseboard.com`（Email Routing 已启用），说明复现步骤、影响范围与是否涉及用户数据；不要公开粘贴 token、magic link 或会话 cookie。涉及法律与条款的请发 `legal@reuseboard.com`。我们不使用本仓库 issue 跟踪未披露的安全问题。

## 相关文档

- [`docs/capability-matrix.md`](docs/capability-matrix.md)：工具权限、渠道分级、发布门与账号渠道层红线
- [`docs/clients.md`](docs/clients.md)：15 个客户端配置与 Bearer 头注入
- [`docs/site-guide.md`](docs/site-guide.md)：操作台端点与逐步操作
- [`llms.txt`](llms.txt)：站点级 AI 可读说明
