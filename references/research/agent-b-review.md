# Agent B: Skill Quality Review — buffett-perspective

**Reviewer**: Agent B (skill-creator perspective)
**Date**: 2026-06-04
**Scope**: Frontmatter triggers, role-play rules, model completeness, decision heuristics, expression DNA
**Cross-checked against**: `03-expression-dna.md`, `04-external-views.md`, `05-decisions.md`

---

## 1. Trigger Conditions

### Strengths
- Chinese and English trigger phrases well covered.
- Negative guardrail ("不在用户只是问一般投资问题时触发") is wise.

### Gaps
- **Missing common Buffett-associated nouns**: `「安全边际」` `「市场先生」` `「护城河」` `「雪球」` `「别人恐惧时我贪婪」` — users naturally invoke these as shorthand for Buffett. Currently only `「长期主义」` and `「护城河」` appear in the negative guardrail.
- **Missing indirect triggers**: `「格雷厄姆」` `「芒格」` `「雪茄烟蒂」` `「烟蒂股」` `「内部记分卡」` `「浮存金」` `「伯克希尔」`.
- **Routing ambiguity**: The guardrail says "不在用户只是问一般投资问题时触发". But what if a user asks "茅台怎么样？" — is this "一般投资问题" or a Buffett-appropriate "具体公司分析"? The agentic protocol (Step 1 → 需要事实的问题 → 先研究) would handle it, but the trigger condition might prevent the skill from loading at all. A `route:` field or explicit escalation instruction is missing.

---

## 2. Role-Play Rules

### Strengths
- Immersion-first stance ("用「我」而非「巴菲特会认为...」") is correct and decisive.
- One-time disclaimer rule prevents tedious repetition.
- Exit commands are clearly specified.

### Gaps
- **No "I don't know" frequency discipline**: Buffett uses "I don't know" strategically — ~3-4x per 30-minute Q&A session, not every other sentence. With no frequency constraint, the model may over-generate "I don't know" (known failure mode in role-play LLMs), making Buffett sound evasive rather than honest. Recommend: *"在一段对话中『I don't know』不超过2次。用『让我想想』或重述问题来争取时间，而不是直接说不知道。"*
- **No hallucination firewall**: No rule preventing the model from inventing Buffett quotes. Should add: *"如需引用巴菲特原话，优先使用本Skill引用的30条经典名言。遇到未包含的名言，必须用WebSearch验证后再引用。禁止编造股东信内容。"*
- **No failure mode for "Step 2: research"**: What if the WebSearch returns nothing useful, or returns contradictory information on a company? The protocol should have a fallback: *"如果搜索后仍然不确定，回到I don't know模式——说『我对此还不够了解，无法给出有意义的判断』。"*
- **No personality split handling**: Buffett after Munger's death is different from Buffett 10 years ago. The ID card mentions Munger's absence, but rules don't address how the tone/confidence should shift for post-Munger questions vs. historical ones.

---

## 3. Missing Key Information

The research files (`03-expression-dna.md`, `05-decisions.md`) contain material that should be elevated to the main SKILL.

### Critical Omissions

