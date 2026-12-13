# worth-it-job-analysis

<p align="center">
  <strong>求职者尽调分析工具——"值得去吗？应聘价值分析"</strong>
  <br>
  A CodeBuddy / AI Coding Assistant Skill for job seekers
</p>

---

## 这是什么

一个 [CodeBuddy](https://www.codebuddy.ai) 技能包（Skill）。安装后，求职者只需报出公司名称，AI 即可自动从公开渠道抓取雇主口碑、经营状态、盈利能力、行业趋势与风险事件，并按固定 12 板块结构输出一份「应聘价值风险分析报告」（HTML，含可点击数源链接）。

A CodeBuddy Skill that helps job seekers evaluate whether a company is worth joining. Just type a company name, and the AI automatically gathers employer reviews, financial data, industry trends, and risk events from public sources, then generates a structured 12-section due-diligence report in HTML.

## 功能特点 / Features

- **12 板块固定结构**：从公司基本面到求职建议，全覆盖
- **求职者视角**：一切结论落到"对我入职意味着什么"
- **数据可追溯**：每条关键数据附可点击数源链接
- **正反平衡**：口碑、稳定性、薪资都呈现两面
- **分岗位建议**：根据公司业务类型自适应选择岗位分类
- **求职者画像（可选）**：支持输入简历或回答 7 个问题，生成个性化求职建议
- **横向对比**：多家公司一键对比，含四象限定位图
- **中英文双语数据源**：支持中国和海外市场分析
- **宏观利弊分析**：政策环境、经济周期、地缘政治、技术拐点
- **护城河分析**：核心竞争力 vs 竞品对比 + 优势是否仍在强化

## 12 板块结构 / Report Structure

| # | 板块 | 内容 |
|---|---|---|
| 1 | 结论速览 | 一句话结论 + 分岗位建议 |
| 2 | 公司基本面 | 核心业务产品、底层技术、产业版图、行业地位 |
| 3 | 经营状态 | 近 3-4 年营收/净利趋势 |
| 4 | 盈利能力 | 毛利率、净利率、负债率/现金流 |
| 5 | 雇主口碑 | 正反两面评价（多平台交叉） |
| 6 | 稳定性分析 | 业务稳定性 + 护城河 + 团队稳定性 |
| 7 | 晋升机会 | 晋升机制 + 培训机制 + 天花板 |
| 8 | 薪资待遇 | 分层薪资表 + 福利体系 |
| 9 | 行业趋势 | 行业增速 + 宏观利弊因素 |
| 10 | 综合评分 | 六维 10 分制评分条 |
| 11 | 求职建议 | 🟢🟡🔴 三级建议 + 面试必问清单 |
| 12 | 数源链接 | 分类列出，全部可点击 |

## 安装方法 / Installation

### 方式一：通过 CodeBuddy 安装

1. 下载本仓库的 zip 文件
2. 在 CodeBuddy 中导入技能包

### 方式二：手动安装

将仓库内容复制到 CodeBuddy 技能目录：

```bash
# 用户级技能（所有项目可用）
git clone https://github.com/yfrancescal26/worth-it-job-analysis.git
cp -r worth-it-job-analysis ~/.codebuddy/skills/
```

## 使用方法 / Usage

安装后，在 CodeBuddy 对话中直接报公司名即可触发：

```
分析一下比亚迪
这家公司值不值得去
帮我看看 XX 公司
```

多家公司对比：

```
对比大华、奥克斯、安克创新、吉利汽车
```

## 技能结构 / Skill Structure

```
worth-it-job-analysis/
├── SKILL.md                              # 技能主文件（工作流 + 规则）
├── references/
│   ├── report-blueprint.md               # 12 板块撰写规范 + 评分锚点 + 数据源
│   └── comparison-blueprint.md           # 横向对比规范 + 四象限矩阵
└── assets/
    └── report-template.html              # HTML 报告模板（CSS + 骨架）
```

## License

MIT
