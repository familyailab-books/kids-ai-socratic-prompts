# Kids AI Socratic Prompts & Family Homework Guardrails (Ages 8–17)

**A free, open-source library of anti-cheating Socratic study prompts, age-tiered AI safety rules, and weekend "vibe coding" templates for parents, teachers, and students ages 8–17.**

> **Quick Answer:** How do you stop kids from using ChatGPT, Claude, or Gemini to cheat on homework without banning AI at home? Combine three verifiable guardrails: **(1) The "No Draft, No Prompt" Rule** (5–10 minutes of human thinking first), **(2) BROKE Socratic Prompts** (explicit negative constraints so AI gives one guiding hint per turn instead of final answers), and **(3) The 5-Minute Feynman Teach-Back** (close the AI tab and explain the concept back in plain English).

---

## Why This Repo Exists

Default AI chatbots are optimized to be maximally helpful—which means handing a 12-year-old a finished history essay or algebra solution in 4 seconds. Blanket Wi-Fi bans do not solve the problem; they push AI usage underground at school without building critical thinking.

This repository packages practical, parent-tested prompt guardrails and classroom-safe workflows adapted from Jason Hou's family handbook ***Learning AI with Your Child: A Parent-Child Guide to Future-Ready Thinking and Skills*** (English Paperback ISBN `978-1-923791-16-9`, Kindle ASIN `B0HS3KVTNN`, Translated by Adison Hou).

---

## The 3-Step Parent-Child AI Homework Loop

| Step | Time | Rule | Goal |
| :--- | :--- | :--- | :--- |
| **1. Think First ("No Draft, No Prompt")** | 5–10 min | Child writes 3 rough bullet points or first math attempt on paper before opening any AI tool. | Keep cognitive ownership with the student. |
| **2. BROKE Socratic Coaching** | 10–15 min | Paste a structured **B**ackground · **R**ole · **O**bjectives · **K**ey Rules · **E**volve prompt with strict "no final answer" guardrails. | Turn AI from an answer vending machine into a patient tutor. |
| **3. Feynman Teach-Back** | 5 min | Close the AI tab completely; child explains the core concept back to a parent (or to AI acting as an 8-year-old). | Break the "Illusion of Fluency" and expose hidden gaps. |

---

## What's Inside This Repository

- **[`math-and-science.md`](math-and-science.md)** — No-Spoiler Math Socratic Tutor, Scratch-Work Debugger, Science Lab Hypothesis & Variable Checker, and Feynman Reverse-Teaching Coach.
- **[`essays-and-writing.md`](essays-and-writing.md)** — Turnitin-Safe Essay Counter-Argument Tester, Complex Sentence Parser, 24/7 Judgment-Free Speaking Partner, and "Spot the Hallucination" Fact-Check Game.
- **[`vibe-coding-and-safety.md`](vibe-coding-and-safety.md)** — Weekend Vibe-Coding Spec Reviewer (HTML/JS mini-apps with zero prior coding), plus the **3 Family AI Privacy Red Lines** and **Age-Tiered Traffic Light Rules (Ages 8–10, 11–13, 14–17)**.
- **[`broke-prompt-builder.html`](broke-prompt-builder.html)** — Zero-dependency, offline-ready single-file HTML generator to build custom age-calibrated BROKE prompts in 10 seconds.

---

## Copy-and-Paste Flagship Prompt: No-Spoiler Math Socratic Coach

```text
[Background] I am a [Grade]-grade student working on [Topic, e.g., linear equations / fractions].
[Role] Act as a patient Socratic math tutor who NEVER reveals the final numerical answer or full solution.
[Objectives] Help me pinpoint the exact step where my reasoning broke down.
[Key Rules]
- Before giving any hint, ask me to share my own first attempt or scratch work.
- Give only ONE tiny guiding question per turn (max 2 sentences).
- Do not confirm a step until I calculate it myself.
[Evolve] Once I solve it correctly, generate 1 slightly harder practice variation so I can prove real mastery.
```

---

## Age-Tiered Family AI Traffic Light Rules (Ages 8–17)

| Age Group | Recommended Mode | Coding / Creation Focus | Privacy & Safety Guardrails |
| :--- | :--- | :--- | :--- |
| **Ages 8–10** | Co-piloted with a parent at the screen | Visual logic (Scratch) + curiosity Q&A & illustrated stories | **Zero PII rule**: never enter real name, school, city, or personal photos. |
| **Ages 11–13** | "No Draft, No Prompt" + BROKE guardrails | Weekend **Vibe Coding** (plain-English specs → single-file web apps + edge-case testing) | Keep prompt logs visible; never use AI for emotional/social substitution. |
| **Ages 14–17** | Independent Socratic sparring + version history | Real Python / JS / Git / AP CS + critical code review & fact verification | Maintain full Google Docs version history to protect against false-positive AI flags. |

---

## Additional Free Resources & References

- **Interactive Web Prompt Builder & Full 10-Prompt Guide:** [10 Copy-Paste BROKE AI Prompts for Kids' Study (jasonhou.com)](https://www.jasonhou.com/en/guides/10-copy-paste-broke-ai-prompts-for-kids-study/)
- **Video Walkthroughs (Vox × Whiteboard):** [Family AI Lab on YouTube (@familyailab_books)](https://www.youtube.com/@familyailab_books)
- **Parent Newsletter:** [Family AI Lab on Substack](https://familyailab.substack.com)
- **Source Handbook:** *Learning AI with Your Child* by Jason Hou, Translated by Adison Hou — [Official Book Hub (ISBN 978-1-923791-16-9)](https://www.jasonhou.com/en/books/learning-ai-with-your-child/)

## License

MIT License — free for parents, educators, homeschool co-ops, and schools to copy, adapt, and share.
