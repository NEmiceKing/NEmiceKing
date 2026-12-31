# NEmiceKing

**HKU · Applied AI & quantitative finance**

I build bilingual learning tools and study how language models reason with incomplete information. I'm looking for an **AI or ML engineering internship**, especially in model evaluation and applied NLP.

### [LLM Clarify](https://github.com/NEmiceKing/LLM-Clarify) · Current experiment

An attendant who usually handles bikes records 12 hours of **car** parking at USD 5 an hour. How much did the garage earn from cars? My classifier flagged the question as incomplete. Qwen correctly answered **USD 60** both before and after I edited one activation.

I built an English–Chinese benchmark to study when a model should ask for more information. I trained linear probes on all 28 layers of Qwen2.5-1.5B-Instruct, then tested how steering and ablation at layer 18 affected its replies.

Steering raised the final probe’s “missing information” score on **all 104 prompts**. On the 32 fresh prompts, it corrected two replies and introduced one error. [See how I scored the change from 17/32 to 18/32](https://github.com/NEmiceKing/LLM-Clarify/blob/main/results/v0.7/README.md).

[Read my write-up](https://github.com/NEmiceKing/LLM-Clarify/blob/main/docs/blog.md) · [Download the interactive demo](https://github.com/NEmiceKing/LLM-Clarify/raw/refs/heads/main/demo/index.html) · [中文实验指南](https://github.com/NEmiceKing/LLM-Clarify/blob/main/results/v0.7/GUIDE.zh.md)

### Other projects

| Project | What to look at |
| --- | --- |
| [ATutor](https://github.com/NEmiceKing/ATutorStudent) | An English writing assistant for Chinese learners, with essay feedback and OCR. Built with Next.js and TypeScript. |
| [Lesson-plan scaffolder](https://nemiceking.github.io/ailt9019-group49-website/) | An HKU group project exploring how AI can help teachers plan lessons. [Project showcase repository](https://github.com/NEmiceKing/ailt9019-group49-website) |

### A question for fellow builders

Should a model that gives the right formula get the same credit as one that explicitly asks for the missing number? [Compare replies B and C](https://github.com/NEmiceKing/LLM-Clarify/blob/main/REVIEW.md) and [share your reasoning](https://github.com/NEmiceKing/LLM-Clarify/issues/new?title=Scoring%20review%20%E2%80%93%20shares). Feedback in English or Chinese is welcome.
