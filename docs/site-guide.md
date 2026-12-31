# 自有操作台使用说明（site guide）

> 触达在 Skill，确权在自有域。`secondhand-post-drafter` 只负责起草与预填；账号、渠道状态、售出收尾与数据权利在 `https://reuseboard.com` 操作台完成。**不新增 MCP 工具**，4 个工具与只读边界不变。

## 1. 完整链路（人确认口径）

| 步 | 在哪做 | 做什么 | 谁点最后一下 |
|---|---|---|---|
| 1 | Agent 宿主 | `draft_listing` → `format_listing` → `save_listing` 起草并保存母数据 | 用户逐项确认字段 |
| 2 | `/signin` | 邮箱一次性 magic link 登录（无密码），匿名草稿可用认领短链找回 | 用户点邮件链接 |
| 3 | `/inventory` | 查看母数据、来源标注与待确认问题 | — |
| 4 | `/publish/:id` | 勾选平台、逐平台价格覆盖，生成逐站 `publish_gate` 发布门清单 | 用户在本机浏览器点「发布」 |
| 5 | `/publish/:id` → 「登记到状态看板」 | 把 B 档渠道登记为 `prepared`（只登记状态，不发布） | 用户点击登记 |
| 6 | `/listings` | 多渠道状态看板；人工确认「标记已发布 / 已下架」 | 用户逐项确认 |
| 7 | `/listings` → 「标记售出」 | 生成逐站下架待办清单（跳转入口、核对项、有序步骤、停在删除按钮前） | 用户在本机浏览器点删除 |
| 8 | `/settings` | 导出全部数据 JSON / 删除账号与全部数据 | 用户手动操作 |

## 2. 端点一览

| 端点 | 方法 | 说明 | 需登录 |
|---|---|---|---|
| `/api/health` | GET | `ok / db / specs / tools` 与 `capabilities`（发布门、看板、下架待办、magic link、邮件投递、DCR 状态） | 否 |
| `/api/auth/request-link` | POST | 生成并（配置邮件服务后）发送一次性登录链接 | 否 |
| `/auth/verify?token=…` | GET | 兑换链接、签发 HttpOnly 会话 cookie，可带 `claim` 认领匿名工作区 | 否 |
| `/api/logout` | POST | 清除会话 | 否 |
| `/api/prefill` | POST | 声明式预填包 + 逐站 `publish_gate`（纯信息，不写库） | 否 |
| `/api/channels/register` | POST | 人工点击后登记 B 档渠道为 `prepared` | 是 |
| `/api/channels` | GET | 渠道列表 + `summarizeChannels` 看板统计 | 是 |
| `/api/channels/status` | POST | 人工确认渠道状态（`published` / `delisted` / `prepared`） | 是 |
| `/api/sold` | POST | 标记售出 + `buildDelistPlan` 逐站下架待办 | 是 |
| `/api/delist-plan?item_id=…` | GET | 只读复看某物品的下架待办 | 是 |
| `/api/export` | GET | 导出账号、母数据、渠道、成交信号、审计留痕 | 是 |
| `/api/delete` | POST | 删除账号与全部数据 | 是 |
| `/.well-known/oauth-protected-resource` | GET | MCP 资源元数据（静态 Bearer；明确未启用 DCR） | 否 |

## 3. 逐站下架待办的数据结构（声明式）

`/api/sold` 返回的 `tasks[]` 每项含：

- `platform_id` / `platform_name` / `channel_status_label`
- `launch_url`：在本机已登录浏览器打开的跳转入口
- `manual_checks`：操作前核对项（登录态、同一物品、款项结清、停在按钮前、异常即停用）
- `steps`：有序人工步骤，`action` 为 `human_open_in_own_browser` / `human_locate_listing` / `human_compare_check` / `human_confirm_before_submit`
- `stop_before`：停在「删除 / Mark as sold / Delete」按钮前，不点击、不提交
- `delist_constraints` 与 `b_tier_constraints`：四条硬约束
- `no_auto_submit: true`、`requires_human_confirmation: true`、`automated_actions: 0`

**不含**选择器、Cookie、会话、自动提交指令；不调用任何第三方平台接口。

## 4. 账号与安全口径

- magic link 明文 token 只出现在一次性链接里，服务端只存 SHA-256 哈希；15 分钟有效、用后即废。
- 会话为 HMAC-SHA256 签名的 HttpOnly + SameSite=Lax cookie，30 天有效。
- 邮件发送走可配置适配器（`EMAIL_API_TOKEN`）；未配置时**不谎称已发送**，只在 `ALLOW_DEV_LINK=true` 的 dev 模式回显本机预览链接。
- MCP 侧仍是静态 `MCP_BEARER_TOKEN` 资源服务器，`oauth-protected-resource` 明确标注未启用 DCR；不冒充 OAuth 授权服务器。
- 不索取、不保存任何平台账号密码、Cookie 或已登录会话；不读取第三方平台页面。

## 5. 红线清单（越补越错）

C 档云端代持会话、浏览器自动化集群、无人值守批量/定时重发、绕风控/验证码、AI 修图、代议价/代发消息、跨第三方自动发布或自动下架 —— 一律不做，也是 `FORBIDDEN_TOOLS` 硬拦的对象。操作台只做「状态登记 + 人工待办清单」。

## 6. 本机验收（无需部署）

```bash
node reuseboard-phase1/scripts/verify-publish-gate.mjs      # 发布门一致性
node reuseboard-phase1/scripts/verify-product-uplift.mjs    # 本轮产品补齐自检
node --experimental-sqlite reuseboard-phase1/tests/node-server-smoke.mjs   # Node + SQLite 全链路
```