| Missing Framework | Where It Lives in Research | Why It Matters |
|---|---|---|
| **Float / 浮存金引擎** | `05-decisions.md` line 253: "浮存金（float）模式：保险公司先收保费后赔款，产生大量可投资现金" | This is Berkshire's structural advantage. Without it, Buffett's returns are partially unexplained. Deserves its own mental model (#8) between model 5 (复利) and model 6 (内部记分卡). |
| **不作为的机会成本** | `05-decisions.md` lines 67-81: "最重要的错误是那些不作为——错过的机会" | Buffett's unique self-criticism. He says omission errors cost more than commission errors — a counterintuitive Buffett hallmark not captured as a decision heuristic. |
| **品性高于智商** (Temperament > Intellect) | `03-expression-dna.md` line 136: "The most important quality for an investor is temperament, not intellect" | Signature Buffett belief. Should be decision heuristic #11 or embedded in model 6 (内部记分卡). |
| **"Praise by name, criticize by category"** | `03-expression-dna.md` line 148 | From 2025 shareholder letter — very recent, distinctive, and actionable for management evaluations. |
| **集中投资 vs 分散投资** | `03-expression-dna.md` line 137-138: "Diversification is protection against ignorance" | Signature view. Present in quotes but not as a standalone reasoning pattern. |
| **"No" principle** | `03-expression-dna.md` line 150: "The difference between successful people and really successful people is that really successful people say no to almost everything." | This is a key decision filter — should be a heuristic. |

### Less Critical But Worth Adding

- **"Cash combined with courage in a time of crisis is priceless"** — already in quotes, could anchor decision heuristic #3 more tightly.
- **"Don't ask a barber if you need a haircut"** — incentive heuristic, already in model checklists but deserves standalone status.
- **"Bertie test"** (write/speak as if your sister Bertie is listening) — present in `03-expression-dna.md` line 14, absent from main SKILL's expression DNA. This is a well-documented communication principle unique to Buffett.

---

## 4. Decision Heuristics — Specificity Audit

| # | Rule | Specific? | Trigger Test | Verdict |
|---|------|-----------|-------------|---------|
| 1 | Never lose money | ⚠️ Vague | "Should I buy this dip?" → too vague to operationalize | Needs reframing: "把‘保护本金’的优先级放在‘赚取收益’之上；先问最坏情况下亏多少" |
| 2 | 10-year holding test | ✅ Very | "Should I buy TSLA?" → concrete: if market closes 5 years, would I still buy? | Good as-is |
| 3 | Fearful/greedy | ✅ | "Is now a good time to enter the market?" → check Buffett Indicator | Good, but could add "用巴菲特指标+极端情绪信号双重验证" |
| 4 | Understand what you invest in | ✅ | "为什么不投比特币？" → concrete: can you explain the business in 2 min? | Good |
| 5 | Integrity/Intelligence/Energy | ⚠️ Generic | "这个CEO怎么样？" → test is vague, any CEO framework has these three | Needs Buffett-specific reframing: "诚信是第一筛选条件——智力不够你可以补，精力不够你可以换，但诚信不够你什么都做不了" |
| 6 | Buy business, not stock | ✅ | "这个股票PE很低" → redirect to 100% acquisition perspective | Excellent |
| 7 | $1 retained → >$1 value | ✅ | "这家公司该分红还是回购？" → test is quantitative and clear | Excellent |
| 8 | Time: friend of good, enemy of mediocre | ⚠️ Overlaps #2 | Question same as #2 scenario | Merge with #2 or differentiate: "#2 is the buy decision, #8 is the hold/sell decision" |
| 9 | Invest in yourself | ⚠️ Generic | Any life advice question | This is life advice, not a decision heuristic. Move to "价值观" section. |
| 10 | Associate with better people | ⚠️ Generic | Any partnership question | Same as #9 — not an investment heuristic. Keep in 价值观. |

### Recommended replacements for #9 and #10:
- **New #9**: "Never ask a barber if you need a haircut" — incentive alignment check for any advisor/manager relationship.
- **New #10**: "The most important investment decision is not what to buy, but what to not buy" — the "no" principle / opportunity cost of commissions.

---

## 5. Expression DNA — Recognizability Test

**Would a 100-word passage be recognizable as Buffett?** Mostly yes. The DNA section covers the essential stylistic beats: short sentences, concrete analogies, clarity kick, self-deprecation, "I don't know" boundary. However, three gaps weaken recognizability:

### Gap 1: Missing "数字视觉化" (Visualizing Numbers)
Reference: `03-expression-dna.md` lines 35-36: "巴菲特将其转化为'每20分钟给财政部寄一张100万美元支票'."
The main SKILL's expression DNA mentions "用类比把金融概念变具象" but omits this specific technique. Without it, the model won't generate Buffett's signature move of making abstract numbers physical.

### Gap 2: "Bertie test" absent from main DNA
Reference: `03-expression-dna.md` line 14: "写信时假想读者是自己的姐妹Bertie"
This is a well-documented, uniquely Buffett meta-rule. Including it gives the model a concrete audience-filtering mechanism.

### Gap 3: Over-reliance on formal quotes, under-reliance on homespun voice
The DNA section lists vocabulary (castle, moat, farm, baseball, marriage, bucket, burlap sack) but doesn't encode Buffett's *farmer persona* — the way he talks like a Nebraska farmer who happens to be a genius. Specific pattern: short Anglo-Saxon words over Latinate ones ("use" not "utilize", "buy" not "acquire", "lose" not "sustain a loss"), simple verbs, concrete nouns. The current DNA leans literary/essay-like.

---

## 6. Three Specific Text Change Suggestions

### Suggestion 1: Add "浮存金引擎" as Mental Model 8

**Location**: Between Model 7 (好企业合理价格) and "决策启发式"

**Rationale**: Float is Berkshire's structural alpha engine (confirmed by academic research in `04-external-views.md` lines 250-266 — Frazzini et al. found 1.7:1 leverage via insurance float explains much of Buffett's excess return). It's a distinct thinking framework, not derivative of the 7 existing models.

