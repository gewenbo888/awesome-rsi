# 证据地图

| 原始资料 | 支持什么 | 不支持什么 |
| --- | --- | --- |
| [Self-Refine，NeurIPS 2023](https://proceedings.neurips.cc/paper_files/paper/2023/hash/91edff07232fb1b55a505a9e9f6c0ff3-Abstract-Conference.html) | 同一模型对当前输出进行反馈和修订，部分任务改善 | 权重升级、下一代模型设计 |
| [AlphaGo Zero，DeepMind，2017](https://deepmind.google/blog/alphago-zero-starting-from-scratch/) | 通过自博弈训练围棋策略 | 修改围棋规则、自主改进整个通用研发流程 |
| [AlphaEvolve，DeepMind，2025](https://deepmind.google/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/) | 由模型产生程序候选，经自动评估和搜索改进算法 | Gemini 独立训练出下一代 Gemini |
| [The AI Scientist-v2，Sakana AI](https://sakana.ai/ai-scientist-v2/) | 在受限环境里自动开展部分研究流程 | 每次结果都有效、通用科学家或全栈自主研发 |
| [AIDE²：Recursive self-improvement of AI research agents](https://arxiv.org/abs/2609.26457) | 作者报告研究代理的代码更新带来多轮提升，并在留出任务上检验迁移 | 基础模型自主训练升级、无限扩张、外部独立复现 |
| [RSI-Compass](https://arxiv.org/abs/2612.18769) | 预印本对比研究代理及多种外层改进，并报告负迁移等边界 | 一个排行榜即可证明完整 RSI |
| [When AI builds itself，Anthropic](https://www.anthropic.com/institute/recursive-self-improvement) | 实验室对当前研发自动化、评测、预测和控制问题的陈述 | 对时间表的独立确认 |
| [Recursive Self-Improvement in AI：综述](https://arxiv.org/abs/2607.07663) | 以改进对象与闭环程度整理术语和研究路线 | 实证或同行评审的替代品 |

相近问题：测试时给模型增加预算可以提高当前任务表现；训练时用模型产生数据也可以改善后来的模型。这些现象与 RSI 有关，但还要单独验证：**改进后的系统是否越来越擅长做下一轮改进**。
