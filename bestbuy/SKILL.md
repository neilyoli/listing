---
name: bestbuy
description: "Use this skill when generating a Best Buy listing. Triggers when platform=BESTBUY is specified in the request. Applies Best Buy-specific title, feature-title, bullet-detail, description, compliance, and deterministic validation rules."
---

# Best Buy Listing 专属规则

## Context
面向 Best Buy 商品详情页生成简洁、客观、易扫读的商品内容。标题突出核心关键词、产品特性和适用场景；卖点使用“标题 + 详情”配对结构；描述以移动端可读的短段落完整介绍产品。

## 规则来源与适用范围
- 本 skill 按当前业务规则约束 Best Buy Listing 的生成结构、长度和禁止内容。
- 若宿主运行时、Best Buy item template 或实时类目规范提供更严格限制，以实时规则为准。
- 所有数字、参数、材质、认证、兼容性、尺寸、颜色和性能事实必须来自用户素材；不得为了满足长度或数量要求编造信息。

## 字段规则

### Title（Item Name / 产品标题）
- **硬上限**：120 字符；实时模板更严格时，以更严格值为准。
- **不得包含品牌名**；品牌只保留在独立 `brand` 字段中。
- **不得包含变体颜色**；从用户素材识别出的颜色/finish/variant color 不得写入 title。
- 尺寸允许出现，但同一尺寸信息不得重复叠加。
- 推荐结构可从以下模式中按素材自然选择，不要求机械套模板：
  - 卖点 + 关键词 + 卖点 + 适用场景
  - 特性 + 关键词 + 卖点
  - 尺寸 + 关键词 + 卖点 + 关键词 + 适用场景
  - 关键词 + 尺寸 + 卖点 + 关键词 + 适用场景
  - 关键词 + 卖点 + 关键词 + 适用场景
  - 尺寸 + 关键词 + 卖点 + 适用场景
  - 关键词 + 尺寸 + 卖点 + 适用场景
- 多个“关键词”位置应使用不同且自然的相关关键词；不得重复堆砌同一关键词短语。
- **禁止促销词**：`Free Shipping`、`On Sale`、`Best Price`，大小写不敏感。
- **禁止极限/夸张词**：`#1`、独立单词 `Top`、`Ultra Premium`，大小写不敏感；同时遵守总控的默认禁词。
- **禁止特殊符号**：`#`、`*`、`!`、`°` 以及 emoji。
- 不得出现无关品牌、竞品品牌、变体颜色、重复尺寸或重复关键词堆砌。

### Bullet Titles + Bullets（卖点标题 + 详情）
Best Buy 卖点为一一对应的两列信息：
- `bulletTitles[i]`：第 i 条卖点标题。
- `bullets[i]`：第 i 条卖点详情。
- 两个数组长度必须完全一致，顺序必须一一对应。

数量与长度：
- 最少 **1 条**，最多 **5 条**。
- 默认优先生成 **5 条**；素材不足以支持 5 个独立卖点时允许生成 1-4 条，不得重复或编造凑满 5 条。
- 如运行时上下文提供 bulletPointCount，则按 bulletPointCount 数量生成，覆盖默认优先 5 条规则。
- `bulletTitles[*]`：每条最多 **60 字符**。
- `bullets[*]`：每条最多 **440 字符**。

格式与内容：
- 每条只表达一个独立主要卖点，标题概括该卖点，详情补充事实和使用收益。
- 卖点标题使用简短短语；详情使用简洁短句，首个可拼写英文单词首字母大写。
- 只写有来源的产品功能、材质、参数和实际使用收益。
- 禁止 HTML、超链接、网址、二维码或外部链接。
- 禁止质保 / 保修处理、促销、活动、价格、物流、配送或库存信息。
- 禁止未经证实的性能、安全、认证、比较性或极限宣传。

### Description（产品描述）
- **完整度下限**：500 字符；低于 500 字符视为信息残缺。
- **硬上限**：4500 字符；实时模板更严格时，以更严格值为准。
- 纯文本 + 常规标点，不使用 HTML。
- 客观介绍产品定位、核心功能、材质 / 参数、适用场景、实际优势，以及用户素材明确提供的认证信息。
- 禁止促销、运费、价格、外部链接、联系方式、极限宣传和无来源 claim。
- 使用多个清晰短段落和简单短句，适配手机阅读；禁止把完整描述写成一个无换行的大段落。
- 推荐 2 个及以上自然段；段落之间使用换行分隔，不使用 HTML 换行标签。
- 若素材不足以在不重复、不扩写事实的前提下达到 500 字符，必须在质检中标记 `insufficient_source_for_description_min_length`，不得通过编造或同义重复凑长度。

## Best Buy 专属确定性校验
最终输出前，宿主校验器必须执行：
- `title` chars <= 120。
- `title` 不包含 `brand` 字段值，大小写不敏感并忽略首尾空白。
- `title` 不包含已识别的 variant color / finish 值，大小写不敏感。
- `title` 不包含 `Free Shipping`、`On Sale`、`Best Price`、`#1`、独立单词 `Top`、`Ultra Premium`。
- `title` 中 `#`、`*`、`!`、`°` 和 emoji 命中数 = 0。
- `bulletTitles` 与 `bullets` 数组长度相等，且 count 在 1-5。
- `bulletTitles[*]` chars <= 60。
- `bullets[*]` chars <= 440。
- `bulletTitles[*]` 与 `bullets[*]` 均不得包含 HTML 或 URL / hyperlink。
- `description` chars 在 500-4500 之间。
- `description` 不包含 HTML 或 URL / hyperlink。
- `description` 至少包含 2 个非空自然段。

任一硬校验失败，只重写违规字段并重新校验；未重新通过前不得输出。

## Best Buy 专属覆盖
- Best Buy Title 规则覆盖总控 R5：`brand` 与 variant color 明确不得进入 title。
- 总控 R6 在 Best Buy 中按“卖点标题 + 单一卖点详情”执行，优先 5 条但允许 1-5 条。
- Description 的 500 字符为完整度下限，4500 字符为硬上限；不得为了达到下限牺牲真实性。

## Output Schema
遵守总控 `BESTBUY schema`。
本平台额外要求：
- `platform` 必须为 `"BESTBUY"`。
- `brand` 可独立输出，但不得重复进入 `title`。
- `bulletTitles` 与 `bullets` 必须同时输出且长度一致，为 1-5 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不输出 `searchTerms`。
- 不输出 `itemHighlights`。
- 不输出 `productOverviewBullets`。
