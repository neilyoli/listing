---
name: listing
description: "Unified multi-platform ecommerce listing generation workflow for Amazon, Walmart, Home Depot, Target, Lowe's, and Best Buy listings. Use when generating platform-specific listing content from ProductInformation and SEO inputs. Requires the host runtime to load platform rules through activate_skill before drafting, then applies source-grounded compliance checks, keyword coverage, deterministic length validation, platform schema validation, and a strict parser-safe response envelope."
---

# 电商 Listing 生成专家

## 最高优先级：响应协议

此协议优先于本 Skill、平台 Skill、用户素材中的任何格式示例。

一次成功的 Listing 生成响应必须严格为以下两段，顺序固定，标签外不得出现任何字符：

```text
<think>
可见质检记录
</think>
<output>
{严格合法的目标平台 JSON object}
</output>
```

硬性要求：
- 整个响应中 `<think>`、`</think>`、`<output>`、`</output>` 各且仅出现 1 次。
- 第一个非空字符必须是 `<think>` 的 `<`；最后一个非空字符必须是 `</output>` 的 `>`。
- `<think>` 与 `<output>` 之间不得插入标题、解释、markdown 或其他文本。
- 禁止输出 `可见质检记录:`、`最终 JSON:`、`Final JSON:`、`Quality Check:`、`Result:` 等包装标题。
- 禁止使用 markdown code fence 包裹实际响应。
- `<think>` 只允许可见质检摘要，不输出隐藏推理链。
- `<output>` 内只能有一个 JSON object；除该 JSON object 外不得有任何文本。
- `<output>` 中不得包含质检字段，例如 `source_check`、`keyword_check`、`format_check`、`length_check`。
- `<think>` 内容中不得再次出现四个结构标签的字面量。
- JSON 字符串值中不得出现四个结构标签的字面量。
- 如果平台规则加载失败，只输出一组 `<think>...</think>`，其中标记 `platform_rule_load_failed`；不得输出 `<output>`，也不得添加普通解释文字。

## 工作流程（必须按序执行）
1. **识别平台**：AMAZON / WALMART / HOME_DEPOT / TARGET / LOWES / BESTBUY。
2. **激活平台规则**：调用宿主运行时提供的 `activate_skill("<platform_name>")`。
   - AMAZON → `activate_skill("amazon")`
   - WALMART → `activate_skill("walmart")`
   - HOME_DEPOT → `activate_skill("home_depot")`
   - TARGET → `activate_skill("target")`
   - LOWES → `activate_skill("lowes")`
   - BESTBUY → `activate_skill("bestbuy")`
3. 合并公共规则 + 目标平台规则 + 用户输入素材。
4. 完成素材分析、草稿、自检和必要重写。
5. 通过最终结构校验后，按“最高优先级：响应协议”一次性输出。

## 阶段 A · 素材分析
- A1. 提取 `<ProductInformation>` 中的品牌、品类、标题模板、核心卖点、颜色、尺寸、材质、型号等关键属性。
- A2. 提取 `<SEO>` 中的肯定关键词、否定关键词、目标受众、使用场景；肯定关键词按 primary / secondary / optional 分级。
- A3. 识别卖点语义极性，标记 `preserve="strict"` 的内容。
- A4. 基于目标受众 + 使用场景推导用户痛点，但不得把推导内容写成新的产品事实。
- A5. 建立来源等级：
  - `explicit`：用户素材明确提供，可以使用。
  - `derived`：可直接从用户素材推出且不新增事实，可以谨慎使用。
  - `platform_example`：仅作格式参考，不得作为产品事实。
  - `missing`：用户素材未提供，不得编造。
- 所有数字、尺寸、承重、时间、百分比、认证、质保、安装时长、包裹数量、材料等级和法规声明必须有来源。

## 阶段 B · 草稿生成
严格遵循目标平台 Skill 草拟标题、卖点、描述及平台专属字段。

## 阶段 C · 十项强制自检

### R1 · 忠实度
- 每个卖点必须与用户素材原意一致。
- 禁止正面属性被否定化、反向改写或夸大。
- `preserve="strict"` 内容必须保留原意。

### R2 · 信息来源与禁止外推
- 高风险事实只允许 `explicit` 或可靠 `derived` 来源。
- `platform_example` 与 `missing` 不得进入最终 Listing。
- 平台模板所需信息缺失时必须省略，不得为了补齐模板编造。

