[English](README.md) | [简体中文](README.zh-CN.md)

# 慢病诊疗路径建模与急性事件预测

[慢病风险建模竞赛论文（中文原稿）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-competition-paper-zh-CN.pdf) · [慢病风险建模竞赛论文（英文译版）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-competition-paper-en.pdf) · [DataFest 慢病诊疗路径论文（PDF）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-team07v-paper.pdf)

该团队项目在同一份脱敏纵向医疗数据上分两阶段推进。第一阶段识别“长期中断随访后急性回诊”的高风险路径；第二阶段把这一洞察转化为具有明确时间窗口的急诊或住院事件预测任务。

## 项目荣誉

- 2026 Spring ASA DataFest **Best Insight Award**。[DataFest Best Insight Award 获奖证书](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-best-insight-award-certificate.pdf)
- 2026 年（第十二届）全国大学生统计建模大赛 **北京赛区本科生组二等奖**。[统计建模竞赛北京赛区二等奖证书（中文原件）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-beijing-second-prize-certificate-zh-CN.pdf)

上述成果均为团队项目；参赛论文和官方证书保留完整的官方团队署名。

![DataFest 初始研究阶段的数据处理、序列编码与四类诊疗路径](figures/care-pathway-clustering-summary.png)

*DataFest 阶段把诊疗空档编码为可分析的路径事件，并识别急性不稳定人群。第二阶段进一步扩展数据整合，加入前瞻预测、时间验证、亚组检查与概率校准。*

## 第一阶段：诊疗路径分群

团队将就诊记录编码为常规、专科和急性医疗序列，并把超过 90 天的诊疗空档作为中断信号。K-means 与 PCA 得到四类路径，其中急性不稳定组占患者的 4.7%，该组中断后回诊有 59.2% 涉及急诊或住院。

180 天回顾性描述中，中断随访组急性事件率为 10.1%，稳定随访组为 1.0%。这一结果用于刻画历史路径，不等同于第二阶段的前瞻预测指标。

## 第二阶段：风险建模

| 设计要素 | 数值 |
|---|---:|
| 整合数据表 | 7 |
| 就诊记录 | 约 768 万 |
| 疾病路径 | 65,705 |
| 患者 | 52,851 |
| 观察窗口 | 路径第 1-30 天 |
| 预测窗口 | 路径第 31-90 天 |
| 测试集结局发生率 | 6.1% |

模型采用 LightGBM、时间验证、增量特征块、bootstrap、亚组分析、Platt 校准和特征解释。

| 评价指标 | 结果 |
|---|---:|
| PR-AUC | 0.187 |
| 发生率基线 | 0.061 |
| ROC-AUC | 0.752 |
| 最高风险十分位捕获率 | 33.7% |
| 校准后 Brier 分数 | 0.054 |
| 发生率基线 Brier 分数 | 0.058 |

模型 **PR-AUC 为 0.187，约为 0.061 发生率基线的 3.1 倍**；最高风险十分位捕获了 33.7% 的后续急性事件。

## 项目材料

- [DataFest 慢病诊疗路径演示文稿（PDF）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-team07v-slides.pdf)
- [DataFest Best Insight Award 获奖证书](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/datafest-best-insight-award-certificate.pdf)
- [统计建模竞赛北京赛区二等奖证书（中文原件）](https://haonan-li-source.github.io/lihaonan.github.io/assets/papers/statistical-modeling-beijing-second-prize-certificate-zh-CN.pdf)
- [竞赛数据概述与表结构](data/README.md)

仓库提供参赛论文、演示文稿、获奖证明、指标定义、汇总结果，以及七张竞赛数据表的结构化概述。

英文论文为官方中文参赛论文的完整翻译，便于国际审阅；研究设计、量化结果、局限、参考文献和团队归属均按原稿保留，不构成另行提交。中文 PDF 仍为正式参赛版本。

## 结论与决策意义

研究表明，慢病诊疗中的长期空档并不只是“没有记录的时间”：在本样本中，它识别出一小类中断后更容易以急诊或住院形式回流的患者。进一步的预测模型将 33.7% 的后续急性事件集中在最高风险十分位，并在校准上优于事件率基线。该结果适合用于主动触达和差异化随访的优先级排序，而不能替代临床判断；实际应用仍需外部验证。

## 个人职责

项目负责人兼首席数据分析师。我与团队共同完成数据整合、路径构建、特征设计、建模、验证、解释和展示；提交材料保留完整团队署名。

## 使用边界

本项目是基于脱敏竞赛数据的回顾性学生研究，不是临床决策系统。实际应用前仍需外部验证、治理审查和前瞻评估。

