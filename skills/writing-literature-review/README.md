# Writing a literature review

Use `writing-literature-review` to turn a set of papers or reading notes into a literature review or related work section. It helps you decide which studies belong together, what their findings establish, and which questions remain open. You can request Chinese or English prose in Markdown or LaTeX.

## What to provide

Bring a set of papers you have already screened, notes tied to identifiable sources, or an outline for the section. State the question the review should answer. If you are revising a draft, identify any headings, citations, or passages you want to preserve. Literature searches and figure generation fall outside this skill’s scope.

## Example request

After [installing the skill](../../README.md#setup), use `$writing-literature-review` in Codex or `/writing-literature-review` in Google Antigravity.

> `$writing-literature-review` Use the attached papers and notes to draft a related work section in English LaTeX. Compare routing models that fix pickup locations in advance with those that let the planner choose them. Check how each paper measures travel cost and customer inconvenience. Preserve my citation keys and flag any comparison the sources cannot support.

## How to interpret the synthesis

Suppose one paper reports vehicle travel time and another reports the sum of vehicle travel time and customer walking time. The two totals measure different outcomes. A useful synthesis identifies the difference and explains which comparisons the reported data permit.

The same care applies to research gaps. If none of the supplied papers considers customer walking time, the review can say so about that set of papers. A claim about the entire field requires broader evidence, such as a systematic search or a comprehensive survey.

See the [skill instructions](SKILL.md) for the full review process. To explain why the research question arose in the first place, see [`write-background`](../write-background/README.md).
