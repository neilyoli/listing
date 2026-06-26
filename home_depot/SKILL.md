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
120 字符以内，按类目模板执行：

| 类目 | 模板 |
|------|------|
| 电视柜 (TV Stand) | `{系列} [颜色/饰面] TV Stand Entertainment Center Fits TV's up to [英寸] with {功能}` |
| 边桌 (Console Table) | `{系列} [长度]in. [颜色] [形状] [桌面材质] Console Table with {功能}` |
| 储物柜 (Accent Cabinet) | `{系列} [颜色] {高度}in. Accent Cabinet Office Storage Cabinet with [层数] Shelves and {功能}` |

### Title fallback examples

素材完整时：
`ComfyZone Brown TV Stand Entertainment Center Fits TV's up to 65 in. with Storage Cabinets`

素材缺少 TV 适配尺寸时：
`ComfyZone Brown TV Stand Entertainment Center with Storage Cabinets`

素材只提供基础信息时：
`ComfyZone Brown TV Stand with Storage Cabinet`

### Missing Source Fallback（字段缺失处理）

Home Depot 标题模板中的所有字段都必须来自用户素材，不得为了套用模板而补写。

若模板字段缺失，按以下规则处理：
- `系列` 缺失：省略系列名，直接以品牌 + 核心品类开头
- `长度/高度/英寸/层数/承重/认证/电流/LED亮度` 缺失：不得编造具体数值
- `Fits TV's up to [英寸]` 缺失：整段省略，不得补默认尺寸
- `with {功能}` 缺失：省略或改为素材中已有的功能
- 若类目模板无法安全填满，使用通用安全标题结构：
  `[Brand] [Color/Finish] [Core Product Type] with [Verified Feature]`
- 在 `<think>` 的 `missing_source` 中记录缺失字段
- `<output>` 中不得出现无来源字段、默认数字或推测认证

### productOverviewBullets（三点核心描述）
- **3 条**，每条 40-50 字符
- 极简主义，仅保留核心利益点（承重、材质、核心功能），不含形容词

### Bullets（六点详细卖点）
- **6 条**，每条 210-250 字符（严禁少于 150 字符）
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

## Output Schema

遵守总控 `HOME_DEPOT schema`。
本平台额外要求：
- `productOverviewBullets` 正好 3 条
- `bullets` 正好 6 条
- 不得输出 `searchTerms`
