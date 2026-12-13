# Writing a research background

Use `write-background` to plan, draft, or revise the opening of a paper, research proposal, or grant application. It helps readers see how a practical difficulty or a limitation of existing theory gives rise to the research question.

## What to provide

Start with the research question and the intended audience. Include any notes, sources, or draft paragraphs that explain how the problem arose. If you use a particular setting, say whether you are studying that setting or using it to illustrate a broader question. This distinction helps the assistant avoid promising a case study you never planned.

## Example request

After [installing the skill](../../README.md#setup), invoke it explicitly with `$write-background` in Codex or `/write-background` in Google Antigravity.

> `$write-background` Draft the background of an English research proposal for an operations research audience. We study how a planner chooses pickup locations and the order of visits. Use my notes to explain when changing the order can change the preferred pickup location. The courier example is hypothetical. End with the research question and leave the algorithm for the methods section.

## What to look for in the draft

The opening should explain the decision a planner faces. In this example, the cost of a detour depends on the stops before and after a pickup. Once readers see that those stops can change, they can understand why the planner might choose the route and pickup locations together.

If the proposal has several lines of inquiry, check that each addresses an identifiable part of the central question. For a fuller comparison of prior studies, use [`writing-literature-review`](../writing-literature-review/README.md).

The [skill instructions](SKILL.md) describe the writing process. The [Codex configuration](agents/openai.yaml) sets the display name, suggested prompt, and explicit invocation policy.
