---
title: "Review: How to Formalize All of Mathematics"
---

Today I went in person to see an illuminating talk at NYU titled "How to Formalize All of Mathematics" by [Justin Asher](https://justinasher.me/).
The audience was a mixed crowd of 50 some-odd students, researchers, and bystanders like myself (a meager programmer).
A recording of the talk is available on YouTube [here](https://www.youtube.com/watch?v=o6LyDQrVvO4).
Here I just wanted to share my first-hand thoughts and opinions - but I highly recommend watching the recording if you're able.

<center>

<img src="/blog/assets/images/lean-nyc-dec-2026.png" width="500">
<br>
<i>(picture courtesy of @kirancodes)</i>

</center>
<br>

The talk gave a whirlwind tour of the history of autoformalization of mathematics and where he thinks mathematics is going.
Autoformalization refers to taking mathematical proofs, especially proofs already written in English in math books and journals from the past hundreds of years, and translating them into a proof language so that a computer can mechanically check every step of the proof to ensure there no logical holes or gaps.
While there are many proof languages in use, for mathematics the definitive leader that has emerged in the past year is Lean.

Justin explained how autoformalization by LLMs first became practical for proofs of a few thousand lines as recent as 2024, but through language model abilities improving, over the past two years they've become able to formalize proofs as long as tens of millions of lines long.
Based on some back-of-the-envelope calculations, he argues that based on the number of pages of mathematics in existence, the average number of lines of proof per page, and an estimate of the fraction of, that there must be on the range of 10 to 100 billion lines of existing math, the most of which has not yet been formalized.

This leads to one of Justin's first major points: we (referring to the broader mathematical community) should aim to formalize all of existing mathematics.
He offers several historical examples of how formalizing mathematics has led to identifying discrepancies and errors in existing papers (including an attempt at proving the Riemann hypothesis).
He also explains how formalization of proofs into Lean or other languages used to take teams of mathematicians to complete over weeks or months (depending on the size of the proof), but with LLMs the price to autoformalize the average line of mathematics is less than a dollar today, and likely less than a cent in the future.
Based on this, formalizing all of math should take less than $100M, which is relatively small compared to the cost of many other  large scientific projects like the Human Genome Project, the Large Hadron Collider (LHC), etc.
I found this line of argument fairly reasonable.

A corollary of this is that basically every new mathematical paper today should come paired with a formalized proof.
The cost to achieving this is low, and it means mathematician reviewers can spend more effort understanding proofs and developing new theory instead of having to invest time auditing proofs.
He poses as an open question what the role of mathematical journals will be in this new future.

Throughout the talk, Justin also went into substantial depth about the present and future challenges of autoformalization.
A lot of the difficulties concern how to structure and organize the entire web or graph of mathematical theory and proofs that exists.
He explains how there are already several projects aiming to consolidate formalized proofs of all of mathematics, like [ATLAS](https://github.com/facebookresearch/atlas-lean), [Tau Ceti](https://taucetiproject.org/), and [Mathlib](https://mathlib.org/) (though it should be noted that all proofs in Mathlib are human-reviewed).

One challenge in these projects is the fuzzy question of ensuring "quality" of Lean proofs.
Justin gives the example that it's possible to have proofs for theorems that essentially are not easily reusable because of how they are expressed in Lean, and that structuring these proofs so that they can be reused may require steering LLMs better.
He also argues that while in the past it was an important goal for formalized proofs to be human-readable, in the current age it may be sufficient if formalized proofs are agent-readable - meaning that they are intelligble enough for AI agents to read and re-use.
As a commentary, I'm not entirely sure how different these legibility goals are, but it's interesting to ponder nonetheless.

The other major challenge in these projects is managing build times and code size.
Once proofs get large enough, it becomes more time-expensive for your computer to mechanically check the entire proof.
Checking a proof is essentially the same in spirit to the step in traditional programming where you "build" or compile a program, so that it can be executed on a particular machine.
Generally proofs can be decomposed into many sub-theorems and lemmas and sub-claims which can be checked individually, but it's still often desirable to check the totality of all proofs to ensure that no contradiction has been introduced, especially when work has been spread across many agents that are proving different sections of a large theorem in parallel.

The amount of code needed to store and represent these proofs also quickly adds up, especially when we consider how major theorems like the Riemann Hypothesis took over 17 million lines of proof to complete.
This presents difficulty as it may be impractical to store all of those files on a single computer, and version control systems like [git](https://en.wikipedia.org/wiki/Git) does not always scale adequately to the needs of larger software engineering (or in this case, formalization) projects.
Indeed, Justin points out how many companies like Google, Meta, and Anthropic have all implemented their own in-house version control systems for managing the storage and collaborative editing of millions of lines of code files internally, and perhaps solutions like these will be needed by the mathematical community as well.

Overall the talk was quite riveting thanks to Justin's clear and comprehensive explanations and slides. He was even able to easily answer dozens of questions at the end from the audience ranging from the practical (how much do agent harnesses impact LLMs' auto-formalization performance?) to the philosophical (what is the new role of mathematicians?).
