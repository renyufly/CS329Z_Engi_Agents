# Lec2 · LLMs for Builders

Stanford CS329Z，Fall 2026，Week 2 第一讲，9 月 28 日。沿用 Lec1 的课程日程助手。本讲关注每次模型调用如何工作，以及如何为 Agent 选择模型、上下文和输出接口。 [官方课表](https://cs329z.stanford.edu/index.html#schedule)

## 开始学习

1. 读 [课堂讲义](01-llms-for-builders.md)，先走一遍“输入 → prefill → decode → 校验 → 下一步”的数据流。
2. 打开 [本地课件](lecture02.pdf)，按下表回看图示。 [Stanford 官方视频](https://youtu.be/Vr1NzH8bT44)
3. 读 [三篇指定阅读导读](02-readings.md)，再用 [书面例题与学习记录](03-learning-log.md) 检查理解。本讲按你的要求跳过口述。

## 课件页码

| PDF 页码 | 主题 | 阅读重点 |
|---|---|---|
| 6–23 | 语言模型与解码 | 自回归概率、greedy、top-k、top-p、temperature、beam search |
| 24–62 | Transformer | decoder-only、因果遮罩、Q/K/V、多头注意力 |
| 63–91 | Linear / hybrid attention | 递推状态、上下文长度与远距离信息利用 |
| 92–118 | 训练 | 交叉熵、预训练、mid-training、SFT、RLHF、RLVR、Agent 训练数据 |
| 119–148 | 推理 | prefill、decode、KV cache、投机解码、推理预算与重复采样 |
| 149–159 | 结构化 I/O | schema、约束解码、DSPy signatures、分类与工具调用 |
| 160–173 | 上下文工程 | 上下文退化、按需取证据、前缀复用、压缩、递归语言模型 |

页码按本地 176 页 PDF 核对。视频作为原课入口，讲义以课件和指定阅读为依据。这里的日程案例及书面例题用于求职学习。
