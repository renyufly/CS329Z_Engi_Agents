# 两次官方作业怎么做

[返回路线图](README.md) · [个人项目](02-project.md)

以下命令使用 PowerShell。HW1 位于本仓库的 `hw1/`，保留独立的 Git 仓库。提交学习手册时只暂存 `documents/`。准备 Git for Windows 和 [uv](https://docs.astral.sh/uv/getting-started/installation/)，HW2 还要 Docker。首次安装依赖需要联网。已有 .env 时保留原文件。

## HW1 · 从邮件流水线到 Cardinal 助手

先读[仓库说明](https://github.com/cs329z/assignment1-harness)和[题面第 2–5 节](https://github.com/cs329z/assignment1-harness/blob/main/cs329z_assignment1_harness.pdf)。需要 Python 3.11 或更高版本。Windows 原生终端依赖 Git Bash，缺少该作业的操作系统级隔离。涉及模型执行命令时优先用隔离的 Linux 环境，先阅读 sandbox.py，使用无敏感文件的练习工作区。

当前工作区已完成依赖安装与数据解包。从本仓库根目录运行第一道题的测试：

~~~powershell
Set-Location .\hw1
.\.venv\Scripts\python.exe -m pytest tests/test_priority.py -x
~~~

如果在新的工作区重建环境，从外层仓库根目录开始。以下环境变量只影响当前 PowerShell 会话，依赖和 uv 缓存都写到 HW1 目录内。

~~~powershell
if (!(Test-Path .\hw1)) { git clone https://github.com/cs329z/assignment1-harness.git hw1 }
Set-Location .\hw1
git rev-parse HEAD
if (!(Test-Path .env)) { Copy-Item .env.example .env }
$env:UV_PROJECT_ENVIRONMENT = (Join-Path $PWD '.venv')
$env:UV_CACHE_DIR = (Join-Path $PWD '.cache/uv')
$env:UV_PYTHON_DOWNLOADS = 'never'
uv sync --locked --python (Get-Command python).Source
.\.venv\Scripts\python.exe data/download.py
~~~

看到 NotImplementedError 说明测试已经进入待实现代码。若在收集测试前就退出，先检查当前目录、依赖和数据解包。按顺序读 tests/test_priority.py、cs329z_hw1/adapters.py、types.py、llm.py 和 data/priority_rubric.md。写下函数的输入、返回类型、模型可调用次数和异常约定，再写第一版。默认测试用 ScriptedLM 回放，无需真实模型。每过一题都跑一次 `uv run pytest`，留意已经完成的题是否退化。

### 每一组题都留一份证据

| 题号与目标 | 实现顺序 | 自己补的检查或面试证据 |
|---|---|---|
| 1–2 优先级、日报 | 对照 rubric 手标，再实现单封判断和多封汇总，保留邮件 ID | 混入同一线程的重复消息，核对重要事项是否遗漏、编造或重复 |
| 3 BM25 | 用指定 tokenizer 统计文档频率、词频和平均长度，按题面公式及并列规则排序 | 用三篇短文手算。解释稀有词、词频饱和和长度归一化各改变了哪一项 |
| 4 多跳问答 | 先定位实体，再用第一封邮件的线索找第二封，最后按证据回答 | 记录每跳的查询、候选 ID 和最终使用的 ID，移走关键邮件看是否仍然断言 |
| 5–8 工具箱与循环 | 从注册表、参数校验、协议解析，到执行、观察回填和结束，最后装配 Cardinal 工具 | 脚本模拟未知工具、错误参数、工具异常和重复请求。断言执行次数及终止状态 |
| 9–10 文档与终端 | 比较一次返回全文和短片段，限制观察长度，检查退出状态 | 让一次长输出超过上下文预算，查看错误信息是否仍可见 |
| 11–12 压缩与记忆 | 分开当前任务状态和跨会话记录，为记忆保留来源和用户范围 | 同一用户更正偏好后再问，换用户再问。检查旧值覆盖和串号 |
| 13–14 交互与防护 | 区分确认与自动模式，执行前做策略检查，记录拒绝和用户改口 | 用无害测试文档夹带“忽略任务”文字，确认它无法替代用户授权 |
| 15–16 综合评测与实用笔记 | 分析模拟用户，再用自己的请求验证 | 对照原始邮件或文档核实结果，保存成功和失败各一条 |

实现后可用 `uv run python -m cs329z_hw1.show bm25 "larchfield audit"` 查看排序。学完手写循环再读[第 5 讲代码](https://github.com/cs329z/lecture5-frameworks)，把同一任务画成 LangGraph 的状态、节点、条件边，再写出 DSPy 的输入输出签名。指出工具权限和评分规则在哪层实现。

### 什么时候调用真实模型

在本地 .env 填 OPENROUTER_API_KEY，先设好个人花费上限。以下操作可能计费。先看小样本的错误和 .lm_cache/ledger.jsonl，再决定是否扩大。相同输入可能命中缓存，重复执行不能直接当独立实验。

~~~powershell
$env:CS329Z_EVAL_SLICE = '5'
uv run pytest tests/test_priority.py -m live -s
Remove-Item Env:CS329Z_EVAL_SLICE
uv run python -m cs329z_hw1.simulation --slice 3
~~~

通过小样本后再运行 `uv run pytest tests/test_sim_eval.py -m live -s`。第 15 题完整评测有 20 场对话，满分线为 16 场成功，分组看失败原因。第 16 题运行 `uv run python -m cs329z_hw1.chat`，分别尝试查公司文档、查邮件、用终端、需要先澄清、应当拒绝的请求，退出后核对 runs/。按题面写不超过一页的 field_notes.pdf，并检查第 6 节其他书面要求。

## HW2 · 为编程智能体设计一道可靠的题

[仓库说明](https://github.com/cs329z/assignment2-evals) · [任务与评分细则](https://github.com/cs329z/assignment2-evals/blob/main/cs329z_assignment2_evaluation.pdf)。课程简介提到了模型裁判，这份具体作业以 Harbor 任务和结果验证为主。先跑参考解，确认环境与评分器能正常工作。

~~~powershell
# 从 HW1 根目录或本仓库根目录开始
git clone https://github.com/cs329z/assignment2-evals.git ..\cs329z-hw2
Set-Location ..\cs329z-hw2
git rev-parse HEAD
if (!(Test-Path .env)) { Copy-Item .env.example .env }
docker version
uv sync
uv run harbor --version
uv run harbor run --path tasks/humaneval-0 --agent oracle --n-attempts 1 --n-concurrent 1 --job-name humaneval-oracle --jobs-dir writeup/3_run_example_tasks/artifacts --yes
uv run harbor view writeup/3_run_example_tasks/artifacts
~~~

1. **读示例**。对照 tasks/humaneval-0 找出题目、初始环境、参考解和验证脚本。查看 verifier 日志，确认参考解拿到满分。若失败，先看 Docker 服务端、镜像构建、挂载路径与脚本换行符，再检查判分逻辑。
2. **读真实轨迹**。按 PDF 第 3 节配置 GEMINI_API_KEY 或 OPENROUTER_API_KEY，依次跑 HumanEval、SWE-bench Verified、Terminal-Bench 2.1 的指定任务，可能计费。每次记录初始状态、第一次无效动作、模型有没有根据反馈调整、最后奖励。环境启动失败单独标注。
3. **出题**。在 tasks/ 下新建自己的任务，沿用示例结构。比如给一份含两种日期格式的订单导出和现有汇总程序，要求查阅字段说明、修复程序并重新生成逐日汇总。事先写明时区、重复订单、空值、输出格式和终止条件。难度来自需要探索和验证的步骤。
4. **测评分器**。同一个 verifier 对参考解给 1，对空文件和错误总额给 0，对另一种正确实现也给 1。替换输入重跑，防止只写死样例。若给部分分，预先写明每项权重，总分在 [0,1]。从干净环境复跑。
5. **定版后一起跑五次**。下方按题面 OpenRouter 路径举例，替换任务名，先确认模型可用和费用。保留所有结果。无预算时可先完成参考解与反例检查，并明确标记模型实验未做。

~~~powershell
$id = 'daily-orders'
$model = 'openrouter/google/gemini-3.8-flash'
uv run harbor run --path "tasks/$id" --agent oracle --n-attempts 1 --n-concurrent 1 --job-name "$id-oracle" --jobs-dir "tasks/$id/artifacts" --yes
# 确认上一步满分后再执行付费实验
uv run harbor run --path "tasks/$id" --agent-import-path pinned_agent:MiniSweAgent --model $model --env-file .env --n-attempts 5 --n-concurrent 1 --job-name "$id-gemini" --jobs-dir "tasks/$id/artifacts" --yes
uv run python check_submission.py
~~~

按第 4.4 节在任务目录写一页 report.pdf，包含能力、环境、验证方法、五次奖励与最有解释力的轨迹。检查脚本只能提示缺件和占位符。最后请别人找一种“答案错却拿高分”的情况，修好评分器后重新标记实验版本。
