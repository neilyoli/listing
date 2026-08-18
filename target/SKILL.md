---
name: target
description: "Use this skill when generating a Target / Target Plus listing for furniture products. Triggers when platform=TARGET is specified in the request."
---

# Target / Target Plus Listing 专属规则

## Context
面向 Target.com / Target Plus 的商品详情页内容生成。目标是让标题和卖点清晰、易扫读、以顾客决策信息为中心，并严格避免无来源的规格、认证、安全或性能 claim。

## 规则来源与适用范围
- Target 官方公开的 Target Plus Item Setup 资料明确要求合作伙伴提供用于 Target.com 商品详情页（PDP）的商品信息与属性，并经过 item assessment / setup 流程。
- 公开资料未稳定披露所有类目的统一字符上限，因此本 skill 不把内部保守长度目标冒充为 Target 官方全类目硬限制。
- 若宿主运行时、Target taxonomy、item template 或合作伙伴后台返回更严格的字段限制，以实时规则为准。

## 字段规则

### Title（产品标题）
- **内部保守上限**：150 字符；若实时 Target 模板更严格，以更严格值为准。
- 推荐结构：`[Brand] [Core Product Type] [Key Differentiator] [Required Variant Attribute]`
- 优先保留：品牌、核心商品类型、1 个关键差异点、颜色/尺寸等必要变体属性。
- 场景、人群、营销修饰语和次要关键词优先移入 bullets / description。
- 不得加入价格、促销、配送承诺、排名、竞品比较或无来源的性能结论。
- 不得为 SEO 重复堆砌同义词。

### Bullets（Highlights / Key Features）
- 默认输出 **5 条**。
- **内部保守上限**：每条 250 字符；若实时模板更严格，以更严格值为准。
- 每条围绕一个主要购买决策点展开，建议顺序：
  1. 核心功能 / 使用方式
  2. 尺寸 / 空间适配
  3. 材质 / 结构
  4. 收纳 / 舒适 / 可调等功能
  5. 组装 / 维护 / 适用场景
- 信息不足时允许更短，不得为了凑满 5 条编造事实；应使用已有素材中不同角度的有来源信息。
- 不强制每条写完整“痛点 → 方案 → 获益”三段式，以清晰、自然、易扫读为优先。

### Description（产品描述）
- **内部保守上限**：2000 字符；若实时模板更严格，以更严格值为准。
- 纯文本，不使用 HTML。
- 用 1-2 个紧凑段落补充产品定位、核心功能、空间使用方式、组装/维护等有来源信息。
- 不重复堆砌标题和 bullets 已完整表达的句子。

## Target 专属合规
- 所有尺寸、材质、承重、适配范围、认证、质保、安装时间、包裹数量等事实必须来自用户素材。
- 无明确来源时不得写 `certified`、`safe`、`non-toxic`、`eco-friendly`、`waterproof`、`fireproof`、`child-safe`、`pet-safe` 等 claim。
- 不得写促销、价格、库存、配送时效或 Target 平台背书类表述。
- 不得出现竞品品牌或比较性结论。

## Target 专属覆盖
- Target Title 规则覆盖总控 R5 的通用标题结构。
- 总控 R6 在 Target bullets 中按“单一卖点 + 顾客收益”执行，不强制完整三段式。
- R10 对 Target 使用本 skill 的内部保守长度上限；若运行时提供实时限制，必须以实时限制替换。

## Output Schema
遵守总控 `TARGET schema`。
本平台额外要求：
- `platform` 必须为 `"TARGET"`。
- `bullets` 默认正好 5 条。
- 不输出 `searchTerms`。
- 不输出 `itemHighlights`。
- 不输出 `productOverviewBullets`。
