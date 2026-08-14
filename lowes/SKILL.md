---
name: lowes
description: "Use this skill when generating a Lowe's listing for furniture and home-improvement products. Triggers when platform=LOWES is specified in the request."
---

# Lowe's Listing 专属规则

## Context
面向 Lowe's 商品详情页生成清晰、技术准确、便于比较的商品内容。优先表达品类身份、关键规格、结构/材质、功能和适用场景，避免营销化堆词和无来源 claim。

## 规则来源与适用范围
- Lowe's 的商品数据与类目要求可能随供应商模板、taxonomy 和 item setup 流程变化。
- 本 skill 采用保守的生成器长度目标，不将这些内部目标表述为 Lowe's 全类目官方统一硬限制。
- 若宿主运行时、供应商模板或 Lowe's 实时类目规范给出字段、枚举、单位或长度限制，以实时规则为准。

## 字段规则

### Title（产品标题）
- **内部保守上限**：150 字符；实时类目模板更严格时，以更严格值为准。
- 推荐结构：`[Brand] [Core Product Type] [Primary Feature] [Required Size/Finish/Variant]`
- 标题优先回答“是什么 + 最关键差异 + 必要规格”，避免场景、人群、促销词和重复关键词。
- 尺寸、容量、数量、材质、型号等属性必须逐字符来自用户素材，不得推断。
- 单位优先使用用户素材原单位；不得擅自换算后替换原值，除非用户明确要求。

### Bullets（Key Features）
- 默认输出 **5 条**。
- **内部保守上限**：每条 250 字符；实时模板更严格时，以更严格值为准。
- 推荐顺序：
  1. 结构 / 材质 / 核心构造
  2. 尺寸 / 容量 / 空间适配
  3. 核心功能 / 调节 / 收纳
  4. 安装 / 使用 / 维护
  5. 适用空间 / 用户收益
- 每条只突出一个主要决策点，优先技术事实 + 实际用途。
- 若素材缺少承重、认证、电气参数、适配范围等信息，必须省略，不得用常识补齐。

### Description（产品描述）
- **内部保守上限**：2000 字符；实时模板更严格时，以更严格值为准。
- 纯文本，不使用 HTML。
- 以专业、直接的家装/家居语气补充结构、功能、空间适配、安装和维护信息。
- 不得重复堆砌标题或 bullets，不得写价格、折扣、库存、配送承诺或竞品比较。

## Lowe's 专属合规
以下事实只有用户素材明确提供时才可出现：
- 承重、容量、适配尺寸
- 电压、电流、功率、亮度、色温等电气/照明参数
- UL / ETL / CSA / CARB / FCC 等认证或合规声明
- 防火、防水、防潮、防倾倒、儿童安全、宠物安全等安全/性能 claim
- 质保、安装时间、包裹数量

无来源时只能使用不新增事实的定性描述，不得把平台示例或常识写成产品事实。

## Lowe's 专属覆盖
- Lowe's Title 规则覆盖总控 R5 的通用标题结构。
- 总控 R6 在 Lowe's bullets 中以“技术事实/功能 + 使用价值”为主，不强制完整痛点叙事。
- R10 对 Lowe's 使用本 skill 的内部保守长度上限；若运行时提供实时限制，必须以实时限制替换。

## Output Schema
遵守总控 `LOWES schema`。
本平台额外要求：
- `platform` 必须为 `"LOWES"`。
- `bullets` 默认正好 5 条。
- 不输出 `searchTerms`。
- 不输出 `itemHighlights`。
- 不输出 `productOverviewBullets`。
