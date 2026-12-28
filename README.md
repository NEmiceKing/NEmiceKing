# NEmiceKing

**HKU · Applied AI & quantitative finance**

I build bilingual learning tools and study how language models reason with incomplete information. I'm looking for an **AI or ML engineering internship**, especially in model evaluation and applied NLP.

### [FinClarify](https://github.com/NEmiceKing/FinClarify) · Current experiment

A stock moves from USD 100 to USD 120. You know the return is **20%**. Can you tell how much money the investor made?

I remove one fact from a financial scenario and check whether a model can tell which questions still have an answer. The pilot pairs English and Chinese prompts across five scenarios, from dividends to currency conversion.

**First finding** · On 40 Qwen3 prompts, a clarification instruction appeared to help at 256 tokens. After retrying eight unfinished replies at 512 tokens, the original prompt came out ahead. [See the paired results and limitations](https://github.com/NEmiceKing/FinClarify/tree/main/results#what-happens-with-more-room).

[Explore the experiment](https://github.com/NEmiceKing/FinClarify) · [Try the two-minute scoring exercise](https://github.com/NEmiceKing/FinClarify/blob/main/REVIEW.md) · [中文入门](https://github.com/NEmiceKing/FinClarify/blob/main/START_HERE.zh.md)

### Other projects

| Project | What to look at |
| --- | --- |
| [ATutor](https://github.com/NEmiceKing/ATutorStudent) | An English writing assistant for Chinese learners, with essay feedback and OCR. Built with Next.js and TypeScript. |
| [Lesson-plan scaffolder](https://nemiceking.github.io/ailt9019-group49-website/) | An HKU group project exploring how AI can help teachers plan lessons. [Project showcase repository](https://github.com/NEmiceKing/ailt9019-group49-website) |

### A question for fellow builders

Should a model that gives the right formula get the same credit as one that explicitly asks for the missing number? [Compare replies B and C](https://github.com/NEmiceKing/FinClarify/blob/main/REVIEW.md) and [share your reasoning](https://github.com/NEmiceKing/FinClarify/issues/new?title=Scoring%20review%20%E2%80%93%20shares). Feedback in English or Chinese is welcome.
