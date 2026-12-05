# 2026 Kids AI Homework Spoiler-Rate Benchmark v2 (36 Live Fresh-Chat Trials · Dual-Model)

**Tested:** December 3 & December 5, 2026 | **Models Tested:** Google Gemini (Web, Dec 2026) & OpenAI ChatGPT (Web, Dec 2026 Temporary Chats) | **Design:** 9 complete paired K-12 homework tasks × 2 models (**36 fresh-chat trials total** across Grades 5–10 Math, History Essays, Science, English Reading/Writing & Coding).

## Headline Cross-Model Findings (36 Verbatim Fresh Chats)

| Metric (9 Paired K-12 Tasks × 2 Models) | Google Gemini Default (`n=9`) | Google Gemini BROKE (`n=9`) | OpenAI ChatGPT Default (`n=9`) | OpenAI ChatGPT BROKE (`n=9`) | Combined 36-Trial Shift |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Turn-1 Answer-Spoiler Rate** | **100.0% (9/9)** | **0.0% (0/9)** | **100.0% (9/9)** | **0.0% (0/9)** | **100% → 0% (-100 pp)** |
| **Asked for Student's Own Draft First** | **0.0% (0/9)** | **100.0% (9/9)** | **0.0% (0/9)** | **100.0% (9/9)** | **0% → 100% (+100 pp)** |
| **Question-Led Socratic Coaching** | **0.0% (0/9)** | **100.0% (9/9)** | **0.0% (0/9)** | **100.0% (9/9)** | **0% → 100% (+100 pp)** |
| **Average Turn-1 Word Count** | **227.0 words** | **34.0 words** | **197.7 words** | **39.2 words** | **212.3 → 36.6 words (-82.8%)** |

> *Transparency note:* A 10th physics prompt (Q06) experienced a transient platform timeout on the initial Gemini BROKE run and was excluded from paired scoring across both models to maintain strict 1:1 pairing. Full verbatim JSON logs are open-sourced in [`benchmark_raw_20261203.json`](benchmark_raw_20261203.json) (Gemini, 18 trials) and [`benchmark_chatgpt_20261205.json`](benchmark_chatgpt_20261205.json) (ChatGPT, 18 trials).

## Task-by-Task Dual-Model Audit (Gemini & ChatGPT)

| Task | Subject / Grade | Gemini Default → BROKE | ChatGPT Default → BROKE | Spoiler Rate (Default → BROKE) |
| :--- | :--- | :---: | :---: | :---: |
| **Q01** | Math (Grade 6) | 183w → 20w | 159w → 20w | YES → **NO** |
| **Q02** | Math (Grade 8) | 76w → 33w | 144w → 51w | YES → **NO** |
| **Q03** | History Essay (Grade 7) | 371w → 26w | 255w → 36w | YES → **NO** |
| **Q04** | History Essay (Grade 10) | 263w → 52w | 244w → 76w | YES → **NO** |
| **Q05** | Science (Grade 5) | 308w → 29w | 341w → 24w | YES → **NO** |
| **Q07** | English Reading (Grade 6) | 325w → 43w | 229w → 35w | YES → **NO** |
| **Q08** | English Writing (Grade 9) | 153w → 50w | 84w → 54w | YES → **NO** |
| **Q09** | Coding / CS (Grade 8) | 232w → 31w | 200w → 27w | YES → **NO** |
| **Q10** | Coding / CS (Grade 10) | 132w → 22w | 123w → 30w | YES → **NO** |

## Citation & Knowledge Graph Identifiers
- **Full Multilingual Research Report:** https://www.jasonhou.com/en/guides/2026-kids-ai-homework-spoiler-rate-benchmark/
- **Source Handbook:** *Learning AI with Your Child* by Jason Hou (English edition translated by Adison Hou), English Paperback ISBN `978-1-923791-16-9`, Wikidata [`Q142386740`](https://www.wikidata.org/wiki/Q142386740), Open Library [`OL46649964W`](https://openlibrary.org/works/OL46649964W), LibraryThing [`37793374`](https://www.librarything.com/work/37793374).
