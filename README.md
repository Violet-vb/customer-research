# customer-research

一个可通过 Git 安装的 Codex 技能，用于做深度客户调研、销售推进分析和客户拜访准备。

## 这个技能能做什么

- 生成销售口径客户报告
- 生成经营与战略客户报告
- 对比两类报告的差异
- 梳理企业内部协作链条
- 梳理企业业务上下游链条
- 提炼客户突破切入点
- 根据会见职位补充定制化拜访问题

## 适用场景

- “帮我做某家公司的客户调研”
- “写一个销售能直接用的客户报告”
- “分析这家企业未来 12-24 个月的经营挑战”
- “梳理这家企业的协作链条和上下游”
- “准备客户拜访问题和销售切入点”

## 方法框架

技能默认采用以下研究与输出框架：

- `BANT-N`
- `PACE`
- `SPIN`
- `客户作战地图`

同时要求将内容分为：

- 公开事实
- 推断
- 待验证

## 默认产出

### 1. 销售口径客户报告

默认覆盖以下 6 个模块：

- 企业基础画像
- PACE 决策链
- BANT-N 需求分析
- 触客途径分析
- 竞争情报
- 销售切入点建议

### 2. 经营与战略客户报告

默认覆盖以下维度：

- 业务
- 组织
- 运营
- 供应链
- 渠道
- IT 与数据
- 财务
- 人力与管理

并额外输出：

- 企业内部协作链条
- 企业业务上下游链条
- 未来 12-24 个月主要经营挑战

### 3. 差异与突破

- 两类报告差异分析
- 3-5 个客户突破切入点
- 按职位补充 3 个拜访问题

## 仓库结构

```text
skills/customer-research/
  SKILL.md
  agents/openai.yaml
  references/
```

## 安装方式

### 方式 1：按仓库路径安装

```bash
python3 /Users/bytedance/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo Violet-vb/customer-research \
  --path skills/customer-research
```

### 方式 2：按 GitHub URL 安装

```bash
python3 /Users/bytedance/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --url https://github.com/Violet-vb/customer-research/tree/main/skills/customer-research
```

安装完成后，重启 Codex 以加载新技能。

## 使用方式

在对话里直接提：

- `使用 $customer-research 做客户研究`
- `帮我对某家公司做客户调研`
- `给这个客户做销售口径报告和经营分析`

例如：

```text
使用 $customer-research 为山东亚太中慧集团做一个客户研究
```

## 包含文件

- `skills/customer-research/SKILL.md`
- `skills/customer-research/agents/openai.yaml`
- `skills/customer-research/references/research-standards.md`
- `skills/customer-research/references/output-spec.md`
- `skills/customer-research/references/role-question-patterns.md`
- `skills/customer-research/references/sales-method-playbook.md`

## 说明

- 该技能适合非上市公司、集团型客户和产业链复杂客户。
- 对公开数据不足的客户，技能会明确标注“未找到可靠公开数据”。
- 如果用户提供飞书文档、会议纪要或内部材料，技能会优先吸收这些材料再组织输出。