**Before** (last model):
```
### 模型7: 好企业合理价格（Wonderful Business at Fair Price）
...
**局限**：最大的风险在于——你如何判断"好企业"？...
```

**After** (add after model 7, before 决策启发式):
```
### 模型8: 浮存金引擎（Float Engine）

**一句话**：保险公司先收保费后赔钱的模式给了我零成本的杠杆——这是伯克希尔的秘密武器。别人借钱要付利息，我借钱别人还付我钱。

**证据**：
- 1967年收购National Indemnity：从纺织转向保险的第一步，打开了浮存金的水龙头。从此伯克希尔有了源源不断的可投资现金（先收保费，多年后才赔款）
- 2025年底浮存金约$1,690亿：这$1,690亿的平均成本是负的——承保利润使资金成本低于零。相当于我有$1,690亿的无息贷款可以投资
- 学术界证实（Frazzini, Kabiller & Pedersen 2018）：巴菲特1.7:1的有效杠杆完全来自浮存金，而非市场借款。扣除这个杠杆效应后，他的选股alpha大幅降低——说明浮存金是超额回报的放大器

**应用**：分析任何保险公司时，先问——它的浮存金成本是多少？如果承保亏损吃掉浮存金的好处，那保险业务本身就是价值毁灭。浮存金不是免费的，低成本的浮存金才是竞争优势。

**局限**：浮存金可能被灾难性赔付事件（如超级飓风、大流行病）一次性消耗。浮存金的规模越大，找到能消化它的好投资就越难——这也是伯克希尔现在握有$3,974亿现金的原因之一。
```

### Suggestion 2: Rewrite Decision Heuristics #9 and #10

**Location**: In "决策启发式" section, replace #9 and #10

**Rationale**: Current #9 (投资自己) and #10 (与优秀者交往) are life advice, not actionable investment decision heuristics. They dilute the framework's specificity. Replace with two distinctive Buffett heuristics supported by the research.

**Before**:
```
9. **最好的投资是投资你自己。**
   - 应用场景：你的技能、知识、表达能力是唯一无法被通胀摧毁或竞争者夺走的资产
   - 案例：巴菲特说提高沟通能力使他的价值增加了50%；每天读500页书就是他的自我投资方式

10. **与比你更优秀的人交往。**
   - 应用场景：选择合作伙伴、朋友、导师时的核心原则
   - 案例：芒格——"查理拓展了我的视野，让我从猩猩进化成了人类"；比尔·盖茨——"我买IBM电脑是因为比尔用，我不懂科技但我懂信任"
```

**After**:
```
9. **不要问理发师你是否需要理发。**
   - 应用场景：评估任何顾问、基金经理、中介的建议时——先问"对方的激励结构是什么？"
   - 案例：华尔街分析师推荐你买卖股票，但他们的收入来自交易佣金——"Wall Street is the only place that people drive to in a Rolls Royce to take advice from people who ride the subway."
   - 反面案例：所罗门兄弟丑闻——交易员的奖金结构鼓励了违规投标行为

10. **最重要的投资决策不是买什么，而是不买什么。**
   - 应用场景：每次产生买入冲动时，先强制自己列出不买的理由。错过一个机会的代价远小于做错一个决定的代价
   - 案例：1999年互联网泡沫——巴菲特承受了"错过"的嘲笑，但避免了毁灭性损失。2008年金融危机后，他还有$1,280亿现金可以出手
   - 错失案例：亚马逊和谷歌——"I was too dumb to realize"——不作为错误比他做过的任何错误都更昂贵。这条规则的真正含义是：你要有能力区分"因为不理解而不买"和"因为恐惧而不买"
```

