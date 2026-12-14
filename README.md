# Reviewer's Companion

> Think like a reviewer. Even when it's your own work.

Reviewer's Companion is an AI skill for researchers reviewing a manuscript or revising their own paper. It is built around a simple habit I picked up as a reviewer: before asking an author to do more work, I should be able to explain what I would actually learn from their answer.

## A tribute to the reviewer who stopped at forty

[Forty weaknesses. Forty questions.](https://openreview.net/forum?id=kDhAiaGzrn&noteId=XzScUnmDGs) You have to admire the restraint.

It is hard to believe a human reviewer read a single paper, independently came up with [exactly forty weaknesses and forty questions](https://chenzheruc.github.io/posts/20251205_iclr/), and decided every single one was worth the authors' time. To me, that looks like AI-generated slop.

Still, I think the reviewer missed one question:

> **Question 41.** If the authors could only answer one of your first forty questions, which one would most change your evaluation of the paper, and why?

**This one is for the reviewer.**

Before sending a question to an author, I need to do my own homework first. If the answer is already in the Methods, I should read more carefully. If I'm curious about an idea from the Discussion, I should separate what I'd love to see in their *next* paper from what they actually need to prove in *this* one.

If I can't tell an author which objections actually matter and why, I'm making them do my job on top of theirs.

## Why I built this

Plenty of AI skills can read a manuscript and spit out a full referee report in one go. The quality is hit or miss. What worries me most is how easily an AI's writing habits can look like real scientific judgment. A model that loves long lists will turn every minor doubt into a formal objection. Confident phrasing can make a small concern sound like a fatal flaw.

When you dump an entire paper into a single prompt, the AI also tends to blur the lines between different kinds of claims. A speculative remark in the Discussion gets treated like a broken promise. A minor implementation detail gets three paragraphs of criticism, while the main argument goes completely unchecked.

As an author, I want to know where my argument lost a careful reader. As a reviewer, I want to help other researchers decide which findings they can actually build on. 

**A longer list of complaints doesn't help much with either.**

## How I use AI

- **Assisted reading.** Trace each claim back to the exact figure, equation, or paragraph that supports it. Show me where the authors shift from data to interpretation.
- **Socratic questioning.** Ask me one question at a time and wait for my reply. Push back on my objections just as hard as you push back on the paper—did the authors already address this?
- **Focus on the core argument.** Point out the key assumption linking the evidence to the conclusion. If a technical detail could change that conclusion, explain how.
- **Constructive criticism.** Once I decide a concern is worth raising, help me explain clearly what would fix it. Sometimes, just rewriting a single sentence more accurately is enough.

## When a technical detail matters

Before I ask for more experiments/simulations, I want my companion to ask me:

> If the authors deleted that sentence from the Discussion, which conclusion would lose its support?

## Try it on your own work

> I'll explain my strongest claim and the evidence behind it. Ask me one question at a time about how the evidence leads to the conclusion, and wait for my answer. If my reasoning holds up, say so. **You don't owe me forty questions.**

For confidential manuscripts, check the venue's policies on AI use and confidentiality before sharing any material. As the reviewer, we should take full responsibility for every judgment, recommendation, and comment.
