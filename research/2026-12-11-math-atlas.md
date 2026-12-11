# 数学分支全景图：AI 解决了什么，影响到哪里

截至 2026-12-11

在 9 个分支、59 个代表性问题里，AI 解决并已获独立核实的有 **6** 个，Lean 机器验证通过、人类仍在审读的有 **20** 个，仅为声称、尚待核实的有 **15** 个。配套报告见同目录的 `2026-12-11-ai-math-progress.md`。

## 图例

| 颜色 | 等级 | 含义 | 数量 |
| --- | --- | --- | --- |
| 绿色 | A | AI 解决，已获独立核实 | 6 |
| 琥珀色 | B | AI 给出，Lean 已验证，人类审读中 | 20 |
| 白底橙色虚线 | C | AI 声称，待核实 | 15 |
| 紫色 | 形式化 | AI 把已有定理完整写进 Lean | 4 |
| 蓝色 | 人类 | 人类此前已解决 | 3 |
| 灰色 | 未解决 | 本次调研未见公开解决说法 | 11 |

全景图（思维导图）在 GitHub 上不显示状态颜色，请看节点后的等级字母；其余图都带颜色。

## 全景图：九大分支与它们的难题

```mermaid
mindmap
  root((数学))
    NT[数论]
      NTrh[黎曼猜想 · B]
      :::lean
      NTgrh[广义黎曼猜想 狄利克雷 L 函数 · B]
      :::lean
      NTqrh[准黎曼猜想 · A]
      :::ok
      NTz67[临界线上零点比例 67.2% · B]
      :::lean
      NTsiegel[Siegel 零点不存在 · C]
      :::claim
      NTbsd[BSD 猜想 · 未解决]
      :::open
      NTtwin[孪生素数猜想 · 未解决]
      :::open
      NTgold[哥德巴赫猜想 · 未解决]
      :::open
      NTabc[abc 猜想 · 未解决]
      :::open
      NTflt[费马大定理 · 形式化]
      :::formal
    CO[组合数学与离散几何]
      COunit[Erdős 单位距离猜想 推翻 · A]
      :::ok
      COerd9[9 个 Erdős 问题 · A]
      :::ok
      COoeis[44 个 OEIS 整数序列猜想 · A]
      :::ok
      COerd3[Erdős 146、180、183 · B]
      :::lean
      COhadw[Hadwiger 猜想 反例 · C]
      :::claim
      COhn[Hadwiger–Nelson 平面染色 · C]
      :::claim
      COcross[交叉数问题 · C]
      :::claim
      COsun[向日葵猜想 · 未解决]
      :::open
    AL[代数、代数几何、群论与算子代数]
      ALjac[雅可比猜想 三维反例 · A]
      :::ok
      ALhodge[Hodge 猜想 · 未解决]
      :::open
      ALsofic[非 sofic 群的存在 · B]
      :::lean
      ALconnes[Connes 刚性猜想 推翻 · B]
      :::lean
      ALmod[虚二次域上的模性 · C]
      :::claim
      ALlang[朗兰兹纲领 · 未解决]
      :::open
    AN[分析与偏微分方程]
      ANnsf[纳维–斯托克斯：带外力爆破 · B]
      :::lean
      ANnsu[纳维–斯托克斯：无外力爆破 · B]
      :::lean
      ANeuler[欧拉方程有限时间爆破 · B]
      :::lean
      ANkak3[Kakeya 猜想 三维 · 人类]
      :::human
      ANkakn[Kakeya、局部光滑化、Stein 限制猜想 全维 · C]
      :::claim
      ANpi[π 的无理性测度 · C]
      :::claim
    TC[理论计算机科学]
      TCpnp[P 与 NP 问题 · 未解决]
      :::open
      TCeth[指数时间假设 ETH 推翻 · B]
      :::lean
      TCugc[唯一博弈猜想 · B]
      :::lean
      TComega[矩阵乘法指数降到 9/4 · B]
      :::lean
      TCimul[整数乘法低于 n log n · C]
      :::claim
      TCcvp[格上最近向量问题的困难性 · B]
      :::lean
      TCperm[积和式的电路下界 · B]
      :::lean
      TCqpr[量子博弈的并行重复 · B]
      :::lean
    GT[几何与拓扑]
      GTpoin[庞加莱猜想 · 人类]
      :::human
      GTpoin4[光滑四维庞加莱猜想 · 未解决]
      :::open
      GThs[Hilbert–Smith 猜想 · C]
      :::claim
      GTlag[近 Lagrange 子流形猜想 反例 · C]
      :::claim
      GTtile[三维非周期单砖 · C]
      :::claim
      GTsph[高维球堆积密度上界 · B]
      :::lean
      GTehr[Ehrhart 体积猜想 · B]
      :::lean
    PR[概率、统计物理与优化]
      PRstat[统计物理相变的 16 个问题 · C]
      :::claim
      PRcrit[高维临界现象的严格理论 · 未解决]
      :::open
      PRminmax[极小极大优化的已知界 · A]
      :::ok
      PRquant[量化研究题刷新最好成绩 · C]
      :::claim
    LF[逻辑、基础与形式化]
      LFh10[有理数域上的希尔伯特第十问题 · C]
      :::claim
      LFfltl[费马大定理 Lean 全形式化 · 形式化]
      :::formal
      LFvino[维诺格拉多夫三素数定理形式化 · 形式化]
      :::formal
      LFrhl[黎曼猜想 Lean 证明精简 · 形式化]
      :::formal
      LFch[连续统假设 · 人类]
      :::human
    MP[数学物理]
      MPym[Yang–Mills 存在性 · B]
      :::lean
      MPgap[Yang–Mills 质量间隙 · 未解决]
      :::open
      MPqcd[四维 QCD 存在性 · C]
      :::claim
      MPhp[Hawking–Page 相变 弱耦合 · B]
      :::lean
      MPbh[三维引力最轻黑洞质量上界 · B]
      :::lean
```