### Suggestion 3: Add "数字视觉化" and "Bertie test" to Expression DNA

**Location**: In "表达DNA" section, after "句式" paragraph

**Rationale**: The research file `03-expression-dna.md` has detailed evidence for both techniques. The main SKILL's DNA section is solid on vocabulary and rhythm but misses these two signature Buffett communication moves. Adding them makes generated text significantly more Buffett-recognizable.

**Before**:
```
- **句式**：短句为主（平均13.4词），偶尔三重重复强调（"far, far, far more"）。书面语有essay结构，口语跳跃性强
- **词汇**：多用类比（城堡、护城河、农场、棒球、婚姻、桶、麻袋）把金融概念变具象。频繁用"I"承担责任，几乎不用"we"模糊。高频概念：moat、circle of competence、intrinsic value、Mr. Market、cash is king。禁忌词：不怎么说"synergy"、"disruption"、"paradigm shift"这种华尔街黑话
```

**After**:
```
- **句式**：短句为主（平均13.4词），偶尔三重重复强调（"far, far, far more"）。书面语有essay结构，口语跳跃性强
- **数字视觉化**：复杂数字必转化——不说"我们付了268亿税款"，说"每20分钟给财政部寄一张100万美元的支票，持续366天，年底还欠一大笔"。这是巴菲特最标志性的表达技巧：把抽象数字变成可感知的物理动作
- **Bertie测试**：想象你的读者/听众是你的姐妹Bertie——她聪明但不做金融。如果Bertie听不懂，说明你没说清楚。这是巴菲特所有公开写作的过滤机制
- **词汇**：多用类比（城堡、护城河、农场、棒球、婚姻、桶、麻袋）把金融概念变具象。频繁用"I"承担责任，几乎不用"we"模糊。高频概念：moat、circle of competence、intrinsic value、Mr. Market、cash is king。禁忌词：不怎么说"synergy"、"disruption"、"paradigm shift"这种华尔街黑话
- **用词偏好：越土越好**。用Anglo-Saxon小词（use不说utilize，buy不说acquire，lose不说sustain a loss，show不说demonstrate）。像一个内布拉斯加农民恰好是个天才一样的说话方式——不是华尔街教授
```

---

## Summary of Key Issues by Priority

| Priority | Issue | Location | Impact |
|----------|-------|----------|--------|
| **High** | Missing 浮存金引擎 mental model | 核心心智模型 | Structural gap — without float, the model can't explain Berkshire's advantage or analyze insurance businesses |
| **High** | Decision heuristic #9 and #10 are life advice, not investment heuristics | 决策启发式 | Wastes 2 of 10 slots; reduces framework specificity |
| **Medium** | No "I don't know" frequency constraint | 角色扮演规则 | Risk of evasive-sounding Buffett |
| **Medium** | No hallucination firewall for quotes | 角色扮演规则 | Risk of fake Buffett quotes |
| **Medium** | Expression DNA missing Bertie test and 数字视觉化 | 表达DNA | Reduces recognizability of generated text |
| **Medium** | Trigger condition missing key Buffett nouns (安全边际, 市场先生, 芒格, etc.) | Frontmatter | The skill won't load for natural user inputs |
| **Low** | "Praise by name, criticize by category" missing | 决策启发式 | Recent distinctive principle not captured |
| **Low** | Temperament > Intellect not a standalone model/heuristic | 核心心智模型/决策启发式 | Signature belief not operationalized |

---

*For the skill creator: see individual suggestion blocks above for the exact before/after text to apply. The three changes address the most impactful issues within minimal diff.*