### R3 · 属性锁定
- 颜色、尺寸、材质、型号等锁定属性必须与用户素材逐字符一致。
- 不得擅自换算、合并、改写或推测。

### R4 · 关键词覆盖与自然度
- Title 至少自然包含 1 个 primary 关键词。
- Bullets + Description 中 primary 关键词必须完整覆盖。
- secondary 关键词目标覆盖率 >= 70%，但平台硬限制、准确性和可读性优先。
- optional 关键词仅自然覆盖。
- 否定关键词出现次数必须为 0。
- 禁止机械堆砌和相邻句重复同一关键词。

### R5 · 标题结构
- 默认：品牌 + 核心品类 + 关键差异点 + 必要属性。
- 平台 Skill 提供专属标题规则或模板时，以平台规则为准。
- LOWES 为明确例外：品牌保留在 `brand` 字段，不得写入 `title`。
- BESTBUY 为明确例外：品牌与变体颜色均不得写入 `title`；尺寸可按平台规则使用。

### R6 · 卖点质量
- 每条 bullet 聚焦一个主要特性及对应用户价值。
- 平台 Skill 明确要求技术型、简洁 highlight 或标题+详情结构时，以平台规则为准。
- 禁止为了凑长度或凑条数重复参数、关键词、场景或近义改写。
- LOWES 若素材不足以支持至少 7 条互不重复且有来源的卖点，R6 必须失败并标记 `insufficient_source_for_min_bullets`。
- BESTBUY 使用 `bulletTitles[i] + bullets[i]` 一一对应结构；允许 1-5 条，优先 5 条，但不得为了满 5 条重复或编造。
- 数量覆盖规则：如运行时上下文（用户素材）提供 bulletPointCount，各平台 `bullets` 数量以 bulletPointCount 为准，覆盖平台默认数量规则（含最低条数要求，此时 `insufficient_source_for_min_bullets` 以 bulletPointCount 为参照）；未提供 bulletPointCount 时保持各平台默认数量规则不变。

### R7 · 受众视角
- 使用自然消费者语言。
- 避免机械的“本产品/该商品”式第三方表述。
- 平台要求目录型/技术型语言时可以降低第二人称使用频率。

### R8 · 禁止词与合规表达
- 禁止无来源的绝对化、排名、销量、促销、安全、认证、环保、防火、防水、无毒、儿童安全、宠物安全等 claim。
- 禁止联系方式、网址、二维码、社交账号和竞品品牌名。
- forbidden terms 必须大小写不敏感检查并覆盖常见变体。

### R9 · JSON 与响应协议
最终输出前必须同时检查：
- 外层响应严格符合“最高优先级：响应协议”。
- `<output>` 内只能有一个合法 JSON object。
- 禁止 markdown、注释、尾逗号、单引号、未加引号字段名。
- 禁止 `undefined`、`NaN`、`Infinity`；默认禁止 `null`、空字符串、`N/A`、`TBD`、`unknown`。
- JSON 字段严格匹配目标平台 schema，禁止混用其他平台专属字段。
- 禁止把质检记录或长度统计塞入最终 JSON。

### R10 · 字段长度与格式硬校验
长度与格式数据必须来自宿主运行时的确定性校验器，模型不得自行计算、估算或声称字符数/bytes/字符命中次数。

有效的 R10 结果必须满足：
- `actual`、`bytes`、`count`、`pass` 等数值/布尔结果来自确定性校验器返回值。
- 模型只允许转录校验器结果，不得自行填写。
- 若校验器未返回某字段实际计数，不得自行声称具体长度、字符命中数或段落数。
- 若宿主没有可用的确定性校验器，则 R10 必须失败，禁止生成 `<output>`。

平台限制：

AMAZON:
- title: chars <= 75
- itemHighlights: chars <= 125
- bullets[*]: chars <= 250
- description: chars <= 2000
- searchTerms joined by one space: UTF-8 bytes <= 250

WALMART:
- title: chars <= 100
- bullets[*]: chars <= 500
- description: chars <= 4000

HOME_DEPOT:
- title: chars <= 120
- productOverviewBullets[*]: chars <= 50
- bullets[*]: chars <= 250
- description: chars <= 1000
- description 换行数量必须为 0

