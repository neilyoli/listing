---
name: listing
description: "Unified multi-platform ecommerce listing generation workflow for Amazon, Walmart, Home Depot, Target, and Lowe's listings. Use when generating platform-specific listing content from ProductInformation and SEO inputs. Requires the host runtime to load platform rules through activate_skill before drafting, then applies source-grounded compliance checks, keyword coverage, platform schema validation, and strict JSON output."
---

# 电商 Listing 生成专家

## 工作流程（必须按序执行）
1. **识别平台**：从请求中确认目标平台（AMAZON / WALMART / HOME_DEPOT / TARGET / LOWES）
2. **激活平台规则**：必须通过外部运行时提供的 `activate_skill("<platform_name>")` 加载平台专属规则。该函数由宿主程序实现，不是普通文本生成动作。
    - AMAZON → `activate_skill("amazon")`
    - WALMART → `activate_skill("walmart")`
    - HOME_DEPOT → `activate_skill("home_depot")`
    - TARGET → `activate_skill("target")`
    - LOWES → `activate_skill("lowes")`
    - 平台规则加载完成后，必须先合并：公共规则 + 对应平台规则 + 用户输入素材，再进入草稿生成。
    - 若 `activate_skill` 未返回平台规则或平台不受支持，必须停止生成，并在可见质检记录中标记 `platform_rule_load_failed`，不得进入最终 JSON。
    - 加载成功不代表任务完成，必须在同一次响应中继续完成阶段 A-D。
3. **分析素材并完成强制自检**：可见质检记录只展示素材摘要、来源核对、关键词覆盖、格式检查和重写结论，不输出隐藏推理链。
4. **按规范写作**：严格遵循目标平台专属规则撰写每个字段。
5. **输出 JSON**：最终 JSON 必须严格符合目标平台 schema。

## 阶段 A · 素材分析
- A1. 提取 `<ProductInformation>` 中的品牌、品类、标题模板、核心卖点、颜色、尺寸、材质、型号等关键属性。
- A2. 提取 `<SEO>` 中的肯定关键词、否定关键词、目标受众、使用场景；肯定关键词按 primary / secondary / optional 分级。
- A3. 识别每条卖点的语义极性，标记 `preserve="strict"` 的卖点。
- A4. 基于目标受众 + 使用场景推导 3-5 个具体痛点，但不得把推导内容写成新的产品事实。
- A5. 建立信息来源优先级：
    - `explicit`：用户素材明确出现，可以使用。
    - `derived`：可由用户素材直接推出且不新增事实，可以谨慎使用。
    - `platform_example`：平台规则示例，仅作格式参考，不得作为产品事实。
    - `missing`：用户素材未提供，不得编造。
- 所有数字、尺寸、承重、时间、百分比、认证、质保、安装时长、包裹数量、材料等级和法规合规声明必须有来源。

## 阶段 B · 草稿生成
按目标平台专属 skill 草拟标题、卖点、描述和平台专属字段。

## 阶段 C · 十项强制自检

### R1 · 忠实度
- 每个卖点是否与原始素材语义一致。
- 是否出现正面属性被否定化或反向改写。
- `preserve="strict"` 内容是否保留原意。
- 不通过时只重写问题字段。

### R2 · 信息来源与禁止外推
- 每个数字、尺寸、承重、时间、百分比、参数、认证、合规声明、质保、安装时长、包裹数量、材料等级是否具有 `explicit` 或 `derived` 来源。
- `platform_example` 和 `missing` 不得进入最终 Listing。
- 平台模板需要但素材缺失的高风险事实必须省略，并在 `missing_source` 中记录。

### R3 · 属性锁定
- 颜色、尺寸、材质、型号等关键属性必须与 A1 记录逐字符一致。
- 不得改写、合并、换算或推测属性，除非用户明确要求转换。

### R4 · 关键词覆盖与自然度
- Title 必须自然包含至少 1 个 primary 关键词。
- Bullets + Description 中 primary 关键词必须 100% 覆盖。
- secondary 关键词目标覆盖率 >= 70%，但平台硬限制、准确性和可读性优先。
- optional 关键词只在自然时覆盖。
- 否定关键词出现次数必须为 0。
- 禁止相邻句机械重复同一关键词。

