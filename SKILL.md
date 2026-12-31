---
name: secondhand-post-drafter
title: Secondhand Post Drafter
description: 把一句话和照片起草成美国二手闲置的可发布文案，并生成各平台预填包。用于个人卖掉家具、消费电子、运动器材等 $100+ 闲置；只做信息整理与起草，不发布、不议价、不碰钱。
version: 0.1.0
author: Reuseboard
license: MIT
---

# Secondhand Post Drafter

> 触达在 Skill，确权在自有域。本 Skill 是只读/起草用的开放触手；账号、母数据与渠道投递在 Reuseboard 自有服务完成。

## 何时使用

用户表达以下意图时启用：

- 「帮我把这把椅子/相机/自行车挂出去」「我要卖掉这个」
- 「给这个闲置写个 eBay / Facebook Marketplace / Craigslist 文案」
- 「帮我估一下这个二手能卖多少」「把这张图整理成发帖信息」
- 「一次准备好几个平台的发帖内容」

## 严格边界（不可协商）

1. **只做信息操作**：识别、结构化、字段来源标注、可比价区间、跨平台文案适配、生成 `draft_id` 与预填包。
2. **不碰钱**：不生成收款码、支付链接、报价承诺；不代收、不代付、不抽佣。支付与交付由用户走原有体系（现金 / PayPal / 平台原有结算）。
3. **不代做最终决策**：不代发消息给陌生人、不代议价、不代承诺价格或时间、不代点「发布」。
4. **不造假**：图片只去 EXIF/GPS 与压缩，不做 AI 生成或大幅编辑；照片里看不到的属性留空或列入「待确认问题」，不猜品牌、型号、成色。
5. **不抓第三方平台**：不读取 Craigslist / Facebook Marketplace / OfferUp / Mercari 的页面或库存；可比价只来自自有母数据，样本不足时明确返回「数据不足」。
6. **不代持凭据**：不接管用户已登录账号，不做浏览器自动化，不保存 Cookie / 会话。

**明确不提供的能力**：`publish_to_platforms`、`pay`、`escrow`、`send_message`、`edit_image`、`enhance_photo`。

## 标准工作流

1. 调用 `draft_listing`：从用户原话与照片生成结构化草稿。每个字段必须带 `source_tag`：
   - `user_text`：来自用户明确陈述
   - `photo`：照片中清晰可见
   - `owned_library`：来自自有母数据
   - `inferred`：模型推断，**必须列入待确认问题**
   - `unknown`：未知，留空
   价格只给区间 + 样本数 + 样本时间；样本不足返回 `insufficient_data: true`，不编造价格。
2. 调用 `compare_comparables`（可选）：基于自有母数据给出同类挂牌/成交区间；样本不足明确返回「数据不足」。**数据口径**：只来自 Reuseboard 自有库已登记的观测样本，`tracked observations, not complete coverage`，非全市场覆盖；附样本数与样本时间，不抓取第三方平台、不编造价格。
   **照片输入明示**：`photo_refs` 只作引用，照片仅去 EXIF/GPS 与压缩、不做 AI 美化；照片里看不到的属性必须留空或列入 `questions_to_confirm`，不猜品牌、型号、成色；用户原话与照片输入不留存于任何第三方平台服务。
3. 调用 `format_listing`：按用户勾选的目标平台输出 `platform spec` 对应的字段清单、格式化文案与图片包说明，并为每个 B 档平台额外返回 **`publish_gate`（逐站发布门清单）**：按表单顺序排列的 `fill_steps`（字段 + 已格式化值 + 来源标注 + 需人工确认 + 长度/枚举限制）、`pre_publish_checks`（发布前人工确认项）、`launch_url`（跳转入口）、`stop_before`（停在发布按钮前）、`b_tier_constraints`（四条硬约束）与 `risk_notice`。严格区分：
   - **一键直发（eBay）**：仅 eBay 官方 API，仍需用户在自有服务点击确认；
   - **一键备料、跳转发布（其余平台）**：只给预填内容与发布门清单，由用户自己填写并点「发布」。
4. 调用 `save_listing`：**仅在用户显式确认后**写入母数据（未建号则写入匿名 workspace），返回 `draft_id` 与认领短链。发布环节再提醒建号，以便后续改价、下架与找回记录。

## 可选增强：宿主浏览器 MCP（B 档发布门）