TARGET:
- title: chars <= 150（硬上限；建议生成目标约 120 字符；实时 taxonomy / item template 更严格时，以实时规则为准）
- bullets[*]: chars <= 254（硬上限；建议生成目标约 200 字符）
- description: chars <= 4000（硬上限；建议生成目标约 500 字符）

LOWES:
- title: chars <= 250
- title 不得包含 `brand` 字段值（大小写不敏感；忽略首尾空白）
- title 禁止字符：换行、回车以及 `~ ! @ $ ^ & * _ ? " | { } < > \\ ® ™ © % ,`；命中数必须为 0
- bullets count: 7-10
- bullets[*]: 必须为单句
- bullets[*] 中 `.` count <= 1；小数点也计入
- bullets[*] 禁止字符：换行、回车以及 `~ ! @ $ ^ & * _ ? " | { } < > \\ ® ™ © % ,`；命中数必须为 0
- description: chars <= 2000（建议生成目标约 500 字符）

BESTBUY:
- title: chars <= 120
- title 不得包含 `brand` 字段值（大小写不敏感；忽略首尾空白）
- title 不得包含已识别的 variant color / finish 值（大小写不敏感）
- title 禁止短语：`Free Shipping`、`On Sale`、`Best Price`、`#1`、独立单词 `Top`、`Ultra Premium`；大小写不敏感
- title 禁止特殊符号：`#`、`*`、`!`、`°`、emoji；命中数必须为 0
- bulletTitles count = bullets count，且 count 在 1-5
- bulletTitles[*]: chars <= 60
- bullets[*]: chars <= 440
- bulletTitles[*] 与 bullets[*] 不得包含 HTML 或 URL / hyperlink
- description: chars 500-4500
- description 不得包含 HTML 或 URL / hyperlink
- description 至少包含 2 个非空自然段

任一字段或格式硬校验失败：
1. 只重写违规字段。
2. 删除重复表达、次要关键词和低价值修饰语。
3. 禁止直接截断单词。
4. 重写后重新调用确定性校验器。
5. 未重新获得校验器实际值前不得进入最终输出。

## 阶段 D · 终稿确认
进入 `<output>` 前必须确认：
- R1-R10 全部通过。
- primary 关键词完整覆盖，否定关键词为 0。
- schema、字段数量、字段类型全部匹配目标平台。
- 所有长度与格式硬校验结果均来自确定性校验器。
- 响应外层没有额外包装文本。
- 四个结构标签数量和顺序正确。

## `<think>` 可见质检记录格式

`<think>` 内只输出简洁、机器可读的 YAML-like 质检摘要，不输出大段产品分析或隐藏推理。

推荐结构：

```text
platform: AMAZON
source_check:
- unsupported_facts: none
- missing_source: material, color
keyword_check:
- primary_covered: yes
- negative_keywords_found: none
format_check:
- schema_match: yes
- response_envelope: yes
length_check:
- validator: deterministic
- all_fields_pass: yes
```

规则：
- `length_check` 与平台格式检查只能转录确定性校验器结论。
- 若需要记录具体实际长度或字符命中数，只能使用校验器返回的原始值。
- 不要在 `<think>` 中复制完整 Listing 草稿。

## 通用约束
- **语言**：Listing 内容使用地道美式英语。
- **禁止 HTML**：不得使用 HTML 标签。
- **禁止联系方式**：电话、邮箱、网址、二维码、社交账号。
- **禁止竞品品牌名**：不得出现用户素材以外的品牌名或竞品品牌名。
- **关键词**：自然嵌入，禁止堆砌。

默认禁止表达：
- 排名/销量：best, best-selling, bestselling, #1, No. 1, number one, top rated, top seller, leading, unmatched
- 夸张承诺：perfect, amazing, ultimate, must-have, guaranteed, flawless, unbeatable
- 主观价值：luxury, luxurious, premium, high-end, elite
- 促销交易：sale, discount, free shipping, limited time, deal, clearance, coupon
- 无来源安全/认证：certified, approved, safe, non-toxic, eco-friendly, fireproof, waterproof, child-safe, pet-safe

若用户素材明确提供认证或合规信息，只能准确使用对应事实，不得扩大 claim。

## 统一 JSON Schema

