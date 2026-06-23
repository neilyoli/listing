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

### Description（产品描述）
- 1000 字符以内，**一整段文字，严禁分段或换行**，纯文本

## Output Format（在公共字段基础上追加 productOverviewBullets）

```json
{
  "title": "string（120字符以内，按类目模板）",
  "productOverviewBullets": ["string（40-50字符）", "string", "string"],
  "bullets": ["string", "string", "string", "string", "string", "string"],
  "description": "string（1000字符以内，纯文本一段）",
  "brand": "string",
  "keywords": ["string"]
}
```