从中心向外：数学 → 九个分支 → 各分支的代表性难题。每个难题后的字母是核实等级，颜色与图例一致。

## 数论

黎曼猜想有了被 Lean 社区背书的证明，但还没有人类可读的完整版本；准黎曼猜想已获专家普遍认可。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    NT(["数论"]):::branch
    NT_rh["<b>黎曼猜想</b><br/>B · Alpöge + Claude，Lean 社区背书"]:::lean
    NT --- NT_rh
    NT_grh["<b>广义黎曼猜想（狄利克雷 L 函数）</b><br/>B · 同一证明的推论"]:::lean
    NT --- NT_grh
    NT_qrh["<b>准黎曼猜想</b><br/>A · OpenAI，专家普遍认可"]:::ok
    NT --- NT_qrh
    NT_z67["<b>临界线上零点比例 67.2%</b><br/>B · Anthropic，外部专家审阅"]:::lean
    NT --- NT_z67
    NT_siegel["<b>Siegel 零点不存在</b><br/>C · OpenAI 批量手稿"]:::claim
    NT --- NT_siegel
    NT_bsd["<b>BSD 猜想</b><br/>未解决 · 部分结果 C：OpenAI 批量手稿"]:::open
    NT --- NT_bsd
    NT_twin["<b>孪生素数猜想</b><br/>未解决"]:::open
    NT --- NT_twin
    NT_gold["<b>哥德巴赫猜想</b><br/>未解决"]:::open
    NT --- NT_gold
    NT_abc["<b>abc 猜想</b><br/>未解决 · 望月证明仍有争议"]:::open
    NT --- NT_abc
    NT_flt["<b>费马大定理</b><br/>AI 形式化 · 1995 年人类证明，2026 年 Claude 完成 Lean 全形式化"]:::formal
    NT --- NT_flt
    F_crypto{{"密码学"}}:::field
    F_algo{{"算法与软件"}}:::field
    F_eco{{"数学研究生态与教育"}}:::field
    F_verify{{"软件与芯片形式化验证"}}:::field
    NT_rh -.-> F_crypto
    NT_rh -.-> F_algo
    NT_grh -.-> F_crypto
    NT_grh -.-> F_algo
    NT_qrh -.-> F_eco
    NT_z67 -.-> F_eco
    NT_siegel -.-> F_crypto
    NT_bsd -.-> F_eco
    NT_flt -.-> F_verify
