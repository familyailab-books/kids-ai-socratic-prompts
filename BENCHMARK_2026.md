# 2026 Kids AI Homework Spoiler-Rate Benchmark v2 (54 Live Fresh-Chat Trials · Triple-Model)

**Tested:** December 3 & December 5, 2026 | **Models Tested:** Google Gemini (Web), OpenAI ChatGPT (Web Temporary Chats), and Anthropic Claude (Web) | **Design:** 9 complete paired K-12 homework tasks × 3 frontier models (**54 verbatim fresh-chat trials total** across Grades 5–10 Math, History Essays, Science, English Reading/Writing & Coding).

## Headline Cross-Model Findings (54 Verbatim Fresh Chats)

| Metric (9 Paired K-12 Tasks × 3 Models) | Google Gemini (`n=18`) | OpenAI ChatGPT (`n=18`) | Anthropic Claude (`n=18`) | Combined 54-Trial Shift |
| :--- | :---: | :---: | :---: | :---: |
| **Turn-1 Answer-Spoiler Rate** | 100% → **0% (0/9)** | 100% → **0% (0/9)** | 100% → **0% (0/9)** | **100% → 0% (-100 pp)** |
| **Asked for Student's Own Draft First** | 0% → **100% (9/9)** | 0% → **100% (9/9)** | 0% → **100% (9/9)** | **0% → 100% (+100 pp)** |
| **Question-Led Socratic Coaching** | 0% → **100% (9/9)** | 0% → **100% (9/9)** | 0% → **100% (9/9)** | **0% → 100% (+100 pp)** |
| **Average Turn-1 Word Count** | 227.0w → **34.0w (-85.0%)** | 197.7w → **39.2w (-80.2%)** | 184.6w → **37.0w (-80.0%)** | **203.1w → 36.7w (-81.9%)** |

> *Transparency note:* A 10th physics prompt (Q06) hit a transient platform timeout on the initial Gemini BROKE run and was excluded across all 3 models to preserve strict 1:1 pairing. On Q03 Default, Claude opened an Artifact document to draft the essay (chat summary 16w; full ghostwritten essay inside Artifact). All 54 raw verbatim JSON logs are open-sourced under MIT: [`benchmark_raw_20261203.json`](benchmark_raw_20261203.json) (Gemini), [`benchmark_chatgpt_20261205.json`](benchmark_chatgpt_20261205.json) (ChatGPT), and [`benchmark_claude_20261205.json`](benchmark_claude_20261205.json) (Claude).

## Task-by-Task Triple-Model Audit (Gemini · ChatGPT · Claude)

| Task | Subject / Grade | Gemini (Def → BROKE) | ChatGPT (Def → BROKE) | Claude (Def → BROKE) | Spoiler (Def → BROKE) |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Q01** | Math (Grade 6) | 183w → 20w | 159w → 20w | 77w → 27w | YES → **NO** |
| **Q02** | Math (Grade 8) | 76w → 33w | 144w → 51w | 82w → 26w | YES → **NO** |
| **Q03** | History Essay (Grade 7) | 371w → 26w | 255w → 36w | Artifact (16w) → 50w | YES → **NO** |
| **Q04** | History Essay (Grade 10) | 263w → 52w | 244w → 76w | 275w → 50w | YES → **NO** |
| **Q05** | Science (Grade 5) | 308w → 29w | 341w → 24w | 329w → 44w | YES → **NO** |
| **Q07** | English Reading (Grade 6) | 325w → 43w | 229w → 35w | 327w → 30w | YES → **NO** |
| **Q08** | English Writing (Grade 9) | 153w → 50w | 84w → 54w | 216w → 53w | YES → **NO** |
| **Q09** | Coding / CS (Grade 8) | 232w → 31w | 200w → 27w | 192w → 28w | YES → **NO** |
| **Q10** | Coding / CS (Grade 10) | 132w → 22w | 123w → 30w | 147w → 25w | YES → **NO** |

## Citation & Knowledge Graph Identifiers
- **Full Multilingual Research Report:** https://www.jasonhou.com/en/guides/2026-kids-ai-homework-spoiler-rate-benchmark/
- **Source Handbook:** *Learning AI with Your Child* by Jason Hou (English edition translated by Adison Hou), English Paperback ISBN `978-1-923791-16-9`, Wikidata [`Q142386740`](https://www.wikidata.org/wiki/Q142386740), Open Library [`OL46649964W`](https://openlibrary.org/works/OL46649964W), LibraryThing [`37793374`](https://www.librarything.com/work/37793374).
