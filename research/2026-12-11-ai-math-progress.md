# AI 解数学难题进展与各数学分支现状调研

截至 2026-12-11

## 摘要

2026 年是 AI 从“解竞赛题”跨到“解研究级难题”的一年：已经有经独立专家核实的开放问题被 AI 解决，但最大的几项说法（黎曼猜想、纳维–斯托克斯、ETH 被推翻等）仍处在“机器验证通过、人类尚未读懂或尚未同行评审”的阶段。

- **OpenAI** 走“批量发布”路线：5 月推翻 Erdős 单位距离猜想（外部专家已核实）；8 月 Astra 模型给出 10 个结果；9 月宣称解决带外力的纳维–斯托克斯爆破问题；10 月 6 日在 GitHub 一次放出约 720 篇 AI 手稿（约 42% 有 Lean 形式化，随后撤回 3 篇、修订 14 篇）；10 月 26 日又宣称推翻指数时间假设（ETH）、证明全维度 Kakeya 猜想和 Yang–Mills 存在性。
- **Anthropic** 官方发布偏向“可验证”：8 月把临界线上零点比例下界从 41.6% 提到 67.2%（有 Lean 证明）；9 月用 Claude 多智能体完成费马大定理的完整 Lean 形式化（约 1300 万行），11 月 Claude Fable 5.2 用约 1000 个智能体 30 小时重做一遍；另有黑洞物理两个开放问题。黎曼猜想的证明是员工 Levent Alpöge 个人与 Claude 合作发布的，不是公司官方发布，Lean 社区已表示“完全确信”其正确，但还没有人类可读的完整证明。
- **其他参与者**：Google DeepMind 的 AlphaProof Nexus 解决 9 个 Erdős 问题和 44 个 OEIS 猜想，结果发表在《Science》，是目前同行评审最扎实的一组。
- **分支格局**：组合数学、数论、理论计算机科学受冲击最大；分析/偏微分方程出现了千禧年级别的说法但仍有争议；几何拓扑、概率的说法多但核实最少。
- **主要影响**：验证瓶颈从“找证明”转向“读懂和核对证明”，Lean 形式化成为信任基础；年轻学者的研究课题和职业路径受冲击；数学界通过莱顿宣言、菲尔兹奖得主联名信等推动新规范；以 ETH、格密码难度为代表的计算复杂性结论可能牵动密码学和算法产业。

本报告信息截至 2026 年 12 月 11 日，以官方页面和主要媒体报道为准；多数结果我无法独立核验数学内容，文中按“已独立核实 / 机器验证但未经人类审读 / 仅为声明”分级标注。

## OpenAI 的数学相关发布

OpenAI 今年的发布数量最多、声称最大，但官方自己把多数手稿称为“原始研究数据”，并声明不为未形式化的结果担保。所用模型都是未公开的内部模型，外界无法复现。