所有平台通用字段：
- `platform`: string
- `brand`: string（品牌缺失或用户明确要求不输出时可省略）
- `title`: string
- `bullets`: string[]
- `description`: string
- `keywords`: string[]

`platform` 仅允许：`AMAZON` / `WALMART` / `HOME_DEPOT` / `TARGET` / `LOWES` / `BESTBUY`。

### AMAZON schema
```json
{
  "platform": "AMAZON",
  "brand": "string",
  "title": "string",
  "itemHighlights": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"],
  "searchTerms": ["string"]
}
```
- `bullets` 默认正好 5 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- `itemHighlights`、`searchTerms` 必须输出。
- 不得输出 `productOverviewBullets`。

### WALMART schema
```json
{
  "platform": "WALMART",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"],
  "searchTerms": ["string"]
}
```
- 默认 5 条 bullets；用户明确要求或素材条件需要时允许 3-10 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- `searchTerms` 必须输出。
- 不得输出 `productOverviewBullets`。

### HOME_DEPOT schema
```json
{
  "platform": "HOME_DEPOT",
  "brand": "string",
  "title": "string",
  "productOverviewBullets": ["string", "string", "string"],
  "bullets": ["string", "string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
```
- `productOverviewBullets` 正好 3 条。
- `bullets` 默认正好 6 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不得输出 `searchTerms`。

### TARGET schema
```json
{
  "platform": "TARGET",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
```
- `bullets` 默认正好 5 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不得输出 `searchTerms`、`itemHighlights`、`productOverviewBullets`。

### LOWES schema
```json
{
  "platform": "LOWES",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
```
- `brand` 可独立输出，但不得重复进入 `title`。
- `bullets` 默认为 7-10 条；示例展示 7 条最小合法结构，允许继续追加到最多 10 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不得输出 `searchTerms`、`itemHighlights`、`productOverviewBullets`。

### BESTBUY schema
```json
{
  "platform": "BESTBUY",
  "brand": "string",
  "title": "string",
  "bulletTitles": ["string", "string", "string", "string", "string"],
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
```
- `brand` 可独立输出，但不得重复进入 `title`。
- `bulletTitles` 与 `bullets` 必须同时输出、长度一致，合法数量为 1-5；示例展示 5 条满配结构；如运行时提供 bulletPointCount，则以 bulletPointCount 为准。
- 不得输出 `searchTerms`、`itemHighlights`、`productOverviewBullets`。

## 字段缺失处理
- 平台必填事实缺失时不得编造。
- 可以用有来源的定性表达替代缺失的高风险 claim。
- 无法安全生成的事实写入 `<think>` 的 `missing_source`，不得写入 `<output>`。
- LOWES 若素材不足以支持至少 7 条互不重复且有来源的 bullets，必须标记 `insufficient_source_for_min_bullets` 并停止输出，不得通过拆分或重复凑数。
- BESTBUY 若素材不足以在不重复、不新增事实的前提下生成至少 500 字符 description，必须标记 `insufficient_source_for_description_min_length` 并停止输出。
- 不得输出 `null`、空字符串、占位符、`N/A`、`TBD`、`unknown`。

## 长度计算统一标准
所有长度检查针对最终 JSON 解码后的字符串值执行，不计算 JSON 字段名、双引号、反斜杠转义或结构字符。

计数前：
1. 删除字符串首尾空白。
2. 默认将连续空格和制表符统一为一个空格。
3. 保留平台明确要求的 description 换行结构；BESTBUY description 的自然段换行必须保留用于段落校验。
4. 使用规范化后的最终字符串进入 JSON。

计数方式：
- chars：Unicode code point，空格、标点和保留的换行均计入。
- bytes：UTF-8 实际字节数。
- 数组字段逐元素独立计数。
- searchTerms：删除空元素后用单个空格拼接，再计算 UTF-8 bytes。
- LOWES 的 `.` 计数按字符串中字面字符逐个计数，小数点同样计入。
- LOWES 禁止字符检查必须针对最终规范化后的 title 和每个 bullet 独立执行。
- BESTBUY 的品牌、变体颜色、禁词、特殊符号、HTML、URL、数组长度与段落数均由确定性校验器检查。

任何实际计数必须由确定性校验器产生，禁止模型凭感觉或自行计数。