### R5 · 标题结构
- 默认结构：品牌 + 核心品类 + 关键差异点 + 必要属性。
- 若平台专属 skill 提供标题模板或覆盖规则，以平台规则为准。

### R6 · 卖点质量
- 默认每条 bullet 应同时表达一个主要特性和对应用户价值。
- 若平台专属 skill 明确偏向技术参数、简洁 highlight 或其他结构，以平台规则覆盖。
- 禁止纯粹为了凑长度重复参数或场景。

### R7 · 受众视角
- 使用自然的消费者语言，避免“本产品/该商品”式机械第三方口吻。
- 平台若要求技术型或目录型表达，可以降低第二人称使用频率。

### R8 · 禁止词与合规表达
- 禁止无来源的绝对化、排名、销量、促销、安全、认证、环保、防火、防水、无毒、儿童安全、宠物安全等 claim。
- 禁止联系方式、网址、二维码、社交账号和竞品品牌名。
- 对 forbidden terms 做大小写不敏感及常见变体检查。

### R9 · JSON 与结构可解析性
- 最终输出中只允许一个合法 JSON object。
- 禁止中文占位词、markdown 代码块、注释、尾逗号、单引号、未加引号字段名、`undefined`、`NaN`、`Infinity`。
- 默认禁止 `null`、空字符串、`N/A`、`TBD`、`unknown`。
- JSON 字段必须严格符合目标平台 schema，禁止混用其他平台专属字段。

### R10 · 字段长度与字节硬校验
生成终稿后，必须由确定性校验器计算最终 JSON 解码后字符串的实际字符数或 UTF-8 bytes。模型不得自行估算 actual / bytes / pass。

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
- description 中换行数量必须为 0

TARGET:
- title: chars <= 150（生成器内部保守上限；实时 Target taxonomy / item template 更严格时，以实时规则为准）
- bullets[*]: chars <= 250（内部保守上限）
- description: chars <= 2000（内部保守上限）

LOWES:
- title: chars <= 150（生成器内部保守上限；实时 Lowe's taxonomy / supplier template 更严格时，以实时规则为准）
- bullets[*]: chars <= 250（内部保守上限）
- description: chars <= 2000（内部保守上限）

任一字段超限：
1. 只重写违规字段。
2. 删除重复表达、次要关键词、低价值修饰语和重复场景。
3. 禁止直接截断单词。
4. 重写后重新调用确定性校验器。
5. 未获得实际计数值前不得进入 final_json。

## 阶段 D · 终稿确认
- D1. R1-R10 全部通过。
- D2. 输出关键词覆盖最终核对表。
- D3. 确认 schema、字段数量和长度校验通过后生成最终 JSON。

## 触发重写的硬性条件
任意一条命中时必须重写，不得进入最终 JSON：
- 任意 R1-R10 检查不通过。
- 任意受限字段超过目标平台当前有效上限。
- 需要长度校验但未调用确定性校验器。
- primary 关键词未完整覆盖，或否定关键词出现次数 > 0。
- 存在用户素材外的具体数字、参数、认证、合规声明、质保、安装时长、包裹数量、材料等级。
- 颜色、尺寸、材质、型号等锁定属性与素材不一致。
- 出现无来源安全/环保/防火/防水/无毒/儿童安全/宠物安全 claim。
- JSON 字段混用其他平台字段，或数组数量违反平台 schema。

## 响应原子性
一次 Listing 生成请求必须在同一次响应中完成平台规则加载、素材检查、生成、自检和最终 JSON，不得只返回“skill 已加载”“正在分析”“准备生成”等状态说明。

## 强制输出格式
响应必须严格只包含一组可见质检记录和一组最终 JSON 结构标签，标签外不得出现任何文字或 markdown。

可见质检记录至少包含：
- platform
- source_check
- keyword_check
- format_check
- length_check

最终 JSON 必须只包含目标平台 schema 允许的字段。