| 日期 | 发布内容 | 验证状态 |
| --- | --- | --- |
| 2026-10-26 | [与学术界合作的三项结果](https://openai.com/index/building-scientific-understanding-with-academic-communities/)：推翻指数时间假设（ETH）；证明全维度局部光滑化猜想，进而推出 Kakeya 与 Stein 限制猜想；四维 QCD 与纯 Yang–Mills 存在性（不含质量间隙） | ETH 与 Kakeya 有 Lean 证明并公开，交由 Impagliazzo、Paturi、Williams 等组织公开审查；物理部分由 David Gross 团队把关，材料暂未公开。均未见同行评审 |
| 2026-10-06 | [批量发布](https://openai.com/index/sharing-ai-progress-in-mathematics/)约 720 篇手稿到 [GitHub openai/math](https://github.com/openai/math)，覆盖代数、数论、理论计算机、逻辑、概率、拓扑；含准黎曼猜想、唯一博弈猜想、矩阵乘法指数 9/4、整数乘法低于 n log n 等 | 约 42% 有 Lean 形式化；一天内撤回 3 篇、修订 14 篇。准黎曼猜想（11/12 版本）获专家普遍认可（[Quanta](https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/)）；多数结果仍待审读 |
| 2026-09-08 | [纳维–斯托克斯千禧年问题](https://openai.com/index/navier-stokes-solution/)：光滑外力下三维流体在有限时间内爆破（Clay 表述 C、D）；另附无外力欧拉方程爆破 | 有 Lean 形式化；约 1 万个并行智能体、88 小时；与 Buckmaster、Alpöge 存在优先权争议；OpenAI 表示不申领千禧年奖 |
| 2026-08-01 | Astra 模型的 [10 项结果](https://github.com/openai/ten-proofs)：非 sofic 群构造、推翻 Connes 刚性猜想、Ehrhart 体积猜想、Erdős 问题 146/180/183、球堆积与编码上界、积和式电路下界、CVP 困难性等 | 全部附 Lean 4 证明；未经同行评审，Thomas Bloom 称之为“大新闻” |
| 2026-05-20 | [推翻 Erdős 单位距离猜想](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)（离散几何） | 已独立核实：Alon、Gowers、Shankar、Tsimerman、Bloom 撰写配套论文；Gowers 称之为“AI 数学的里程碑” |
| 2026-02-20 | [First Proof 挑战](https://openai.com/index/first-proof-submissions/)：10 道专家出的研究级题目 | 官方自评 5 题很可能正确、1 题确认错误，其余待审；官方承认不是严格对照评测 |

**GitHub 上的主要仓库**：[openai/math](https://github.com/openai/math)（721 篇手稿、373 个主题、`lean/` 形式化库、10 份推理摘要）和 [openai/ten-proofs](https://github.com/openai/ten-proofs)（Astra 10 项结果的 Lean 证明）。

**配套动作**：9 月组建由普林斯顿高等研究院托管的数学与 AI 顾问组；向西蒙斯基金会捐 500 万美元，资助数学家审读 AI 结果。

**基准测试**：FrontierMath 由 OpenAI 出资建设，OpenAI 可独家看到部分题目（[Epoch AI 说明](https://epoch.ai/benchmarks/frontiermath)）。我没能从 Epoch 页面读到最新排行榜数字，因此本报告不引用 FrontierMath 分数。

## Anthropic 的数学相关发布

Anthropic 官方发布的数量少，但每项都附 Lean 证明和对照工具检查；轰动最大的黎曼猜想证明来自员工个人，而不是公司官方渠道。

| 日期 | 发布内容 | 验证状态 |
| --- | --- | --- |
| 2026-11-20 | Levent Alpöge（Anthropic 数学家）与 Claude 合作的**黎曼猜想及狄利克雷 L 函数的广义黎曼猜想**证明，以 Lean 代码形式发布在个人网站，非公司官方发布 | Lean FRO 与 Mathlib Initiative 于 11 月 21 日表示“完全确信”其正确；Andrew Sutherland 核对了 5 个核心定理；原版约 1700 万行，Luke Sernau 已精简到约 7.6 万行。尚无人类可读的完整证明；Clay 研究所未颁奖。一份独立审计把现状概括为“被 Lean 内核接受，但尚未被理解”（[arXiv 审计](https://arxiv.org/pdf/2611.37492)） |
| 2026-11-20 | Buckmaster（纽约大学）与 Alpöge 宣称**无外力**纳维–斯托克斯方程也会有限时间爆破，用 Claude 和 Codex 辅助 | 附约 60 万行 Lean；陶哲轩认为整体策略清楚，但证明仍需打磨，数值证书尚未公开（[TNW](https://thenextweb.com/news/navier-stokes-blow-up-without-force-buckmaster-alpoge)） |
| 2026-11-17 | [Claude Fable 5.2 解决黑洞物理两个开放问题](https://www.anthropic.com/research/claude-black-hole-physics)（Hawking–Page 相变、三维引力模自举上界） | 多智能体交叉复算，Lean 验证，物理学家逐条核对；属理论物理 |
| 2026-11-09 | [Claude Fable 5.2 发布](https://www.anthropic.com/claude-fable-and-mythos-5-2)：约 1000 个智能体 30 小时完成费马大定理形式化，证明比前一版短 7 倍 | 官方数据；同配置下 Opus 5.5 只完成约 27% |
| 2026-09-04 | [费马大定理完整 Lean 形式化](https://www.anthropic.com/research/formalizing-fermats-last-theorem)：内部研究模型（与 Fable 5.1 相当）多智能体约 11 天，约 1300 万行，代码在 [anthropics/fermats-last-theorem](https://github.com/anthropics/fermats-last-theorem) | Lean 检查通过，只用三条标准公理；对照工具确认定理陈述与 Mathlib 一致；Kevin Buzzard 评为“非凡的自动形式化成就” |
| 2026-08-10 | [黎曼 zeta 函数零点比例下界从 41.6% 提到 67.2%](https://www.anthropic.com/research/riemann-zeta)，Lean 代码在 [anthropics/zeta-23-lean](https://github.com/anthropics/zeta-23-lean) | Lean 证明通过对照工具；Conrey、Goldston 两位外部专家短时间审阅；官方明确说“不认为这些技巧能证明黎曼猜想” |
| 2026-07-20 | Alpöge 用 Claude Fable 5 找到**雅可比猜想**的三维反例（问题由 Akhil Mathew 提出） | 多位独立数学家已核实（[Smithsonian](https://www.smithsonianmag.com/smart-news/ai-disproves-a-decades-old-mathematical-idea-the-biggest-conjecture-that-the-tech-has-played-a-role-in-yet-180989189/)）；二维情形仍未定 |

**几点需要注意**：

- 黎曼猜想证明的模型版本未公开，《华尔街日报》报道称 Claude 并非自主完成，而是在 Alpöge 引导下工作。Anthropic 官方没有就这项证明发表声明。
- 费马大定理形式化证明的是一个早已被人类证明的定理，价值在于展示 AI 能把整套现代数论机器搬进 Lean，为“用形式化验证 AI 数学”铺路。
- 我没能读到 Anthropic GitHub 组织页面的完整仓库列表（抓取服务限流），上表两个仓库来自官方文章里的链接。

## 其他主要参与者与数学界的反应

Google DeepMind 的成果规模较小，但走完了同行评审；数学界整体在接受 AI 能力的同时，强烈要求“人类理解”和新的发表规范。

- **Google DeepMind**：[AlphaProof Nexus](https://the-decoder.com/google-deepminds-alphaproof-nexus-solved-dozens-of-open-math-problems-and-actually-got-peer-reviewed/)（基于 Gemini 3.1 Pro，在 Lean 中反复起草和修改证明）在 353 个开放 Erdős 问题中解决 9 个，其中 2 个悬而未决 56 年；另证明 44 个 OEIS 整数序列猜想，以及一个代数几何问题和一个极小极大优化界。结果 2026 年 10 月发表于《Science》。
- **Lean 社区（Lean FRO、Mathlib）**：从工具提供者变成事实上的“认证机构”，为黎曼猜想证明背书，并在主导把 1700 万行代码精简成可读版本。
- **Clay 数学研究所**：所长 Martin Bridson 坚持千禧年奖需经同行评审发表并接受至少两年审视；关于纳维–斯托克斯，研究所表示问题“似乎已被解决”（[维基百科汇总](https://en.wikipedia.org/wiki/Millennium_Prize_Problems)）。
- **规范与抗议**：
  - 6 月，16 位学者起草、国际数学联盟（IMU）支持的[莱顿宣言](https://www.universiteitleiden.nl/en/news/2026/06/leiden-declaration-warns-ai-is-challenging-the-core-values-of-mathematics)，提出五大风险：难以发现错误的 AI 证明、署名与版权、对昂贵私有模型的依赖、媒体夸大、研究自主性丧失；主张 AI 是工具不是作者。
  - 9 月，约 25 位菲尔兹奖得主（不同报道为 25 至 28 位，含陶哲轩）联名发表“AI 与数学的严重错位”，反对把未解问题当作 AI 公司的基准测试。Gowers 没有签名。
  - 菲尔兹奖得主 Hugo Duminil-Copin 表示，OpenAI 的批量发布解决了他多年研究的 16 个问题，“毁灭了我的研究领域”（[IBTimes](https://www.ibtimes.co.uk/openai-ai-generated-proofs-mathematicians-backlash-1825190)）。“人类数学协会”呼吁抵制。
- **代表性观点**：陶哲轩区分“数学 1.0 / 2.0”，主张 AI 必须服务于人类理解；Sarnak 在人类读懂之前不愿称之为“定理”，并改造课程专门研读准黎曼猜想证明；Maynard 称黎曼猜想证明若成立是“历史性里程碑”。

## 各数学分支现状与 AI 进展

按“核实程度”看，组合数学和数论走得最远，几何拓扑和概率论的说法最多却最少被核实。核实等级：A = 独立专家或同行评审已确认；B = Lean 机器验证通过，但人类尚未完整审读或尚未发表；C = 仅为声明或刚开始审查。

| 分支 | 2026 年代表性 AI 结果 | 核实等级 | 现状判断 |
| --- | --- | --- | --- |
| 数论 | 黎曼猜想及狄利克雷 L 函数广义黎曼猜想（Alpöge + Claude）；准黎曼猜想，零点限制在 1/12 至 11/12 之间（OpenAI）；临界线上零点比例 67.2%（Anthropic）；BSD 猜想、Siegel 零点等部分结果（OpenAI 批量） | 准黎曼 A（专家普遍认可）；黎曼 B；67.2% B（有外部专家审阅）；其余 C | 解析数论的核心问题出现突破性说法，正在被消化；Sawin 等认为方法本身未必让人类更接近“懂”黎曼猜想 |
| 组合数学与离散几何 | Erdős 单位距离猜想被推翻（OpenAI）；9 个 Erdős 问题和 44 个 OEIS 猜想（DeepMind）；Erdős 146/180/183（Astra）；Hadwiger 猜想反例（OpenAI 批量） | 单位距离 A；DeepMind A；Astra B；Hadwiger C | AI 渗透最深的分支，Erdős 问题已成事实上的 AI 试金石 |
| 代数、代数几何、群论与算子代数 | 雅可比猜想三维反例（Alpöge + Claude Fable 5）；非 sofic 群、推翻 Connes 刚性猜想（Astra）；CM 型阿贝尔簇的 Hodge 猜想（OpenAI 批量）；费马大定理完整形式化（Anthropic） | 雅可比 A；费马形式化 A（定理本身早已成立）；Astra B；Hodge C | 构造反例的能力尤其突出；朗兰兹纲领层面的说法仍待审读 |
| 分析与偏微分方程 | 带外力纳维–斯托克斯爆破（OpenAI）；无外力纳维–斯托克斯与欧拉方程爆破（Buckmaster–Alpöge）；全维度局部光滑化 → Kakeya、Stein 限制猜想（OpenAI） | 纳维–斯托克斯 B（Clay 称“似乎已解决”，有优先权争议）；无外力 B，仍有缺口；Kakeya C | 千禧年级别说法集中出现，审读周期可能以年计 |
| 理论计算机科学 | 推翻 ETH；唯一博弈猜想；矩阵乘法指数 9/4；整数乘法低于 n log n；积和式电路下界；格上 CVP 多项式因子困难性 | ETH 与唯一博弈、矩阵乘法为 B；其余多为 B 或 C | 若 ETH 被推翻属实，数百篇以 ETH 为前提的条件下界需要重审 |
| 几何与拓扑 | Hilbert–Smith 猜想、近 Lagrange 子流形反例、三维非周期单砖（均为 OpenAI 批量）；高维球堆积上界（Astra） | 多为 C；球堆积 B | 声明多、独立核实少，是目前最不确定的分支 |
| 概率与统计物理 | OpenAI 批量中有 Duminil-Copin 研究多年的 16 个问题的解答 | C（具体正确性未见系统报道） | 领域专家公开表示研究议程被整体打乱 |
| 逻辑、基础与形式化 | 有理数域上希尔伯特第十问题的否定答案（OpenAI，无 Lean）；Lean 生态：费马 1300 万行、黎曼原版 1700 万行精简到 7.6 万行；对照工具 comparator 成为标准环节 | 希尔伯特十 C；形式化工程 A | 形式化从小众工具变成整个 AI 数学的“信任层” |
| 数学物理 | 纯 Yang–Mills 与四维 QCD 存在性（OpenAI，不含质量间隙）；黑洞物理两个开放问题（Anthropic） | Yang–Mills：维基百科称 Gross 团队已核实存在性部分，但材料未公开，记为 B；黑洞 B | 千禧年 Yang–Mills 问题的关键部分（质量间隙）仍未解决 |

优化与应用数学方面，DeepMind 改进了极小极大优化的一个已知界，Anthropic 发布会提到 Fable 5.2 在 Jump Trading 的 4 道量化研究题中 3 道刷新最好成绩；这些多为客户或公司自述，未见独立评测。

## 各分支进展的影响

以下是我基于上述来源的分析判断，不是来源原话；每条都以“结果最终成立”为前提，成立与否请对照上一节的核实等级。

### 分支层面

- **数论**：数以百计以“假设广义黎曼猜想成立”为前提的定理会变成无条件定理，例如素数在短区间、算术级数中的分布估计，以及确定性的 Miller 素性检验。准黎曼猜想单独成立就已能推出黎曼猜想的大部分推论（Radziwiłł 语）。对密码学的直接影响有限：RSA 等方案的安全性并不依赖黎曼猜想。
- **组合数学与离散几何**：Erdős 型问题会继续被 AI 成批清理，这类“短陈述、可形式化”的问题最先失去作为博士课题的价值。研究重心可能转向提出好问题、建立新理论框架。
- **代数与代数几何**：雅可比猜想被推翻会改写多项式自同构领域几十年的研究方向；构造反例的能力意味着很多“看起来对”的猜想需要重新审视。算子代数中 Connes 刚性猜想被推翻，会影响冯·诺依曼代数分类的整体图景。
- **分析与偏微分方程**：纳维–斯托克斯可以爆破，意味着方程本身在极端情形下不足以描述真实流体，湍流理论和数值模拟需要重新思考“奇点”附近的建模。但工程上常用的计算流体力学不会因此立刻改变。Kakeya 与限制猜想若在全维度成立，会给调和分析和色散型方程提供一整套新工具。
- **理论计算机科学**：这是对产业影响最直接的分支。ETH 被推翻意味着 3-SAT 等问题存在亚指数时间算法，大量基于 ETH 的“细粒度复杂性”下界需要重审，并可能引出更快的实用算法（OpenAI 也承认这需要大量后续工作）；它并不推出 P = NP。格上 CVP 的困难性结果若成立，会给格密码（后量子密码的主力）提供更强的理论依据。矩阵乘法指数降到 9/4 是理论突破，但这类算法通常常数太大，短期内不会改变实际计算。
- **几何与拓扑**：目前核实最少，影响也最不确定；若 Hilbert–Smith 等结果成立，会改写变换群和低维拓扑的若干基础问题。
- **概率与统计物理**：领域专家已公开表示研究议程被打乱；短期影响主要在学术生态，而不是应用。
- **逻辑与形式化**：Lean 和 Mathlib 已从工具变成“认证机构”。未来的数学成果可能默认要求附形式化证明，形式化工程师会成为新的职业方向，验证器本身的可靠性和“定理陈述是否与原问题一致”会成为新的关注点。
- **数学物理**：Yang–Mills 与 QCD 存在性若成立，量子场论第一次在四维有了严格数学基础，但对粒子物理实验预测没有直接影响；质量间隙问题仍是关键缺口。

### 跨分支层面

1. **瓶颈转移**：找证明变便宜了，读懂、核对和解释证明变成稀缺资源。OpenAI 手稿单篇可达数百页，黎曼猜想原始 Lean 代码 1700 万行，人类审读周期以月甚至年计。
2. **职业与人才**：围绕某个开放问题做博士或博士后课题的年轻学者首当其冲；Gowers 担心人才培养管道被削弱。
3. **发表与署名规范**：莱顿宣言、IAS 顾问组、西蒙斯基金会资助等正在形成“AI 是工具、人类负全责、须披露提示词与方法”的新规范；Clay 研究所坚持人类发表与两年审视期。
4. **权力集中**：最强的数学模型都未公开，学界只能依赖少数公司，这是莱顿宣言和菲尔兹奖得主联名信最核心的担忧之一。
5. **教育**：竞赛和习题层面早已被 AI 覆盖，教学重点可能转向理解、提问、形式化和审读 AI 证明的能力。
6. **产业**：受益最直接的是算法与复杂性相关的软件、密码学评估，以及量化研究；形式化验证工具链也可能外溢到芯片和软件验证。

## 哪些已核实，哪些我没能核实

下面区分的是“外界核实到哪一步”，我本人无法独立检验这些证明的数学内容。

- **已有独立专家或同行评审确认**：Erdős 单位距离猜想被推翻（OpenAI，5 月）；AlphaProof Nexus 的 9 个 Erdős 问题与 44 个 OEIS 猜想（DeepMind，《Science》）；雅可比猜想三维反例（Alpöge + Claude）；费马大定理 Lean 形式化（Anthropic，Buzzard 审阅）；准黎曼猜想 11/12 版本（专家普遍认可，但 Sarnak 等仍要求完整人类审读）。
- **机器验证通过、人类尚未完整审读**：黎曼猜想证明（Lean 社区背书，无人类可读完整证明）；Astra 10 项结果；ETH 推翻；唯一博弈猜想；带外力纳维–斯托克斯；Yang–Mills 存在性（材料未公开）。
- **仅为声明或刚开始审查**：OpenAI 批量手稿中无 Lean 证明的部分（约 58%），如有理数域上希尔伯特第十问题、Hilbert–Smith 猜想、Hadwiger 反例；全维度 Kakeya 尚无专家公开确认。

**来源之间的出入**：

- OpenAI 批量发布的数量有 721、722 篇和 372、373、377 个主题等不同说法；本报告用 GitHub README 的 721 篇、373 个主题。
- 联名信的菲尔兹奖得主人数，报道有 25 和 28 两种说法。
- The Register 报道 Clay 研究所已把黎曼猜想标为“活跃”状态，维基百科没有这一记载，我无法确认。
- 《Nature》《Science》《科学美国人》、CNN 关于黎曼猜想的报道我无法打开，相关信息来自 IBM、The Register、维基百科等转述。

**Lean 验证的局限**：Lean 只保证“形式化陈述被正确证明”，不保证这个陈述就是原问题；OpenAI 部分形式化被指证明的是比论文更弱的结论，黎曼猜想证明中也有一个恒真中间谓词引发争论（审计认为不影响结论）。

## 来源

**OpenAI 官方与 GitHub**

- [Sharing AI progress in mathematics](https://openai.com/index/sharing-ai-progress-in-mathematics/)（2026-10-06）
- [GitHub openai/math](https://github.com/openai/math)
- [GitHub openai/ten-proofs](https://github.com/openai/ten-proofs)
- [On the Navier–Stokes Millennium Prize Problem](https://openai.com/index/navier-stokes-solution/)（2026-09-08）
- [Working with academic communities to build scientific understanding](https://openai.com/index/building-scientific-understanding-with-academic-communities/)（2026-10-26）
- [An OpenAI model has disproved a central conjecture in discrete geometry](https://openai.com/index/model-disproves-discrete-geometry-conjecture/)（2026-05-20）
- [Our First Proof submissions](https://openai.com/index/first-proof-submissions/)（2026-02-20）

**Anthropic 官方与 GitHub**

- [Formalizing Fermat's Last Theorem](https://www.anthropic.com/research/formalizing-fermats-last-theorem)（2026-09-04）
- [Claude 改进黎曼 zeta 零点比例下界](https://www.anthropic.com/research/riemann-zeta)（2026-08-10）
- [Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)（2026-11-09）
- [Claude Fable 5.2 solves two open problems in the physics of black holes](https://www.anthropic.com/research/claude-black-hole-physics)（2026-11-17）

**其他报道与资料**

- [维基百科：OpenAI bulk release of mathematical papers](https://en.wikipedia.org/wiki/OpenAI_bulk_release_of_mathematical_papers)
- [维基百科：Alpöge's proof of the Riemann hypothesis](https://en.wikipedia.org/wiki/Alp%C3%B6ge%27s_proof_of_the_Riemann_hypothesis)
- [维基百科：Millennium Prize Problems](https://en.wikipedia.org/wiki/Millennium_Prize_Problems)
- [Quanta：AI Proved the Quasi-Riemann Hypothesis](https://www.quantamagazine.org/ai-proved-the-quasi-riemann-hypothesis-what-happens-now-20261019/)
- [The Register：黎曼猜想证明报道](https://www.theregister.com/ai-and-ml/2026/11/24/anthropic-says-claude-solved-an-age-old-math-problem-but-the-written-proof-is-250000-pages-of-slop/5311775)
- [IBM Think：黎曼猜想证明报道](https://www.ibm.com/think/news/anthropic-claude-riemann-hypothesis-math-proof)
- [arXiv：Alpöge Lean 存档独立审计](https://arxiv.org/pdf/2611.37492)
- [TNW：无外力纳维–斯托克斯爆破](https://thenextweb.com/news/navier-stokes-blow-up-without-force-buckmaster-alpoge)
- [SiliconANGLE：Astra 10 项结果](https://siliconangle.com/2026/08/02/openais-astra-solves-10-long-open-math-problems-publishes-proofs/)
- [Let's Data Science：Yang–Mills 与 ETH](https://letsdatascience.com/news/openai-claims-proofs-of-yang-mills-existence-and-eth-refutat-3ded6200)
- [36Kr：Kakeya 全维度说法](https://eu.36kr.com/en/p/4043601956033414)
- [The Decoder：AlphaProof Nexus](https://the-decoder.com/google-deepminds-alphaproof-nexus-solved-dozens-of-open-math-problems-and-actually-got-peer-reviewed/)
- [Smithsonian：雅可比猜想反例](https://www.smithsonianmag.com/smart-news/ai-disproves-a-decades-old-mathematical-idea-the-biggest-conjecture-that-the-tech-has-played-a-role-in-yet-180989189/)
- [IBTimes：Duminil-Copin 与数学界反应](https://www.ibtimes.co.uk/openai-ai-generated-proofs-mathematicians-backlash-1825190)
- [莱顿大学：莱顿宣言](https://www.universiteitleiden.nl/en/news/2026/06/leiden-declaration-warns-ai-is-challenging-the-core-values-of-mathematics)
- [Epoch AI：FrontierMath 说明](https://epoch.ai/benchmarks/frontiermath)
