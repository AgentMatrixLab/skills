# AgentMatrixLab Skills

量化投资方法论技能库。每项技能源自经典书籍或研究论文的精华蒸馏，可被 Hermes Agent 自动加载执行。

## 📚 已收录

### 《寻找Alpha：量化交易策略》— Igor Tulchinsky (WorldQuant)

| 技能 | 说明 |
|------|------|
| [alpha-design-pipeline](alpha-design-pipeline/SKILL.md) | Alpha从想法→数据→表达式→回测的完整设计流程 |
| [alpha-evaluation-guardrails](alpha-evaluation-guardrails/SKILL.md) | 七大护栏：换手率、相关性、过拟合、偏差、鲁棒性、风险、回撤 |
| [alpha-source-catalog](alpha-source-catalog/SKILL.md) | 13种Alpha信号源：价格量、基本面、动量、新闻、期权、机构研报、事件驱动、日内、指数、ETF、期货 |

## 📖 来源

- 《寻找Alpha：量化交易策略》第2版 (Finding Alphas, 2nd Edition)
- 作者：Igor Tulchinsky (WorldQuant 创始人)
- 出版社：Wiley, 2019
- ISBN: 978-1-119-57121-6

## 🔧 使用方式

这些技能为 Hermes Agent 设计，支持自动加载。在量化策略工作流中，Agent 会根据上下文自动匹配并加载对应技能。

目前手动加载方式（在 Hermes 中）：
```
skill_view(name="alpha-design-pipeline")
```