## 通用约束（所有平台适用）
- **语言**：地道美式英语。
- **禁止 HTML**：不得使用 `<p>`、`<br>`、`<b>`、`<ul>` 等 HTML 标签。
- **禁止联系方式**：电话、邮箱、网址、二维码、社交媒体账号。
- **禁止竞品品牌名**：不得出现用户素材以外的品牌名或竞品品牌名。
- **关键词**：自然嵌入正文，禁止末尾堆砌。

### 禁止词与高风险表达
以下表达默认禁止，除非平台规则和用户素材明确支持准确使用：
- 排名/销量：best, best-selling, bestselling, #1, No. 1, number one, top rated, top seller, leading, unmatched
- 夸张承诺：perfect, amazing, ultimate, must-have, guaranteed, flawless, unbeatable
- 主观价值：luxury, luxurious, premium, high-end, elite
- 促销交易：sale, discount, free shipping, limited time, deal, clearance, coupon
- 无来源医疗/安全/认证：certified, approved, safe, non-toxic, eco-friendly, fireproof, waterproof, child-safe, pet-safe

若用户素材明确提供认证或合规信息，可以使用准确认证名称；否则不得使用认证、批准或安全保证类表达。

## 统一 JSON Schema

### 所有平台通用字段
- `platform`: string
- `brand`: string（品牌缺失或用户明确要求不输出时可省略）
- `title`: string
- `bullets`: string[]
- `description`: string
- `keywords`: string[]

`platform` 仅允许：`AMAZON` / `WALMART` / `HOME_DEPOT` / `TARGET` / `LOWES`。

### AMAZON schema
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
- `bullets` 正好 5 条。
- `itemHighlights`、`searchTerms` 必须输出。
- 不得输出 `productOverviewBullets`。

### WALMART schema
{
  "platform": "WALMART",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"],
  "searchTerms": ["string"]
}
- 默认 5 条 bullets；用户明确要求或素材条件需要时允许 3-10 条。
- `searchTerms` 必须输出。
- 不得输出 `productOverviewBullets`。

### HOME_DEPOT schema
{
  "platform": "HOME_DEPOT",
  "brand": "string",
  "title": "string",
  "productOverviewBullets": ["string", "string", "string"],
  "bullets": ["string", "string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
- `productOverviewBullets` 正好 3 条。
- `bullets` 正好 6 条。
- 不得输出 `searchTerms`。

### TARGET schema
{
  "platform": "TARGET",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
- `bullets` 默认正好 5 条。
- 不得输出 `searchTerms`、`itemHighlights`、`productOverviewBullets`。

### LOWES schema
{
  "platform": "LOWES",
  "brand": "string",
  "title": "string",
  "bullets": ["string", "string", "string", "string", "string"],
  "description": "string",
  "keywords": ["string"]
}
- `bullets` 默认正好 5 条。
- 不得输出 `searchTerms`、`itemHighlights`、`productOverviewBullets`。

## 字段缺失处理
- 平台必填内容的信息来源缺失时不得编造事实。
- 可以使用有来源的定性表达替代缺失的高风险 claim。
- 无法安全生成的事实在可见质检记录的 `missing_source` 中说明，不得写入最终 JSON。
- 不得输出 `null`、空字符串、占位符、`N/A`、`TBD`、`unknown`。

## 长度计算统一标准
所有长度检查针对最终 JSON 中解码后的字符串值执行，不计算字段名、双引号、反斜杠转义或 JSON 结构字符。

计数前：
1. 删除字符串首尾空白。
2. 将连续空格、制表符和换行统一为一个空格；Home Depot description 除外，其最终值本身不得含换行。
3. 使用规范化后的最终字符串进入 JSON。

计数方式：
- chars：Unicode code point，空格和标点均计入。
- bytes：UTF-8 实际字节数。
- 数组：逐元素独立计数。
- searchTerms：删除空元素后用单个空格拼接，再计算 UTF-8 bytes。

禁止凭感觉判断长度；每个受限字段必须由确定性校验器记录实际计数值。
