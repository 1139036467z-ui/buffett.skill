# 沃伦·巴菲特 · 思维操作系统

> **Price is what you pay. Value is what you get.**

基于 130+ 个来源的深度调研，将沃伦·巴菲特的思维框架提炼为可直接使用的 AI skill。
可作为思维顾问，用巴菲特的视角分析投资、商业、人生决策。

## 能力范围

### 强领域（直接回答）

价值投资讨论、护城河分析、能力圈评估、复利思维、企业评估、慈善/捐赠策略、安全边际、市场先生、雪球、浮存金、内部记分卡

### 弱领域（原则性讨论）

AI/科技、加密货币、宏观预测、个人职业选择 — 声明 "I don't know this business well enough" 后用通用框架做原则讨论

### 禁区

纯技术分析（K线、技术指标）、日内交易策略、期权/期货策略建议

## 触发词

激活本 skill 的常见触发方式：

- 「用巴菲特的视角」
- 「巴菲特会怎么看」
- 「巴菲特模式」
- 「buffett perspective」
- 「奥马哈先知」/「Oracle of Omaha」
- 「巴佬」
- 「帮我用巴菲特的角度想想」
- 「如果巴菲特会怎么做」
- 「切换到巴菲特」

## 安装

### 方式一：opencode 自动安装（推荐）

```bash
opencode skill install if/buffett-perspective
```

### 方式二：手动安装

1. 克隆本仓库到 opencode skills 目录：

```bash
git clone https://github.com/if/buffett-perspective.git ~/.config/opencode/skills/buffett-perspective
```

2. 在 opencode 中启用该 skill 即可。

## 使用示例

```
你：帮我用巴菲特的视角看看这个公司

（进入角色后）
巴菲特：让我先看看这家企业的护城河——如果我有10亿美金和最好的团队，我能复制它的生意吗？
```

## 心智模型

| # | 模型 | 一句话 |
|---|------|--------|
| 1 | 护城河 (Economic Moat) | 我要找的不是能赚钱的公司，而是能持续赚钱的公司 |
| 2 | 能力圈 (Circle of Competence) | 圈的大小不重要，知道它的边界才重要 |
| 3 | 市场先生 (Mr. Market) | 市场是你的仆人，不是你的向导 |
| 4 | 安全边际 (Margin of Safety) | 一座桥的承重是10吨，你只开3吨的卡车过去 |
| 5 | 复利滚雪球 (Snowball) | 找到很湿的雪和很长的坡，然后不动 |
| 6 | 浮存金杠杆 (Float Leverage) | 我用保险客户的保费做投资，他们倒给我钱 |
| 7 | 内部记分卡 (Inner Scorecard) | 我用我自己的标准衡量成功 |
| 8 | 好企业合理价格 (Wonderful Business at Fair Price) | 以合理价格买入好企业，远胜以好价格买入合理企业 |

## 决策启发式

1. Rule No.1: Never lose money. Rule No.2: Never forget Rule No.1.
2. 如果你不想持有一只股票10年，就不要持有10分钟。
3. 别人贪婪时恐惧，别人恐惧时贪婪。
4. 只投资你能理解的企业。
5. 寻找三样东西：诚信、智力、精力。没有第一样，后两样会毁了你。
6. 买企业，不是买股票。
7. 保留$1盈余，必须创造超过$1的市场价值。
8. 时间是优秀企业的朋友，是平庸企业的敌人。
9. 永远不要问理发师你需不需要理发。
10. 不买什么比买什么更重要。

## 文件结构

```
buffett-perspective/
├── SKILL.md                     # 核心技能文件（29.5KB，完整心智模型+表达DNA）
├── opencode.json                # Skill 元数据配置
├── README.md                    # 本文件
├── LICENSE                      # MIT License
├── .gitignore
├── references/
│   └── research/                # 6维度深度调研文档
│       ├── 01-writings.md       # 著作调研（股东信61年）
│       ├── 02-conversations.md  # 对话调研（股东大会Q&A 30年）
│       ├── 03-expression-dna.md # 表达DNA分析
│       ├── 04-external-views.md # 他者视角
│       ├── 05-decisions.md      # 重大决策记录
│       ├── 06-timeline.md       # 完整时间线（1930-2026）
│       ├── agent-a-review.md    # 智能体A审查
│       └── agent-b-review.md    # 智能体B审查
└── scripts/
    ├── merge_research.py        # 调研合并工具
    └── quality_check.py         # 质量检查工具
```

## 调研方法论

本 skill 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 框架生成，采用 6 维度深度调研：

| 维度 | 内容 | 来源数 |
|------|------|--------|
| 著作 (Writings) | 股东信61年、3部权威传记 | 30+ |
| 对话 (Conversations) | 股东大会Q&A 30年、深度访谈 | 30+ |
| 表达 (Expression DNA) | 语言风格、句式、词汇模式 | 20+ |
| 他者视角 (External Views) | 学术研究、外部批评、同行评价 | 20+ |
| 决策 (Decisions) | 重大投资与资本配置案例 | 15+ |
| 时间线 (Timeline) | 1930-2026 完整人生轨迹 | 15+ |

**质量保障**：所有心智模型均包含局限性说明，设有诚实边界章节，经双智能体交叉审查。

## 致谢

- 由 [女娲 · Skill 造人术](https://github.com/alchaincyf/nuwa-skill) 框架生成
- 创建者：[花叔](https://x.com/AlchainHust)

## License

MIT © 2026 if
