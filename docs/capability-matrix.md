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

## 数据与隐私

- 图片仅去 EXIF/GPS 与压缩，`ai_edited` 硬约束为 false；
- 每个字段标注 `user_text` / `photo` / `owned_library` / `inferred` / `unknown`，推断项必须列入待确认问题；
- 不抓取 Craigslist / Facebook Marketplace / OfferUp / Mercari 页面或库存；
- 短链只带 `draft_id`，不回传宿主对话正文；
- 一键导出与删除：[Reuseboard Privacy](https://reuseboard.com/privacy)。
