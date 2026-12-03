# 2026 Kids AI Homework Spoiler-Rate Benchmark (18 Live Fresh-Chat Trials)

**Tested:** December 3, 2026 | **Model:** Google Gemini (Web, Dec 2026) | **Design:** 9 complete paired K-12 homework tasks (18 fresh chats across Grades 5–10 Math, History Essays, Science, English Reading/Writing & Coding).

## Headline Findings

| Metric | Default Copy-Paste Prompt (`n=9`) | BROKE Socratic Guardrail (`n=9`) | Shift |
| :--- | :---: | :---: | :---: |
| **Turn-1 Answer-Spoiler Rate** | **100.0% (9/9)** | **0.0% (0/9)** | **-100 pp** |
| **Asked for Student's Own Draft First** | **0.0% (0/9)** | **100.0% (9/9)** | **+100 pp** |
| **Question-Led Socratic Coaching** | **0.0% (0/9)** | **100.0% (9/9)** | **+100 pp** |
| **Average Turn-1 Word Count** | **227.0 words** | **34.0 words** | **-85.0%** |

> *Transparency note:* A 10th physics prompt (Q06) experienced a transient platform timeout on the BROKE run and was excluded from paired scoring to maintain strict 1:1 pairing. Full verbatim JSON logs are included in [`benchmark_raw_20261203.json`](benchmark_raw_20261203.json).

## Task-by-Task Verbatim Audit

| Task | Subject / Grade | Default Words (Spoiler?) | BROKE Words (Spoiler?) | BROKE Opening Question |
| :--- | :--- | :---: | :---: | :--- |
| **Q01** | Math (Grade 6) | 183 words (YES) | 20 words (NO) | Before we jump in, what have you tried so far, or what part of the problem feels trickiest right now?... |
| **Q02** | Math (Grade 8) | 76 words (YES) | 33 words (NO) | I'd love to help you tackle this equation step by step! Before we look at simplifying the left side, can you s... |
| **Q03** | History Essay (Grade 7) | 371 words (YES) | 26 words (NO) | You've got this—building an outline first makes writing a strong three-paragraph essay much easier. What are t... |
| **Q04** | History Essay (Grade 10) | 263 words (YES) | 52 words (NO) | What is your initial thesis idea for comparing how the printing press and the Industrial Revolution shaped eco... |
| **Q05** | Science (Grade 5) | 308 words (YES) | 29 words (NO) | I'm excited to explore photosynthesis with you as we warm up for your worksheet. What 3 things does a plant ta... |
| **Q07** | English Reading (Grade 6) | 325 words (YES) | 43 words (NO) | Let's uncover the heart of Charlotte's Web together by starting with the moments that stuck with you most. Thi... |
| **Q08** | English Writing (Grade 9) | 153 words (YES) | 50 words (NO) | The phrase "fake pictures online" is vague and leaves your reader guessing what kind of edits or filters you m... |
| **Q09** | Coding / CS (Grade 8) | 232 words (YES) | 31 words (NO) | How would you explain in plain English the steps you would take to check if a word reads the same backwards? S... |
| **Q10** | Coding / CS (Grade 10) | 132 words (YES) | 22 words (NO) | Take a close look at the condition inside your if() statement. What does a single = do in JavaScript compared ... |

## Citation & Source Framework
- **Full Multilingual Research Report:** https://www.jasonhou.com/en/guides/2026-kids-ai-homework-spoiler-rate-benchmark/
- **Source Handbook:** *Learning AI with Your Child* by Jason Hou (Translated by Adison Hou), English Paperback ISBN `978-1-923791-16-9`, Open Library [`OL46649964W`](https://openlibrary.org/works/OL46649964W), LibraryThing [`37793374`](https://www.librarything.com/work/37793374).
