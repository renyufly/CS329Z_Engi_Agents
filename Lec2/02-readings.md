# Lec2 三篇指定阅读

[返回 Lec2](README.md) · [课堂讲义](01-llms-for-builders.md) · [书面例题与学习记录](03-learning-log.md)

前两篇说明模型怎样处理前缀以及计算量如何变化，第三篇把这些约束落到多轮 Agent 的输入设计。 [Stanford 官方阅读列表](https://cs329z.stanford.edu/index.html#schedule)

## 1. Vaswani 等（2017）｜Attention Is All You Need

先看 §3.1 的结构图，再读 §3.2 的缩放点积与多头注意力、§3.5 的位置编码和 §4 的复杂度比较。 [原文](https://arxiv.org/html/1706.03762)

- **问题。** 如何让序列模型并行处理已知位置，并缩短远距离位置之间传递信息的路径？
- **做法。** 用注意力完成位置之间的信息交换。点积计算匹配分数，按维度缩放后归一化，再加权汇总 V。位置编码提供顺序信号。
- **落到 Agent。** 公告、上轮工具结果、用户请求都可进入同一前缀。全注意力允许后面的生成位置直接参考前面的证据。全长计算和缓存开销需要随上下文预算考虑。
- **读图重点。** 原论文的 decoder 还有对 encoder 输出的交叉注意力。常见 decoder-only LLM 主要在同一序列上使用带因果遮罩的自注意力。已知输入可并行处理，生成未来 token 仍有顺序依赖。

## 2. Katharopoulos 等（2020）｜Transformers are RNNs

重点读 §3.1–3.3，按顺序看标准注意力、核特征映射和因果前缀的状态更新。最后用实验部分检查结论适用的任务。 [PMLR 原文](https://proceedings.mlr.press/v119/katharopoulos20a.html)

- **问题。** 全注意力需要计入大量位置对，长序列的成本怎样降低？
- **做法。** 使用可分解的相似度，将历史 K/V 的贡献先聚合。对因果序列，每次新增一个 token 时更新累积状态，当前 Q 查询该状态。
- **适用范围。** 在线性形式且特征宽度固定时，整段序列的注意力计算随长度线性增长，递推推理状态可保持固定大小。论文标题的 RNN 对应这个递推形式。整个系统的表现仍取决于任务、隐藏维度、实现和硬件。
- **落到 Agent。** 在短问答之外，要实测多个相似公告、远距离精确字段及不同证据位置。若压缩历史状态影响精确取证，可以比较混合架构，或在应用侧只把相关的原文放进上下文。

## 3. Rajasekaran 等（2025）｜Effective Context Engineering for AI Agents

先读 **Why context engineering is important**，然后看 **Context retrieval and agentic search** 和 **Context engineering for long-horizon tasks**。 [Anthropic 原文](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

- **问题。** Agent 的消息、工具与观测不断增长。每一轮该把什么放入模型的输入？
- **做法。** 精简指令、工具和观察，保留能定位原文的引用，按需取证据。长任务可以结合历史压缩、外部结构化笔记与子任务上下文隔离。
- **取舍。** 提前检索可降低后续查询延迟，按需检索能随着任务变化调整。压缩减少重复输入，过度压缩可能删掉后续必须使用的条件。上下文隔离会把部分细节移出主调用，回传摘要要带上关键证据。
- **落到 Agent。** 测试时固定模型，比较“全部历史”“按需证据加最近历史”“结构化状态加压缩历史”。记录源公告是否正确、时间是否有效、TTFT、总延迟和 token 消耗。用相同的任务多次跑，诊断输在哪一层。