**这不是本 Skill / 远程 MCP Server 提供的工具，也不新增任何工具**：4 个工具与只读边界不变。它只是安装文档里的可选用法，能力完全由宿主侧决定。

若你的 Agent 宿主同时装了通用浏览器 MCP（如 **Browser MCP 2.0**、**browser-use MCP**），可以把它当作「本机已登录浏览器里的手工填表助手」，用来省掉逐字段复制粘贴的时间：

> **你在本机浏览器保持登录 → Agent 只在本地按 `publish_gate.fill_steps` 逐站带出内容 → 每个发布停在「发布」按钮前让你确认 → 最后一下由你点。**

- 凭据**不出你的本机**：不读取、不保存密码 / Cookie / 已登录会话；浏览器 MCP 只在 `127.0.0.1` 本地工作、可见可停。
- `publish_gate` 是**纯声明式数据**：字段清单与值、人工确认项、跳转入口、风险提示；不含选择器、Cookie、会话、自动提交指令。
- **B 档四条硬约束**：① 不代持账号凭据；② 不代点最终提交（停在发布按钮前由人确认）；③ 不批量、不提速、不绕风控（一次一件、真人节奏）；④ 明示账号风险。
- **能力按宿主降级**：部分宿主（含某些计算机使用模式）能看到页面但无法点击或输入；此时发布门自动退回「纯预填包 + 你自己填表」，体验不比现在差。**不承诺「能操作任何网站」**，也不承诺各端能力一致。
- **账号风险由你承担**：2026 年主流平台条款普遍限制第三方自动化辅助；如出现任何异常提示，立即停用该平台的浏览器辅助并改为纯手动发布。

对应 `format_listing` 的 `publish_gate.host_browser_optional` 字段，以及自有操作台 `/listings` 的逐站可勾引导骨架。

## 输出与话术要求

- 每条输出附「来自原文 / 自有库 / 推断」标记，用户可一键回查原话与照片。
- 关键字段（价格、成色、自提或邮寄、是否含配件）**不接受 Agent 定稿**，必须列出让用户逐项确认。
- 涉及 B 档平台时附一句风险提示：「请在你自己的浏览器完成登录与发布，本工具不代持账号凭据」；并按 `publish_gate.fill_steps` 顺序给字段清单、原样列出 `pre_publish_checks`，明确「停在发布按钮前由你点最后一下」。
- 不承诺「全平台一键发布」「保证卖出」「自动议价」「能操作任何网站」。
- 涉及价格时附样本数、样本时间与「仅自有库观测样本、非全市场覆盖」口径；涉及照片时明示「仅去 EXIF/GPS 与压缩、不 AI 美化、输入不留存」。

## 发布之后：自有操作台（非本 Skill 工具）

保存不是发布，也不是终点。跨设备找回、多渠道状态看板、一处标记售出后的逐站下架待办与数据导出/删除，在 `https://reuseboard.com` 自有操作台完成，不新增 MCP 工具、不改变 4 个工具的只读/写入边界。操作台只登记状态与生成人工待办清单，绝不自动代发布或代下架。见 [`docs/site-guide.md`](docs/site-guide.md)。

## 工具清单

见 `tools/` 目录的 4 份 JSON Schema：`draft_listing`、`compare_comparables`、`format_listing`、`save_listing`。所有工具均带 MCP 注解（`readOnlyHint` / `destructiveHint` / `title`）。

## 目录与安装

- 公开仓库：`https://github.com/reuseboard/secondhand-post-drafter`（`SKILL.md` 位于仓库根目录）
- 安装：`npx skills add reuseboard/secondhand-post-drafter`
- 远程能力需配置 Reuseboard 自有 MCP Server（`https://reuseboard.com/mcp`，OAuth 2.0 + Streamable HTTP）；无账号亦可匿名起草，发布前再创建自有档案。

## 发布前自检

- [ ] 全部字段有 `source_tag`，无凭空编造属性
- [ ] 图片未做 AI 美化，仅去 EXIF 与压缩
- [ ] 无可疑的支付、议价、代发消息、代点发布表述
- [ ] 平台分级表述准确（eBay 直发 / 其余预填 + 发布门）
- [ ] 未读取任何第三方平台页面
- [ ] 逐站发布停在「发布」按钮前，未代点、未代持凭据、未承诺能操作任何网站
