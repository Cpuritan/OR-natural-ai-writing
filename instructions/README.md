# Writing instructions for English and Chinese

[`AGENTS.md`](AGENTS.md) collects the writing preferences you can reuse across papers, proposals, and technical discussions. It sets Simplified Chinese as the default for conversation. You can discuss revisions in Chinese and ask for the manuscript itself in English.

## What the instructions cover

| Section | What it guides |
| --- | --- |
| General interaction, code, and LaTeX | How much explanation to give, which details to preserve when shortening a draft, and how to handle code comments, figure labels, mathematical notation, and LaTeX prose. |
| Chinese writing | How to develop one idea per paragraph, carry a familiar subject across sentences, and explain a mechanism in natural Chinese. |
| English writing | How to keep technical terms consistent, choose tense and voice, and match the strength of a claim to its evidence. |

When working with an existing manuscript or reference paper, keep its mathematical notation. If two papers use different symbols for the same quantity, explain how they correspond. Use the default notation only when the source and disciplinary conventions leave the choice open.

Both language sections use the given–new principle. A sentence starts from something the reader can identify and adds the information needed for the next step. The [routing example](../docs/given-new.md) shows how this helps explain why a pickup location depends on the order of visits.

## Applying the instructions

Copy the text of [`AGENTS.md`](AGENTS.md) to the [instruction file for your assistant](../README.md#setup). If you already have project conventions, merge the sections that fit your workflow. For example, a team that writes code comments in English can adopt the prose guidelines on their own.

When asking for a revision, specify the passage, target language, and any constraints that matter to the result.

> Shorten the following computational results paragraph to 100 words in English. Keep the benchmark, time limit, and number of test instances. Explain your edits in Chinese.

For help organizing a section, see [Writing a research background](../skills/write-background/README.md) or [Writing a literature review](../skills/writing-literature-review/README.md).
