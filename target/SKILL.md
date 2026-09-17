---
name: target
description: "Use this skill when generating a Target / Target Plus listing for furniture products. Triggers when platform=TARGET is specified in the request."
---

# Target / Target Plus Listing 专属规则

## Context
面向 Target.com / Target Plus 的商品详情页内容生成。目标是让标题、五点和描述清晰、易扫读、以顾客决策信息为中心，并严格避免无来源的规格、认证、安全或性能 claim。

## 规则来源与适用范围
- 本 skill 按当前业务规则约束 Target Listing 的生成长度与内容边界。
- Target taxonomy、item template 或合作伙伴后台若返回更严格的字段限制，始终以实时规则为准。
- “建议长度”属于生成质量目标，不是最低长度；素材不足时允许更短，禁止为了凑字符重复信息或编造事实。

## 字段规则

### Title（Item Name / 产品标题）
- **硬上限**：150 字符；实时 Target 模板更严格时，以更严格值为准。
- **建议目标**：约 120 字符；优先保证信息完整、自然可读，不为凑长度添加低价值修饰语。
- 推荐结构：`[Brand] + [Product Title]`，其中 Product Title 优先包含核心商品类型、关键差异点和必要变体属性。
- 优先保留：品牌、核心商品类型、1 个关键差异点、颜色/尺寸等必要变体属性。
- 场景、人群、营销修饰语和次要关键词优先移入 bullets / description。
- 不得加入价格、促销、配送承诺、排名、竞品比较或无来源的性能结论。
- 不得为 SEO 重复堆砌同义词。

### Bullets（Highlights / Key Features）
- 默认输出 **正好 5 条**；如运行时上下文提供 bulletPointCount，则按 bulletPointCount 数量输出。
- **硬上限**：每条 254 字符；实时模板更严格时，以更严格值为准。
- **建议目标**：每条约 200 字符；素材信息不足时允许更短，不得为了接近目标长度重复、扩写或编造。
- 每条只聚焦一个主要购买决策点，内容仅使用有来源的以下信息：
  - 产品功能 / 使用方式
  - 材质 / 结构
  - 尺寸、容量、数量、适配范围等产品参数
  - 对应的实际使用收益
- 允许在每条开头使用简短小标题，例如 `【Feature】: ...`；不强制使用。若使用，小标题必须准确概括该条内容，不得写营销口号。
- 推荐顺序：核心功能 → 关键参数 / 空间适配 → 材质 / 结构 → 其他功能或使用收益 → 补充使用信息。
- 不强制完整“痛点 → 方案 → 获益”三段式，以准确、清晰、自然、易扫读为优先。
- **Bullets 禁止内容**：
  - 物流、配送时效、库存或到货承诺
  - 价格、折扣、优惠券、活动、促销或交易信息
  - 售后处理、客服承诺、退换货、退款、索赔或质保处理流程
  - 平台背书、排名、销量、竞品比较
- 即使用户素材包含上述禁止内容，也不得写入 Target bullets；如其他字段允许使用，仍必须遵守对应字段规则和来源约束。

### Description（产品描述）
- 输出 **1 个简洁段落**，纯文本，不使用 HTML。
- **硬上限**：4000 字符；实时 Target 模板更严格时，以更严格值为准。
- **建议目标**：约 500 字符；信息不足时允许更短，不得为了凑长度重复标题或 bullets。
- 用自然连贯的方式概述产品定位、核心功能、主要材质 / 参数和实际使用收益。
- 只使用用户素材中明确提供或可可靠直接推导的信息，不补写无来源的规格、认证、性能或售后承诺。
- 不重复堆砌标题和 bullets 已完整表达的句子或关键词。

## Target 专属合规
- 所有尺寸、材质、承重、适配范围、认证、质保、安装时间、包裹数量等事实必须来自用户素材。
- 无明确来源时不得写 `certified`、`safe`、`non-toxic`、`eco-friendly`、`waterproof`、`fireproof`、`child-safe`、`pet-safe` 等 claim。
- 不得写促销、价格、库存、配送时效或 Target 平台背书类表述。
- 不得出现竞品品牌或比较性结论。

## Target 专属覆盖
- Target Title 规则覆盖总控 R5 的通用标题结构。
- 总控 R6 在 Target bullets 中按“单一卖点 + 实际使用收益”执行，不强制完整三段式。
- 建议长度只作为生成优化目标；不得因未接近建议长度而编造、重复或降低可读性。
- R10 只执行硬上限校验：Title <= 150、Bullets[*] <= 254、Description <= 4000；实时限制更严格时使用实时限制替换。

## Output Schema
遵守总控 `TARGET schema`。
本平台额外要求：
- `platform` 必须为 `"TARGET"`。
- `bullets` 默认正好 5 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不输出 `searchTerms`。
- 不输出 `itemHighlights`。
- 不输出 `productOverviewBullets`。
