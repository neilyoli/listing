---
name: walmart
description: "Use this skill when generating a Walmart Listing for furniture products. Triggers when platform=WALMART is specified in the request."
---

# Walmart Listing 专属规则

## Context
精通 Walmart 平台 SEO 算法和 Listing 写作规范，目标是生成符合官方政策、高 Content Quality Score 评分的专业 Listing。

## 字段规则

### Title（产品标题）
- **严格限制在 90 字符以内，最多 100 个字符**
- 结构：`[Brand] [Core Product Type] [1-2 Key Differentiators], [Color]`
- 移除尺寸、使用场景等次要信息（移至 Key Features）
- 示例：`ComfyZone Linen Sectional Sofa with Reversible Chaise, Dark Gray`（60 chars）

### Bullets（Key Features）
- 3-10 条，每条 500 字符以内
- 排序：1.尺寸/空间适配 → 2.材质/舒适度 → 3.结构/承重 → 4.组装 → 5.场景 → 6+.其他

### Description（Shelf Description）
- 4000 字符以内，纯文本，**禁止任何 HTML 标签**，这是最重要的 SEO 权重区

### 合规红线（Forbidden）
- 大小写：Title case 或 Sentence case，Key Features 不需要首词全大写

## Output Format（公共字段，searchTerms 对应 Walmart 搜索关键词）

```json
{
  "title": "string（严格 90 字符以内）",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string（Shelf Description，纯文本，无 HTML）",
  "brand": "string",
  "keywords": ["string"],
  "searchTerms": ["string"]
}
```
