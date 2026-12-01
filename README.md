# Research Project Analysis

标准单元、电路、三维集成、EDA 算法与 AI 研究选题报告。报告均为中文，区分已有工作、分析判断和待验证方案。

## 研究领域

- [LLM4EDA](llm4eda/)
- [标准单元](standard-cell/)
- [物理设计与三维集成](physical-design/)
- [版图表示学习](layout-representation-learning/)
- [电路表示学习](circuit-representation-learning/)
- [EDA 算法](eda-algorithms/)
- [数据挖掘](data-mining/)

## 报告索引

| 报告 | 日期 | 内容 |
| --- | --- | --- |
| [LLM 辅助标准单元研究：方向比较、已有工作与研究方案](llm4eda/LLM_Standard_Cell_Research_Survey_and_Proposals_20261020.md) | 2026-10-20 | 比较拓扑、尺寸、版图生成、物理验证、库表征、PPA 预测与库扩展，给出优先方向和实验建议 |
| [LLM 轨迹分析、自演进与递归自改进：标准单元研究中的机会、边界与实验方案](llm4eda/LLM_Trajectory_RSI_Self_Evolution_Standard_Cells_20261021.md) | 2026-10-21 | 分析轨迹重放、失败归因、经验与技能积累、程序演化及 RSI，给出强基线、评价协议和实施路线 |
| [图大模型与图基础模型：技术进展、电路应用和研究方案](circuit-representation-learning/Graph_Foundation_Models_Circuit_EDA_Survey_and_Proposals_20261021.md) | 2026-10-21 | 梳理通用图模型与电路预训练，比较代码及权重可用性，分析功能与性能表示的差别，提出晶体管预训练、网表与版图对齐、少样本适配及严格迁移评测方案 |
| [数据挖掘研究热点与 EDA 机会：趋势证据、方向比较和可执行选题](data-mining/Data_Mining_Trends_EDA_Research_Opportunities_20261021.md) | 2026-10-21 | 对照近期会议与代表工作，比较十二类研究路线及 EDA 适用性，深入设计数据获取、少样本适配、工具轨迹和多模态研究，明确已有工作、基线、数据缺口和停止条件 |
| [3D IC 研究综述：基本概念、开源工具、代表论文与研究机会](physical-design/Three_Dimensional_IC_Survey_Open_Tools_and_Research_Opportunities_20261021.md) | 2026-10-21 | 区分不同三维集成技术，核对 OpenROAD 生态与其他开放流程，梳理架构、物理设计、热与供电、测试和制造等研究，分析学习方法先例并给出候选筛选、热时序和流程诊断方案 |
| [电路表示学习一定要用 GNN 吗？替代路线、真实局限与值得做的研究](circuit-representation-learning/Beyond_Message_Passing_Circuit_Representation_Learning_Survey_20261021.md) | 2026-10-21 | 区分图表示与消息传递，比较 Transformer、序列、路径、物理计算及几何建模，结合历史消融分析局部寄生、设计修改响应与表示评测，给出公平对照和停止条件 |
| [先进工艺标准单元：小于 7 nm、GAA、CFET 的库开发、表征与优化](standard-cell/Advanced_Node_Standard_Cell_Libraries_GAA_CFET_Survey_20261021.md) | 2026-10-21 | 梳理先进单元库、低轨高布局、上下层器件与背面互连、库选型及表征，区分工业工艺与预测 PDK，核查公开资源并提出可执行研究方向 |
| [传统 EDA 算法做到头了吗？非 AI 路线的研究空间与选题建议](eda-algorithms/Traditional_EDA_Algorithms_Research_Space_Beyond_AI_20261021.md) | 2026-10-21 | 结合近期综合、单元生成、物理设计、时序、仿真、划分与制造研究，区分成熟问题和新约束，分析非学习方法的机会、强基线及停止条件，提出增量生成、表征复用和库选择方案 |
| [没有晶圆厂 PDK 和企业合作，怎样做可信的新工艺标准单元研究？](standard-cell/Advanced_Process_Research_Without_Foundry_PDK_Sources_Validation_and_Strategy_20261021.md) | 2026-10-21 | 核查 GT3、GT2N、PKP 与 NanoIC 的资源和申请入口，给出工艺学习路径、规则核对表、分层验证、条件分析、合作方式与选题建议，区分研究平台有效性和工业可制造性 |
| [低算力 EDA 与自动算法研究：选题筛选、已有工作和远程预实验](eda-algorithms/Low_Compute_EDA_AutoResearch_Survey_and_Pilots_20261022.md) | 2026-10-23 第五轮 | 第 17 节纠正诊断补池的工程速度假象并停止该线；新增真实 SQL 反例审查和动态图覆盖维护，推进至自动压缩与按需补全原型；保留强控制、开发集正反结果、WordNet 失败及原创性边界 |
| [晶体管网络精确综合：完整研究记录与恢复探索](standard-cell/Exact_Transistor_Synthesis_Research_Record_20261023.md) | 2026-10-23 | 记录共享cofactor结构、MiniTNtk/L2L强对照、完整NP类回归及四至六输入实验；含两个真实开发函数的最优12边证据、六输入14边下界、编码负结果与尚未成立的创新点 |
| [Agentic Physical Design：从芯片级到标准单元级](llm4eda/Agentic_Physical_Design_Chip_to_Standard_Cell_Survey_and_Research_Opportunities_20261106.md) | 2026-11-06 | 核查流程调优、宏单元布局、代码演化及标准单元直接先例；区分发表状态、公开材料和验证终点，分析失败诊断、受限恢复与经验复用，给出强基线、消融、预算和停止条件 |
| [通用三维版图基础学习模型](layout-representation-learning/三维版图基础学习模型_4AR_20261201.md) | 2026-12-01 | 分析多材料三维版图的表示、预训练与评测，并提供 72 项实验的 YAML 规格。 [YAML](layout-representation-learning/三维版图基础学习模型_4AR_20261201.yaml) |

第一份讨论选哪个环节；第二份讨论如何从执行经验中持续改进；第三份讨论图表示与预训练能迁移什么；第四份从更广的数据挖掘进展出发，区分热门方向与适合 EDA 的可执行研究问题；第五份介绍三维集成领域，区分开放工具的能力与边界；第六份讨论是否需要替代传统 GNN，以及电路表示应保留的信息、计算方式和值得验证的新方向；第七份聚焦先进工艺和新器件带来的标准单元库问题及开放研究条件；第八份分析不依赖训练模型的 EDA 研究空间，给出近期证据和适合现有标准单元工作基础的选题方案；第九份回答缺少工艺背景与企业资源时，如何取得可信资料、识别关键缺口并开展可验证的新工艺研究。

前九份报告主要包含一手资料链接、研究方案和已有实验分析；第十份还记录本轮新完成的受限算法对照实验，明确区分开发摸底、既有结果与尚未执行的方案，不预设新颖性或正面结果。文中原项目的内部记录路径用于说明证据来源；本仓库不附带这些原始记录、第三方源码、PDK、商业工具或数据集。

新增的晶体管综合记录保留了这条独立研究线的实验细节、暂停归档与恢复后的强对照；它不替代前述选题综述，也不把小规模验证视为完整论文成果。

2026-11-06 新增的 Agentic Physical Design 报告聚焦芯片级方法向标准单元级迁移，补充 TOPCELL、GenLeaf、LibPilot、AutoDRI 等直接或相邻先例；文中研究方案尚未运行，不把工具封装或多 Agent 分工本身视为原创贡献。
