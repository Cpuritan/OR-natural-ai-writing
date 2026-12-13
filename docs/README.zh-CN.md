# 运筹学中英文学术写作指南

[English](../README.md) · [全局指令](#选择写作指令) · [写作技能](#选择写作技能) · [安装与使用](#安装与使用)

这套指南面向用中文或英文撰写运筹学论文、研究计划和项目申请书的研究者。全局指令约定如何解释决策问题、交代模型假设和报告研究结果。写到研究背景或文献综述时，可以调用相应的技能，围绕手头的材料组织论证。

## 选择写作指令

| 指令 | 适用场景 |
| --- | --- |
| [中英文完整配置](../instructions/AGENTS.md) | 平时用简体中文交流，需要兼顾中英文写作、Python 和 Jupyter Notebook 代码注释、图表及 LaTeX 排版。 |
| [中文学术写作](../instructions/academic-zh.md) | 撰写中文论文或研究计划，说明实际决策如何引出模型假设，以及研究结论在什么条件下可以指导决策。 |
| [Academic English](../instructions/academic-en.md) | 撰写英文运筹学论文，解释模型结构，说明理论保证的成立条件，或报告计算实验结果。 |

三份指令均可独立使用。中英文混合写作时，也可以采用完整配置，再从两份学术写作指令中选取需要的段落。

## 选择写作技能

| 技能 | 建议提供的材料 | 适用任务 |
| --- | --- | --- |
| [`write-background`](../skills/write-background/SKILL.md) | 研究问题、应用场景、相关文献或已有草稿 | 解释问题如何产生、为何值得研究，以及各条研究线索之间的关系。使用时需明确调用。 |
| [`writing-literature-review`](../skills/writing-literature-review/SKILL.md) | 已经初筛的文献、阅读笔记或综述提纲 | 组织研究脉络，判断不同研究能否直接比较，并依据材料提炼尚未解决的问题。文献检索需另行完成。 |

### 同一个路径规划问题，怎样分别写背景和综述？

写背景时，可以请助手从决策者面对的选择入手。

> `$write-background` 请根据我的研究笔记，起草中文论文的研究背景。每位顾客都指定了几个可以接受的取件地点。请解释为什么规划人员可能需要同时决定取件地点和访问顺序。

写综述时，可以围绕这两个决策在已有研究中的处理方式组织材料。

> `$writing-literature-review` 请根据所附论文，比较预先指定取件地点和允许规划人员选择取件地点的模型。先核对各篇论文如何计算行驶成本、设定服务约束，再说明哪些结果可以直接比较，哪些问题仍缺少证据。

## 怎样用已知信息引出新信息

“灵活的取件地点给路径规划带来了新的挑战。”读完这句话，读者还得自己猜测困难究竟出在哪里。把规划人员做决定时需要考虑的因素写清楚，句子之间的关系也就自然了。

> 顾客可以在图书馆或车站与取件员会合。选哪一处更省路，取决于取件前后的两个站点。调整访问顺序后，这两个站点可能随之改变。原本去图书馆更省路，改道后可能去车站更省路。

第二句引入了取件前后的两个站点。第三句接着说明，什么情况下这两个站点会发生变化。读者顺着这层关系，就能理解访问顺序为什么会影响取件地点的选择。这是已知—新信息原则（given–new principle）在运筹学写作中的一种用法。[阅读完整英文案例](given-new.md)

## 安装与使用

下载并解压[仓库压缩包](https://github.com/Cpuritan/OR-natural-ai-writing/archive/refs/heads/main.zip)，也可以用 Git 克隆仓库。

```sh
git clone https://github.com/Cpuritan/OR-natural-ai-writing.git
```

从 [`instructions/`](../instructions/) 中选择一份写作指令，按下表将内容复制到对应的指令文件中。已有个人或项目约定时，按需合并。安装技能时，从 [`skills/`](../skills/) 复制整个技能文件夹，保留原目录名和随附文件，包括 `write-background/agents/openai.yaml`。

| 使用范围 | 指令文件 | 技能目录 | 调用示例 |
| --- | --- | --- | --- |
| Codex 全局 | `~/.codex/AGENTS.md` | `~/.agents/skills/` | `$write-background` |
| Google Antigravity 全局 | `~/.gemini/GEMINI.md` | `~/.gemini/config/skills/` | `/write-background` |
| 仅在自己的项目中使用 | 该项目根目录下的 `AGENTS.md` | 该项目根目录下的 `.agents/skills/` | 按所用助手选择前缀 |

例如，在一个项目中安装文献综述技能后，文件路径应为 `.agents/skills/writing-literature-review/SKILL.md`。在该项目中新建对话，在 Codex 中输入 `$writing-literature-review`，在 Antigravity 中输入 `/writing-literature-review`。

具体加载规则见 Codex 的[指令文档](https://learn.chatgpt.com/docs/agent-configuration/agents-md)和[技能文档](https://learn.chatgpt.com/docs/build-skills)，以及 Google Antigravity 的[规则文档](https://antigravity.google/docs/rules/)和[技能文档](https://antigravity.google/docs/skills/)。