```

## 组合数学与离散几何

AI 渗透最深、已核实结果最多的分支，Erdős 问题成了事实上的试金石。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    CO(["组合数学与离散几何"]):::branch
    CO_unit["<b>Erdős 单位距离猜想（推翻）</b><br/>A · OpenAI，Alon、Gowers 等核实"]:::ok
    CO --- CO_unit
    CO_erd9["<b>9 个 Erdős 问题</b><br/>A · DeepMind，Science 论文"]:::ok
    CO --- CO_erd9
    CO_oeis["<b>44 个 OEIS 整数序列猜想</b><br/>A · DeepMind，Science 论文"]:::ok
    CO --- CO_oeis
    CO_erd3["<b>Erdős 146、180、183</b><br/>B · OpenAI Astra"]:::lean
    CO --- CO_erd3
    CO_hadw["<b>Hadwiger 猜想（反例）</b><br/>C · OpenAI 批量手稿"]:::claim
    CO --- CO_hadw
    CO_hn["<b>Hadwiger–Nelson 平面染色</b><br/>C · OpenAI 批量手稿"]:::claim
    CO --- CO_hn
    CO_cross["<b>交叉数问题</b><br/>C · OpenAI 批量手稿"]:::claim
    CO --- CO_cross
    CO_sun["<b>向日葵猜想</b><br/>未解决"]:::open
    CO --- CO_sun
    F_eco{{"数学研究生态与教育"}}:::field
    F_algo{{"算法与软件"}}:::field
    CO_unit -.-> F_eco
    CO_erd9 -.-> F_eco
    CO_oeis -.-> F_eco
    CO_erd3 -.-> F_eco
    CO_hadw -.-> F_algo
    CO_cross -.-> F_algo
```

## 代数、代数几何、群论与算子代数

构造反例的能力最突出：雅可比猜想的三维反例已被多位数学家核实。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    AL(["代数、代数几何、群论与算子代数"]):::branch
    AL_jac["<b>雅可比猜想（三维反例）</b><br/>A · Alpöge + Claude Fable 5，二维仍未定"]:::ok
    AL --- AL_jac
    AL_hodge["<b>Hodge 猜想</b><br/>未解决 · CM 阿贝尔簇情形 C：OpenAI 批量手稿"]:::open
    AL --- AL_hodge
    AL_sofic["<b>非 sofic 群的存在</b><br/>B · OpenAI Astra，Gromov 1999 年问题"]:::lean
    AL --- AL_sofic
    AL_connes["<b>Connes 刚性猜想（推翻）</b><br/>B · OpenAI Astra"]:::lean
    AL --- AL_connes
    AL_mod["<b>虚二次域上的模性</b><br/>C · OpenAI 批量手稿"]:::claim
    AL --- AL_mod
    AL_lang["<b>朗兰兹纲领</b><br/>未解决 · 部分贡献 C：OpenAI 批量手稿"]:::open
    AL --- AL_lang
    F_eco{{"数学研究生态与教育"}}:::field
    F_quantum{{"量子计算与量子信息"}}:::field
    AL_jac -.-> F_eco
    AL_hodge -.-> F_eco
    AL_sofic -.-> F_quantum
    AL_connes -.-> F_quantum
    AL_lang -.-> F_eco
```

## 分析与偏微分方程

千禧年级别的说法集中在这里，纳维–斯托克斯还有优先权争议，审读周期可能以年计。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    AN(["分析与偏微分方程"]):::branch
    AN_nsf["<b>纳维–斯托克斯：带外力爆破</b><br/>B · OpenAI，Clay 称似乎已解决，有优先权争议"]:::lean
    AN --- AN_nsf
    AN_nsu["<b>纳维–斯托克斯：无外力爆破</b><br/>B · Buckmaster、Alpöge，Claude 与 Codex 辅助，仍有缺口"]:::lean
    AN --- AN_nsu
    AN_euler["<b>欧拉方程有限时间爆破</b><br/>B · OpenAI；Buckmaster 等另有可读证明"]:::lean
    AN --- AN_euler
    AN_kak3["<b>Kakeya 猜想（三维）</b><br/>人类已解决 · 王虹、Zahl，2025 年"]:::human
    AN --- AN_kak3
    AN_kakn["<b>Kakeya、局部光滑化、Stein 限制猜想（全维）</b><br/>C · OpenAI，有 Lean 证明，尚无专家公开确认"]:::claim
    AN --- AN_kakn
    AN_pi["<b>π 的无理性测度</b><br/>C · OpenAI 批量手稿"]:::claim
    AN --- AN_pi
    F_fluid{{"流体力学与工程仿真"}}:::field
    F_wave{{"调和分析、波动与成像"}}:::field
    AN_nsf -.-> F_fluid
    AN_nsu -.-> F_fluid
    AN_euler -.-> F_fluid
    AN_kak3 -.-> F_wave
    AN_kakn -.-> F_wave
```

