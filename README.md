# Natural AI Writing for Operations Research

[中文说明](docs/README.zh-CN.md) · [Writing instructions](#choose-your-writing-instructions) · [Skills](#choose-a-skill) · [Setup](#setup)

This collection helps researchers write operations research papers and proposals in English and Chinese. The global instructions guide how an assistant explains a decision, states assumptions, and reports evidence. Each skill guides a particular part of the manuscript.

## Choose your writing instructions

| Instructions | When to use them |
| --- | --- |
| [Bilingual defaults](instructions/AGENTS.md) | You work in both languages and want consistent conventions for conversation, Python, Jupyter notebooks, and LaTeX. The default conversation language is Simplified Chinese. |
| [Academic English](instructions/academic-en.md) | You are writing an OR manuscript in English and need to explain a model, qualify a guarantee, or interpret computational results. |
| [中文学术写作](instructions/academic-zh.md) | You are writing a paper or proposal in Chinese and want to connect the decision problem, modeling assumptions, and practical implications. |

Each file stands on its own. For a bilingual project, you can also add selected passages from the two academic guides to the bilingual defaults.

## Choose a skill

| Skill | What to provide | What it helps you write |
| --- | --- | --- |
| [`write-background`](skills/write-background/SKILL.md) | Your research question, setting, and any relevant sources or draft text | A research background that explains how the problem arises and why it merits investigation. Invoke this skill explicitly. |
| [`writing-literature-review`](skills/writing-literature-review/SKILL.md) | A screened set of papers, reading notes, or an outline | A review organized around research questions, comparable findings, and limits of the evidence. This skill works with the material you supply. It does not search for papers. |

### Two prompts for the same routing problem

For the background, start with the operational decision.

> `$write-background` Draft the opening of a paper in English. A courier can meet each customer at one of several pickup locations. Use my notes to explain why the planner may need to choose the locations and the order of visits together.

For the literature review, ask which studies actually address that decision.

> `$writing-literature-review` Use the attached papers to compare models that fix pickup locations in advance with models that let the planner choose them. Check which studies use comparable travel costs and service constraints. Identify what the evidence leaves unresolved.

## How the given–new principle works

“Flexible pickup locations introduce new challenges for route planning” leaves the reader to identify the challenge. A few details can make the connection clear.

> A customer can meet a courier at the library or the station. Which location requires the shorter detour depends on the stops immediately before and after the pickup. Those stops can change when the planner revises the route. The library may be closer to the original route and the station closer to the revised one.

The second sentence introduces the neighboring stops. The third takes those stops as its starting point and explains what changes them. This progression from familiar information to new information lets readers follow the interaction between two decisions. [Read the full writing example](docs/given-new.md).

## Setup

Download the [repository ZIP](https://github.com/Cpuritan/OR-natural-ai-writing/archive/refs/heads/main.zip) and extract it, or clone the repository.

```sh
git clone https://github.com/Cpuritan/OR-natural-ai-writing.git
```

Choose a file from [`instructions/`](instructions/) and copy its contents into the instruction file listed below for your assistant and scope. If it already contains rules you use, merge the relevant sections. To install a skill, copy its entire folder from [`skills/`](skills/) into the skills directory. Keep the folder name and any supporting files, including `write-background/agents/openai.yaml`.

| Scope | Instruction file | Skills directory | Example invocation |
| --- | --- | --- | --- |
| Codex across projects | `~/.codex/AGENTS.md` | `~/.agents/skills/` | `$write-background` |
| Google Antigravity across projects | `~/.gemini/GEMINI.md` | `~/.gemini/config/skills/` | `/write-background` |
| One project in either assistant | `AGENTS.md` at the root of your project | `.agents/skills/` at the root of your project | Use the prefix for your assistant. |

For example, a project that uses the literature review skill should contain `.agents/skills/writing-literature-review/SKILL.md`. Start a new chat in that project and invoke `$writing-literature-review` in Codex or `/writing-literature-review` in Antigravity.

For details, see the Codex guides to [instructions](https://learn.chatgpt.com/docs/agent-configuration/agents-md) and [skills](https://learn.chatgpt.com/docs/build-skills), or the Google Antigravity guides to [rules](https://antigravity.google/docs/rules/) and [skills](https://antigravity.google/docs/skills/).
