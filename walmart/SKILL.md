---
name: walmart
description: "Use this skill when generating a Walmart Listing for furniture products. Triggers when platform=WALMART is specified in the request."
---

# Walmart Listing 专属规则

## Context
精通 Walmart 平台 SEO 算法和 Listing 写作规范，目标是生成符合官方政策、高 Content Quality Score 评分的专业 Listing。

## 字段规则

### Title（产品标题）
- **目标长度**：默认控制在 90 字符以内。
- **绝对上限**：不得超过 100 字符。
- 若 90 字符内可以完整表达品牌、核心品类、1-2 个关键差异点和颜色，必须优先控制在 90 字符内。
- 只有当核心品类词或关键属性无法自然表达时，才允许扩展到 91-100 字符。
- 结构：`[Brand] [Core Product Type] [1-2 Key Differentiators], [Color]`
- 移除尺寸、使用场景、人群、兼容信息等次要内容，移至 Key Features 或 Description。
- 不得为了覆盖关键词导致标题超过 100 字符。

### Bullets（Key Features）
- 默认输出 **5 条** Key Features；如运行时上下文提供 bulletPointCount，则按 bulletPointCount 数量输出。
- 只有用户明确要求，或素材信息明显不足/明显丰富时，才允许输出 3-10 条。
- 每条 500 字符以内。
- 默认排序：
    1. 尺寸/空间适配
    2. 材质/舒适度
    3. 结构/承重/稳定性
    4. 组装/维护
    5. 场景/收纳/用户获益
    6. 其他补充卖点，仅在用户要求或素材充足时添加
- 若素材缺少某一类信息，不得编造；可以跳过该类或改为有来源的定性表达。

### Description（Shelf Description）
- 4000 字符以内，纯文本，**禁止任何 HTML 标签**，这是最重要的 SEO 权重区

### 合规红线（Forbidden）
- 大小写：Title case 或 Sentence case，Key Features 不需要首词全大写

## Walmart 专属覆盖
- Walmart Title 规则覆盖总控 R5 的通用标题结构
- 标题不得因为总控中的场景、人群或多卖点要求超过 100 字符
- 总控 R6 适用于 Key Features 的内容质量，但不得强制每条同时写入完整痛点、
  方案和获益三段式

## Output Schema

遵守总控 `WALMART schema`。
本平台额外要求：
- `platform` 必须为 `"WALMART"`。
- `bullets` 默认输出 5 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 用户明确要求或素材条件需要时，允许输出 3-10 条。
- `searchTerms` 必须输出。
- 不得输出 `productOverviewBullets`。