## 理论计算机科学

对产业影响最直接：ETH 若真被推翻，数百篇以它为前提的结论要重审；格问题的困难性关系到后量子密码。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    TC(["理论计算机科学"]):::branch
    TC_pnp["<b>P 与 NP 问题</b><br/>未解决"]:::open
    TC --- TC_pnp
    TC_eth["<b>指数时间假设 ETH（推翻）</b><br/>B · OpenAI，Impagliazzo、Williams 等组织审查"]:::lean
    TC --- TC_eth
    TC_ugc["<b>唯一博弈猜想</b><br/>B · OpenAI 批量手稿，附 Lean"]:::lean
    TC --- TC_ugc
    TC_omega["<b>矩阵乘法指数降到 9/4</b><br/>B · OpenAI 批量手稿，附 Lean"]:::lean
    TC --- TC_omega
    TC_imul["<b>整数乘法低于 n log n</b><br/>C · OpenAI 批量手稿"]:::claim
    TC --- TC_imul
    TC_cvp["<b>格上最近向量问题的困难性</b><br/>B · OpenAI Astra"]:::lean
    TC --- TC_cvp
    TC_perm["<b>积和式的电路下界</b><br/>B · OpenAI Astra"]:::lean
    TC --- TC_perm
    TC_qpr["<b>量子博弈的并行重复</b><br/>B · OpenAI Astra"]:::lean
    TC --- TC_qpr
    F_crypto{{"密码学"}}:::field
    F_algo{{"算法与软件"}}:::field
    F_ml{{"AI 训练与优化"}}:::field
    F_quantum{{"量子计算与量子信息"}}:::field
    TC_pnp -.-> F_crypto
    TC_pnp -.-> F_algo
    TC_eth -.-> F_algo
    TC_eth -.-> F_crypto
    TC_ugc -.-> F_algo
    TC_omega -.-> F_algo
    TC_omega -.-> F_ml
    TC_imul -.-> F_algo
    TC_imul -.-> F_crypto
    TC_cvp -.-> F_crypto
    TC_perm -.-> F_algo
    TC_qpr -.-> F_quantum
```

## 几何与拓扑

声称多、核实少，是目前最不确定的分支。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    GT(["几何与拓扑"]):::branch
    GT_poin["<b>庞加莱猜想</b><br/>人类已解决 · Perelman，2003 年"]:::human
    GT --- GT_poin
    GT_poin4["<b>光滑四维庞加莱猜想</b><br/>未解决"]:::open
    GT --- GT_poin4
    GT_hs["<b>Hilbert–Smith 猜想</b><br/>C · OpenAI 批量手稿"]:::claim
    GT --- GT_hs
    GT_lag["<b>近 Lagrange 子流形猜想（反例）</b><br/>C · OpenAI 批量手稿"]:::claim
    GT --- GT_lag
    GT_tile["<b>三维非周期单砖</b><br/>C · OpenAI 批量手稿"]:::claim
    GT --- GT_tile
    GT_sph["<b>高维球堆积密度上界</b><br/>B · OpenAI Astra"]:::lean
    GT --- GT_sph
    GT_ehr["<b>Ehrhart 体积猜想</b><br/>B · OpenAI Astra"]:::lean
    GT --- GT_ehr
    F_eco{{"数学研究生态与教育"}}:::field
    F_phys{{"基础物理"}}:::field
    F_code{{"通信与编码"}}:::field
    GT_poin -.-> F_eco
    GT_lag -.-> F_phys
    GT_sph -.-> F_code
    GT_ehr -.-> F_code
```

## 概率、统计物理与优化

