# 能力矩阵与合规清单

## 工具权限

| 工具 | readOnlyHint | destructiveHint | 是否写库 | 说明 |
|---|---|---|---|---|
| `draft_listing` | true | false | 否 | 仅会话内临时草稿，不落库 |
| `compare_comparables` | true | false | 否 | 仅自有母数据，样本 <3 明确报 `insufficient_data` |
| `format_listing` | true | false | 否 | 生成预填包，不发布 |
| `save_listing` | false | true | 是 | 强制 `confirmed_by_person: true` 与逐字段确认；记录 `audit_log` |

**永不注册的工具**：`publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo`。误调用返回 `-32601`。

## 渠道分级

| 档位 | 平台 | 机制 | 用户需做什么 |
|---|---|---|---|
| A · 官方 API 直发 | eBay US | Sell Inventory API + OAuth | 在自有操作台逐项确认并点「确认发布」 |
| B · 预填包 + 跳转 | Facebook Marketplace、Craigslist、OfferUp、Mercari、Nextdoor | 声明式 `platform spec` 输出字段清单、文案、图片包与风险提示 | 自己在浏览器登录、填写并点「发布」 |
| C · 云端代操作已登录账号 | — | **禁止** | 不代持 Cookie、不代点发布、不批量提速、不绕风控 |

## B 档发布门（逐站发布清单）

`format_listing` 对每个 B 档 bundle 额外返回 `publish_gate`（纯声明式数据，**不含选择器 / Cookie / 会话 / 自动提交指令**）：

| 字段 | 内容 |
|---|---|
| `fill_steps` | 按平台表单顺序的字段步骤：`label` / `canonical_key` / `value`（已格式化）/ `value_type` / `source_tag` / `human_must_confirm` / `warnings` / `max_length` / `allowed_values`，`action` 恒为 `human_fill_in_own_browser` |
| `pre_publish_checks` | 发布前人工确认项（登录态、推断/未知字段、长度枚举、价格与交付方式、原图、条款、平台专项核对） |
| `launch_url` | 平台发布页跳转入口，在本机浏览器打开 |
| `stop_before` | 停在「发布 / Post / List」按钮前，不点击、不提交 |
| `b_tier_constraints` | 四条硬约束：不代持凭据 / 不代点最终提交 / 不批量不提速不绕风控 / 明示账号风险 |
| `risk_notice` / `terms_basis` | 平台账号风险与条款依据 |
| `host_browser_optional` | 宿主浏览器 MCP 可选增强说明（能力按宿主降级、不承诺能操作任何网站） |

**精确边界**：用户在本机浏览器保持登录 → Agent 只在本地按 `fill_steps` 逐站带出内容 → 每站停在发布按钮前让人确认 → 人点最后一下。凭据不出本机。可选配合宿主通用浏览器 MCP（Browser MCP 2.0 / browser-use MCP），**不是本 Skill / MCP Server 的工具或承诺**，不新增工具、不改 4 个工具的只读注解；能力按宿主降级，部分宿主能看到页面但无法点击或输入时自动退回纯预填包。详见 [`docs/install.md` 3.1 节](install.md)。

## 账号与渠道层（自有操作台，不新增 MCP 工具）

| 能力 | 机制 | 红线 |
|---|---|---|
| 登录 / 跨设备找回 | 邮箱一次性 magic link（只存 SHA-256 哈希）+ HttpOnly 签名 cookie + 匿名 workspace 认领 | 无密码；不代持平台凭据 |
| 多渠道状态看板 | `/listings`、`/api/channels`，`channel_listings` 五态统计 | 状态变更由人确认，不自动提交 |
| 售出下架 | `/api/sold` → `buildDelistPlan` 逐站下架待办（`launch_url` / `manual_checks` / `steps` / `stop_before`） | `no_auto_submit: true`、`action: human_delist_in_own_browser`，不自动代下架 |
| 鉴权 | MCP 侧静态 Bearer + `/.well-known/oauth-protected-resource`；操作台侧签名会话 | 未启用 DCR / 动态客户端注册，不谎称 OAuth AS |
| 数据权利 | `/api/export`、`/api/delete`，含渠道状态、成交信号与审计留痕 | 需登录会话，按 user_id 隔离 |

> 这一层补的是「起草之后」的账号与渠道闭环：所有动作都停在人确认之前，与 `FORBIDDEN_TOOLS`、B 档四条硬约束同口径。

## 数据与隐私

- 可比价数据口径：`tracked observations, not complete coverage`，仅自有库已登记观测样本、非全市场覆盖；样本 <3 返回 `insufficient_data`，不抓取第三方、不编造价格；
- 照片仅去 EXIF/GPS 与压缩，`ai_edited` 硬约束为 false，输入不留存于第三方服务；
- 每个字段标注 `user_text` / `photo` / `owned_library` / `inferred` / `unknown`，推断项必须列入待确认问题；
- 不抓取 Craigslist / Facebook Marketplace / OfferUp / Mercari 页面或库存；
- 短链只带 `draft_id`，不回传宿主对话正文；
- 一键导出与删除：[Reuseboard Privacy](https://reuseboard.com/privacy)。
