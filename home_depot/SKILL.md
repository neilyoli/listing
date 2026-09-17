---
name: home_depot
description: "Use this skill when generating a Home Depot Listing for furniture products. Triggers when platform=HOME_DEPOT is specified in the request."
---

# Home Depot Listing 专属规则

## SEO 与语言风格
- 关键词埋点：自然嵌入类目核心词（TV Stand, Console Table, Accent Cabinet, Entryway Table）
- 语调：专业、技术导向，以"家装项目"为中心
- 单位：统一使用美国标准（`in.`、`lbs.`）

## 字段规则

### Title（产品标题）

* **标题模板来源**：必须读取 `<ProductInformation>` 中的 `标题模板` 字段。
* `标题模板` 的实际内容由外部程序将 `{{titleTemplate}}` 替换后传入，生成时不得输出 `{{titleTemplate}}` 字面量。
* Home Depot 标题必须以传入的 `标题模板` 为唯一结构依据，不再使用内置类目模板。
* 标题必须控制在 **120 字符以内**。
* 标题应优先保留模板中的字段顺序、固定词、单位、连接词和平台要求词。
* 模板中的动态字段只能使用用户素材中明确提供的信息填充，不得编造、推测或使用示例值。
* 若模板字段对应的信息缺失，必须按 `Title Template Fallback` 规则处理。
* 若关键词覆盖与标题模板冲突，优先级为：

    1. 平台字符上限
    2. 用户传入标题模板
    3. 事实准确性与属性锁定
    4. 用户传入标题模板
    5. primary 关键词自然覆盖
    6. secondary / optional 关键词自然覆盖

### Title Template Handling（标题模板处理）

生成标题时必须按以下步骤执行：

1. 读取 `<ProductInformation>` 中的 `标题模板`。
2. 识别模板中的固定文本和动态字段。
3. 固定文本必须保留，除非会导致标题超过 120 字符。
4. 若标题模板中的固定文本与用户素材事实冲突，必须以用户素材为准，并在可见质检记录的 `template_conflict` 字段中记录冲突，最终 JSON 中不得保留错误 claim。
5. 动态字段必须从用户素材中取值。
6. 颜色、尺寸、材质、型号、数量、承重、适配尺寸、认证、系列名等字段必须与用户素材逐字符一致。
7. 不得将平台示例、历史类目模板或常识信息作为字段默认值。
8. 不得为了填满模板而补写无来源信息。
9. 生成后必须检查标题是否仍符合模板顺序和 120 字符限制。

### Title Template Fallback（标题模板字段缺失处理）

若标题模板中的某个动态字段缺失，按以下规则处理：

* 缺失字段是数字、尺寸、承重、适配尺寸、高度、长度、层数、认证、质保、安装时间等高风险事实时：必须省略该字段或删除对应短语，不得补默认值。
* 缺失字段是颜色、材质、功能、系列名等核心属性时：优先使用用户素材中的已验证属性；若素材未提供，省略该字段。
* 若模板中某个固定短语依赖缺失字段才能成立，例如 `Fits TV's up to [size]`，而 `[size]` 缺失，则必须删除整个短语。
* 若模板中 `with [feature]` 的 feature 缺失，则删除 `with [feature]`，或替换为用户素材中明确提供的功能。
* 若删除缺失字段后标题不自然，可以轻微调整连接词，但不得改变核心属性或新增事实。
* 在可见质检记录的 `missing_source` 字段中记录缺失字段。
* 最终 JSON 的 `title` 字段中不得出现模板占位符、空括号、`N/A`、`TBD`、`unknown`、`{{titleTemplate}}` 或未替换变量。

### Title Template Examples

传入模板：
`[Brand] [Color/Finish] TV Stand Entertainment Center Fits TV's up to [TV Size] with [Feature]`

素材完整时：
`ComfyZone Brown TV Stand Entertainment Center Fits TV's up to 65 in. with Storage Cabinets`

素材缺少 TV Size 时：
`ComfyZone Brown TV Stand Entertainment Center with Storage Cabinets`

素材只提供基础信息时：
`ComfyZone Brown TV Stand with Storage Cabinet`

传入模板：
`[Series] [Length] in. [Color] Console Table with [Feature]`

素材缺少 Series 时：
`42 in. Brown Console Table with Storage Shelf`

素材缺少 Length 和 Series 时：
`Brown Console Table with Storage Shelf`

### productOverviewBullets（三点核心描述）
- **3 条**，每条 40-50 字符
- 极简主义，仅保留核心利益点（承重、材质、核心功能），不含形容词

### Bullets（六点详细卖点）
- 默认 **6 条**，如运行时上下文提供 bulletPointCount，则按 bulletPointCount 数量生成。每条 210-250 字符推荐 170-230 字符，绝对不得超过 250 字符；信息不足时可以更短，禁止为了凑长度重复或编造。
- 应优先包含素材中已提供的技术参数。若素材未提供承重、LED 亮度、认证、电流、调节档位等信息，不得补写具体数值或认证，只能使用有来源的功能描述。
- 格式：`小标题: 详细技术参数和应用场景`
- 强制内容顺序：
  1. 结构/材质（木材种类或承重磅数）
  2. 核心技术（LED亮度、火焰档位等）
  3. 功能集成（充电端口电流等）
  4. 安全/认证（CSA认证、防倾倒原理）
  5. 空间/收纳（隔板调节档位）
  6. 安装/维护（组装说明、清洁建议）

### 高风险事实字段处理

以下内容只有在用户素材明确提供时才可写入：
- 承重磅数
- LED 亮度、色温、火焰档位
- 充电端口数量、电流、电压
- CSA / UL / CARB / FCC 等认证
- 防倾倒、防火、防水、环保等级
- 隔板调节档位
- 安装时间
- 包裹数量
- 质保年限

若素材未提供，不得编造具体数值或认证。
可以改为有来源的定性表达，例如：
- "built for stable everyday use"
- "designed with practical storage space"
- "supports everyday living room organization"

### Description（产品描述）
- 1000 字符以内，**一整段文字，严禁分段或换行**，纯文本

## Home Depot 专属覆盖
- Title Template 规则完全覆盖总控 R5
- productOverviewBullets 不适用总控 R6
- 六条 bullets 以技术事实和用户利益为主，不强制每条同时包含完整三段式结构
- 210-250 字符为推荐目标，不是必须达到的最低长度
- 250 字符为绝对上限
- 信息不足时允许低于 150 字符，禁止为了满足最低长度添加空洞内容或无来源事实

## Output Schema

遵守总控 `HOME_DEPOT schema`。
本平台额外要求：
- `productOverviewBullets` 正好 3 条
- `bullets` 默认正好 6 条；如运行时提供 bulletPointCount，则以 bulletPointCount 为准
- 不得输出 `searchTerms`