领域专家公开表示研究议程被打乱；DeepMind 的优化界已经同行评审发表。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    PR(["概率、统计物理与优化"]):::branch
    PR_stat["<b>统计物理相变的 16 个问题</b><br/>C · OpenAI 批量手稿，Duminil-Copin 的研究方向"]:::claim
    PR --- PR_stat
    PR_crit["<b>高维临界现象的严格理论</b><br/>未解决"]:::open
    PR --- PR_crit
    PR_minmax["<b>极小极大优化的已知界</b><br/>A · DeepMind，Science 论文"]:::ok
    PR --- PR_minmax
    PR_quant["<b>量化研究题刷新最好成绩</b><br/>C · Claude Fable 5.2，客户自述"]:::claim
    PR --- PR_quant
    F_phys{{"基础物理"}}:::field
    F_fin{{"金融与量化"}}:::field
    F_ml{{"AI 训练与优化"}}:::field
    PR_stat -.-> F_phys
    PR_stat -.-> F_fin
    PR_crit -.-> F_phys
    PR_minmax -.-> F_ml
    PR_quant -.-> F_fin
```

## 逻辑、基础与形式化

Lean 形式化从小众工具变成整个 AI 数学的信任层。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    LF(["逻辑、基础与形式化"]):::branch
    LF_h10["<b>有理数域上的希尔伯特第十问题</b><br/>C · OpenAI，否定答案，无 Lean"]:::claim
    LF --- LF_h10
    LF_fltl["<b>费马大定理 Lean 全形式化</b><br/>AI 形式化 · Anthropic，约 1300 万行；Fable 5.2 用 30 小时重做"]:::formal
    LF --- LF_fltl
    LF_vino["<b>维诺格拉多夫三素数定理形式化</b><br/>AI 形式化 · Anthropic，3 天"]:::formal
    LF --- LF_vino
    LF_rhl["<b>黎曼猜想 Lean 证明精简</b><br/>AI 形式化 · 1700 万行精简到约 7.6 万行"]:::formal
    LF --- LF_rhl
    LF_ch["<b>连续统假设</b><br/>人类已解决 · Gödel 与 Cohen：独立于 ZFC"]:::human
    LF --- LF_ch
    F_algo{{"算法与软件"}}:::field
    F_verify{{"软件与芯片形式化验证"}}:::field
    LF_h10 -.-> F_algo
    LF_fltl -.-> F_verify
    LF_vino -.-> F_verify
    LF_rhl -.-> F_verify
```

## 数学物理

Yang–Mills 存在性有了进展，但千禧年问题的关键部分质量间隙仍未解决。

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    MP(["数学物理"]):::branch
    MP_ym["<b>Yang–Mills 存在性</b><br/>B · OpenAI，Gross 团队核实，材料未公开"]:::lean
    MP --- MP_ym
    MP_gap["<b>Yang–Mills 质量间隙</b><br/>未解决 · 千禧年问题的关键部分"]:::open
    MP --- MP_gap
    MP_qcd["<b>四维 QCD 存在性</b><br/>C · OpenAI"]:::claim
    MP --- MP_qcd
    MP_hp["<b>Hawking–Page 相变（弱耦合）</b><br/>B · Claude Fable 5.2，物理学家核对"]:::lean
    MP --- MP_hp
    MP_bh["<b>三维引力最轻黑洞质量上界</b><br/>B · Claude Fable 5.2"]:::lean
    MP --- MP_bh
    F_phys{{"基础物理"}}:::field
    MP_ym -.-> F_phys
    MP_gap -.-> F_phys
    MP_qcd -.-> F_phys
    MP_hp -.-> F_phys
    MP_bh -.-> F_phys
