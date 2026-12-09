# Taxonomy Registry — 类型体系成长注册表 v5.0

本文件定义当前领域知识库的知识元类型注册规则。

> v5.0（2026-12-01）：按《知识蒸馏系统搭建手册》第四章扩建为 **15 类**；恢复 `concept` 为「观念」类型。旧 `concept → term` 的单向迁移规则撤销。

## 一、设计原则

1. **基础类型先行**：15 类 knowledge unit，4 类 structure node；Cluster 属于发现候选，不是结构类型。
2. **发现优先于预设**：新类型必须来自摄入、查询、审查中的反复结构性需求。
3. **类型晋升有证据**：候选类型必须证明现有类型无法清晰表达其语义角色。
4. **迁移可恢复**：新增、合并、弃用类型须保留映射记录（见 taxonomy-migration-map.json）。
5. **领域可替换**：不同垂直领域可扩展不同类型，但共享同一套生命周期和审查协议。
6. **子类受控**：每类子类必须来自本文件与 `taxonomy.md` 的受控表；未列出的值一律非法。新子类先进入候选池，攒够同类案例再转正。

## 二、Knowledge Units（15 类基础类型）

| 目录 | type | 中文 | 角色 |
|------|------|------|------|
| `persons/` | `person` | 人物 | 可指认到单个自然人的行动者 |
| `families/` | `family` | 家族 | 成员资格由血缘／婚姻／收养决定的亲缘群体 |
| `institutions/` | `institution` | 机构 | 成员资格由章程／职务／加入程序决定的组织，不行使公共权力 |
| `political-entities/` | `political-entity` | 政治主体 | 可立法／征税／司法／外交／行政强制的统治实体 |
| `civilizations/` | `civilization` | 文明 | 已进入国家阶段的最大社会文化单位 |
| `cultures/` | `culture` | 文化 | 弥散共享的实践／形态／传统／运动，无固定组织边界 |
| `places/` | `place` | 地点 | 可被说「在……之内」的地理实体 |
| `buildings/` | `building` | 建筑 | 被建造、不可移动、可进入的建造物 |
| `works/` | `work` | 作品 | 被制作、可移动、可观看／触摸的造物 |
| `publications/` | `publication` | 出版物 | 经刊行、具书目身份的文本 |
| `archives/` | `archive` | 档案 | 未刊、具文献形态的文本或铭刻 |
| `terms/` | `term` | 术语 | 可下定义、指向一个具体词的概念单位 |
| `concepts/` | `concept` | 观念 | 需一个以上术语才能说清的思想整体 |
| `events/` | `event` | 事件 | 一次性、有起止时间与参与者的发生 |
| `procedures/` | `procedure` | 工序 | 可重复、有角色与步骤的操作 |

## 三、Structure Nodes（4 类）

| 目录 | node_type | 角色 | 判断规则 |
|------|-----------|------|---------|
| `structure/domains/` | `domain` | Level 1 总问题域 | 当前项目信息可视化史与理论 |
| `structure/dimensions/` | `dimension` | Level 2 分析维度 | 当前 A–E 五维度 |
| `structure/themes/` | `theme` | 稳定问题群 | hierarchy Level 3；A.1/B.2 等代码 |
| `structure/topics/` | `topic` | 可研究问题 | hierarchy Level 4；组织多类 KU 材料 |

> structure node 不是 knowledge unit。如果一个对象可包含多个 unit，应提升为 structure node。
> canonical hierarchy 为 domain -> dimension -> theme -> topic -> KU。Cluster 仅存在于 discovery candidate/work package，可对任意层级形成召回信号，但不能作为正式 structure node。

## 四、Assertion & Evidence 层

| 元素 | 存储 | 格式 |
|------|------|------|
| `claim` | `quality/claim-registry.yml` | YAML |
| `evidence` | `quality/` | JSON |
| `source` | 嵌入 claim/evidence | 内联 |
| `citation` | 嵌入 source | Chicago 17th |

> claim 不作为 knowledge unit 目录存在。旧 `ideas/` 目录已归档至 claim-registry.yml。

## 五、新增 7 类的受控子类（v1.0）

以下子类为扩建初版，未列出的值非法。正式建卡前若需要表外值，先进入子类候选池，不得直接使用。

| type | sub_type 受控值 |
|------|----------------|
| `family` | `lineage` \| `clan` \| `household` \| `dynasty-family` \| `other` |
| `political-entity` | `city-state` \| `kingdom` \| `empire` \| `dynasty-state` \| `chiefdom` \| `confederation` \| `other` |
| `civilization` | `river-valley` \| `maritime` \| `continental` \| `other` |
| `culture` | `archaeological-culture` \| `cultural-movement` \| `tradition` \| `style` \| `other` |
| `building` | `palace` \| `temple` \| `tomb` \| `fortification` \| `civic` \| `domestic` \| `industrial` \| `other` |
| `archive` | `document` \| `inscription` \| `manuscript` \| `correspondence` \| `administrative-record` \| `other` |
| `concept` | `theory` \| `philosophy` \| `doctrine` \| `ideology` \| `framework` \| `other` |

原有 8 类的 `sub_type` 不变，见 `.agents/skills/01-intake/ingest/references/taxonomy.md`。

## 六、相邻类型判定

按手册 4.2 的顺序判定：①术语 → ②观念 → ③工序 → ④事件 → ⑤集体 → ⑥地点 → ⑦建筑 → ⑧作品 → ⑨文本 → ⑩人物。

| 易混对 | 判定问题 | 归属 |
|------|----------|------|
| 术语 vs 观念 | 一个词可下定义，还是多个术语构成的思想整体？ | 前者 `term`，后者 `concept` |
| 文化 vs 文明 | 是否已进入国家阶段的最大社会文化单位？ | 否 `culture`，是 `civilization` |
| 政治主体 vs 机构 | 是否行使公共权力？ | 是 `political-entity`，否 `institution` |
| 政治主体 vs 家族 | 成员资格由血缘决定，还是由统治权决定？ | 亲缘群体 `family`，统治实体 `political-entity` |
| 建筑 vs 地点 | 是否被建造、不可移动、可进入？ | 是 `building`，否 `place` |
| 建筑 vs 作品 | 是否可移动？ | 不可移动 `building`，可移动 `work` |
| 出版物 vs 档案 | 是否已经刊行、具书目身份？ | 是 `publication`，否 `archive` |
| 工序 vs 术语 | 是「怎么做」，还是「是什么」？ | 操作 `procedure`，概念 `term` |

## 七、废弃类型映射

以下旧类型已完成迁移，不再作为当前 Knowledge Unit 类型：

| 旧 type | 新 type | 迁移日期 |
|---------|---------|---------|
| `technique` | `procedure` 或 `term` | 2026-05-08 |
| `case` | `event` 或 `topic`（structure node） | 2026-05-08 |
| `idea` | `claim-registry.yml` 或 `term` | 2026-05-08 |
| `theme` | structure node（非 knowledge unit） | 2026-05-08 |
| `conflict` | frontmatter `conflicts` 字段或 quality/ | 2026-05-08 |

> `concept` 不再是废弃类型。历史 `concept` 卡片按语义分流：术语性内容归 `term`，多术语构成的思想整体归 `concept`，断言归 claim-registry。完整映射见 `06-runtime/governance/taxonomy-migration-map.json`。
