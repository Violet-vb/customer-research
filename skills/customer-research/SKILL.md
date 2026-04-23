---
name: customer-research
description: 深度客户调研与销售突破规划。Use when Codex needs to research a company or target account, produce a sales-oriented customer report, produce a business and strategy report, compare the two perspectives, map the customer's internal collaboration chain and upstream/downstream chain, identify current pain points, management challenges, and optimization expectations, or prepare role-specific discovery questions before customer meetings. Trigger on requests such as “做客户调研”“写客户报告”“梳理经营挑战”“梳理协作链条”“梳理上下游”“找销售切入点”“准备客户拜访问题”.
---

# 客户调研

## 核心原则

- 先还原事实，再给判断。
- 先同时产出两份报告，再做差异分析、突破切入点和职位问题。
- 始终把“公开事实”“推断”“待验证”分开写。
- 明确标注时间范围，使用绝对日期。
- 遇到缺失数据时直接写“未找到可靠公开数据”，不要补猜。

## 开始前

1. 先读 [references/research-standards.md](references/research-standards.md)。
2. 用户给了飞书方法文档或内部材料时，优先读取。
3. 需要产出销售口径报告时，读取 [references/sales-method-playbook.md](references/sales-method-playbook.md)。
4. 正式写报告前，读取 [references/output-spec.md](references/output-spec.md)。
5. 用户已经明确要见的客户对象或职位时，再读取 [references/role-question-patterns.md](references/role-question-patterns.md)。

## 输入检查

优先确认以下信息；只有在主体不明确或会导致明显误判时，才额外追问一个简短问题。

- 客户主体全称，必要时补充地域、品牌名、上市主体或业务单元
- 这次研究的目标：销售推进、拜访准备、战略理解、竞争情报，或复合目标
- 用户给出的飞书方法文档、内部纪要、历史方案、会议记录
- 是否已有要拜访的客户对象和职位

## 工作流

### 1. 建立事实底座

- 使用最新公开信息；优先官方资料、监管披露、权威行业资料，再补充高可信媒体。
- 先确认公司主体、主营业务、区域布局、关键产品或服务、近期战略动作。
- 尽量覆盖这些维度：战略、业务、组织、运营、供应链、渠道、IT、财务、人力。
- 为每个关键结论补来源；重要数字尽量双重校验。
- 引用时间敏感信息时写出具体日期，不写“最近”“今年”这类相对时间。

### 2. 读取方法文档和内部材料

- 用户给了飞书方法文档时，先尝试通过 `lark-doc` 读取；按 `lark-shared` 的认证规则处理权限。
- 方法文档 URL：`https://bytedance.larkoffice.com/docx/LxucdgkvQoStFxxddSccc69enue`
- 如果方法文档可访问，优先沿用其销售口径结构和术语，核心采用 `BANT-N + PACE + SPIN + 客户作战地图`。
- 如果方法文档因授权或权限失败无法读取，明确说明这一点，并改用 [references/sales-method-playbook.md](references/sales-method-playbook.md) 中的内置销售框架继续。

### 3. 产出报告 A：销售口径客户报告

- 站在销售、客户经营、账户规划视角写。
- 目标是帮助推进客户突破，而不是单纯介绍公司。
- 如果方法文档可访问，优先复用其章节；否则按 [references/sales-method-playbook.md](references/sales-method-playbook.md) 的《客户作战地图》结构输出。
- 明确回答这些问题：
  - 客户当前最可能在推动什么
  - 哪些痛点会让客户愿意投入预算或资源
  - 哪些管理挑战会让项目更有紧迫性
  - 哪些角色最可能成为支持者、拍板者、阻力方
- 销售口径报告优先映射为 6 个模块：
  - 企业基础画像
  - PACE 决策链
  - BANT-N 需求分析
  - 触客途径分析
  - 竞争情报
  - 销售切入点建议
- 调研中如需设计访谈问题，优先用 `SPIN`，其中 `Implication` 问题最重要，用于放大不解决问题的业务代价。

### 4. 产出报告 B：经营与战略客户报告

- 站在业务研究和经营分析视角写，不要只写销售机会。
- 必须覆盖：
  - 企业经营与战略现状
  - 从业务、组织、运营、供应链、渠道、IT、人力、财务等维度分析现状
  - 企业未来 12-24 个月的主要经营挑战
  - 企业内部协作链条
  - 企业业务上下游链条
- 如果用户原始要求存在残缺表述，例如“请帮我罗列出”后面缺少对象，就补最有用的清单，并明确写出假设。默认优先补：
  - 关键部门与关键角色
  - 外部生态参与方
  - 待验证问题清单

### 5. 输出两份报告的差异

- 比较两份报告的目标、受众、证据结构、关注重点、行动价值。
- 指出：
  - 哪些内容只在销售口径报告中重要
  - 哪些内容只在经营战略报告中重要
  - 哪些交叉点最适合拿来做销售突破
- 不要只写“角度不同”；要落到业务含义和下一步动作。

### 6. 生成客户突破切入点文档

- 基于前面的事实和差异，提出 3-5 个切入点。
- 每个切入点都要写清：
  - 当前业务信号
  - 为什么现在紧迫
  - 会影响哪些业务指标
  - 哪个角色最在意
  - 可以怎么提问让客户感到紧迫
- 优先从收入、毛利、现金流、交付效率、供应链韧性、合规风险、客户体验、组织协同这类硬结果出发。
- 避免泛泛而谈的“数字化升级”“提升效率”，除非能明确对应具体场景和指标。

### 7. 询问会见对象并补职位问题

- 完成前四项产出后，再单独问一句：
  - `这次需要见的客户对象和职位是什么？`
- 用户回复后，为每个职位补充 3 个问题。
- 问题必须贴合该职位的职责、指标、近期压力和可能的项目决策权。
- 如果用户一次给多个职位，为每个职位分别给 3 个问题。
- 如果职位描述较模糊，基于常见职责做最合理假设，并明确写出假设。

## 写作要求

- 默认使用中文；只有用户明确要求时再切换语言。
- 优先用短段落和小标题，不要堆大段泛论。
- 对关键结论尽量附来源链接或来源标签。
- 对推断写明依据，例如“推断：根据 A、B、C 三项信号判断”。
- 对无法公开验证但值得追问的内容，归入“待验证问题”。
- 如果材料不够，不要停在“信息不足”；先给出已验证结论、缺口和下一步建议。