```

## 影响网络：哪些分支的进展通向哪些领域

```mermaid
flowchart LR
    classDef ok fill:#1d7a46,stroke:#0f5530,color:#ffffff,stroke-width:1.5px
    classDef lean fill:#f2b705,stroke:#9c7400,color:#1b1400,stroke-width:1.5px
    classDef claim fill:#fff4ec,stroke:#d4541a,color:#8a2f08,stroke-width:1.5px,stroke-dasharray:6 3
    classDef human fill:#2a5caa,stroke:#173d7a,color:#ffffff,stroke-width:1.5px
    classDef formal fill:#6b4fb8,stroke:#46318a,color:#ffffff,stroke-width:1.5px
    classDef open fill:#ececec,stroke:#8a8a8a,color:#2b2b2b,stroke-width:1.5px
    classDef branch fill:#14213d,stroke:#14213d,color:#ffffff,font-weight:bold,stroke-width:2px
    classDef field fill:#ffffff,stroke:#14213d,color:#14213d,stroke-width:2px
    NT(["数论"]):::branch
    CO(["组合数学与离散几何"]):::branch
    AL(["代数、代数几何、群论与算子代数"]):::branch
    AN(["分析与偏微分方程"]):::branch
    TC(["理论计算机科学"]):::branch
    GT(["几何与拓扑"]):::branch
    PR(["概率、统计物理与优化"]):::branch
    LF(["逻辑、基础与形式化"]):::branch
    MP(["数学物理"]):::branch
    F_crypto{{"密码学"}}:::field
    F_algo{{"算法与软件"}}:::field
    F_code{{"通信与编码"}}:::field
    F_quantum{{"量子计算与量子信息"}}:::field
    F_phys{{"基础物理"}}:::field
    F_fluid{{"流体力学与工程仿真"}}:::field
    F_wave{{"调和分析、波动与成像"}}:::field
    F_fin{{"金融与量化"}}:::field
    F_verify{{"软件与芯片形式化验证"}}:::field
    F_ml{{"AI 训练与优化"}}:::field
    F_eco{{"数学研究生态与教育"}}:::field
    NT -- "黎曼与广义黎曼：确定性素性检验" --> F_crypto
    TC -- "格问题困难性：后量子密码的基础" --> F_crypto
    TC -- "ETH 被推翻：困难性假设要重审" --> F_crypto
    TC -- "ETH、矩阵与整数乘法、唯一博弈" --> F_algo
    LF -- "希尔伯特第十问题：判定性边界" --> F_algo
    CO -- "图论反例与交叉数" --> F_algo
    GT -- "球堆积与编码上界" --> F_code
    TC -- "量子博弈并行重复" --> F_quantum
    AL -- "非 sofic 群与 Connes 猜想" --> F_quantum
    MP -- "Yang–Mills、QCD、黑洞" --> F_phys
    PR -- "相变与临界现象" --> F_phys
    AN -- "纳维–斯托克斯与欧拉爆破" --> F_fluid
    AN -- "Kakeya 与限制猜想" --> F_wave
    PR -- "随机过程与量化研究" --> F_fin
    LF -- "大规模 Lean 形式化" --> F_verify
    PR -- "极小极大优化" --> F_ml
    TC -- "矩阵乘法指数" --> F_ml
    CO -- "Erdős 问题被成批解决" --> F_eco
    NT -- "黎曼猜想证明尚未被读懂" --> F_eco
```

左侧是数学分支，右侧是受影响的领域，连线上写着具体的问题。

## 2026 年大事记

```mermaid
timeline
    title 2026 年 AI 数学大事记
    2 月 : OpenAI 公布 First Proof 十道题的解答尝试
    5 月 : OpenAI 推翻 Erdős 单位距离猜想，外部专家核实
    6 月 : 莱顿宣言发布，国际数学联盟支持
    7 月 : Alpöge 与 Claude 给出雅可比猜想三维反例
    8 月 : OpenAI Astra 公布 10 项结果
         : Anthropic 把临界线零点比例提高到 67.2%
    9 月 : Anthropic 完成费马大定理 Lean 全形式化
         : OpenAI 宣称带外力纳维–斯托克斯爆破
         : 约 25 位菲尔兹奖得主联名发表警示信
    10 月 : OpenAI 在 GitHub 批量发布约 720 篇手稿
          : DeepMind AlphaProof Nexus 论文登上 Science
          : OpenAI 宣称推翻 ETH、证明全维 Kakeya 与 Yang–Mills 存在性
    11 月 : Claude Fable 5.2 用 30 小时重做费马大定理形式化
          : Alpöge 与 Claude 的黎曼猜想证明获 Lean 社区背书
          : Buckmaster 与 Alpöge 宣称无外力纳维–斯托克斯爆破
```

## 说明

核实等级依据截至 2026 年 12 月 11 日的公开报道与官方页面。“未解决”指本次调研范围内没有看到公开解决说法，并不排除 OpenAI 批量手稿中另有涉及。Lean 验证只保证形式化后的命题被正确证明，不保证该命题与原问题完全一致。影响连线是分析判断，例如黎曼猜想并不影响 RSA 的安全性。
