# Liverpool 7-0 Manchester United: Multi-Dimensional Audience & Sentiment Analysis (2023-2026)

End-to-end NLP sentiment, stance, and sarcasm analysis of **15,627 YouTube comments** collected from the official Liverpool FC highlights video (`iBuTEywEQ6U`) for the March 5, 2023 North West Derby[cite: 1, 6].

Instead of relying on lexicon-based sentiment tools that get fooled by fake praise (such as *"what a masterclass from De Gea"*), this project runs a **local open-weight LLM (`qwen3:8b` via Ollama)** paired with deterministic regex guardrails and a multi-pass edge-case audit[cite: 1, 3, 10].

---

## Key Highlights

- **Dataset Scale:** 15,627 comments (13,647 top-level threads and 1,980 replies) spanning from match night (**March 5, 2023**) through **November 29, 2026**[cite: 1, 7].
- **Global Reach:** 14,155 unique author channels mapped via YouTube Data API v3, uncovering **107 author countries** (1,814 geotagged accounts led by ID, US, IN, GB, EG, and RU)[cite: 1, 7].
- **Self-Deprecating Sarcasm Multiplier:** In the Manchester United camp (`support mu`), sarcastic self-deprecation averaged **12.15 likes**, which is **4.3x higher** than non-sarcastic MU complaints (**2.83 likes**) and **19.4x higher** than rival mocking sarcasm (**0.63 likes**).
- **Two Faces of Winning:** Liverpool supporters (`44.67%` of volume) split between genuine celebration (**56.45% positive**, **13.93 mean likes**) and mocking United (**42.51% negative**, **25.64% sarcasm**, **0.63 mean likes**).
- **The "Ghost of Ronaldo" Effect:** Mohamed Salah led entity mentions (**1,040 mentions**, `+0.514` sentiment), followed closely by Cristiano Ronaldo (**951 mentions**, `-0.225` sentiment, `32.49%` sarcasm) despite not playing in the match.
- **Long-Tail Digital Museum:** **65.4%** of comments arrived in the first 24 hours, while **1,936 comments (12.39%)** were posted more than 30 days later across 2024, 2025, and 2026 as neutral revisit traffic (`60.02%` neutral)[cite: 1].

---

## Pipeline Architecture

1. **Data Acquisition (`YouTube Data API v3`)**
   - Recursive scraping of `commentThreads().list` and `get_all_replies()` to preserve parent-reply context (`parent_text`).
   - Batch channel enrichment (`channels().list`) to extract `author_country`[cite: 7].
2. **Local LLM Classification (`Ollama + qwen3:8b`)**
   - Structured JSON output (`format: "json"`, `think: False`, `temperature: 0.0`) producing five columns per comment: `sentiment`, `sentiment_score` (`-1.0` to `1.0`), `stance` (`support liverpool`, `support mu`, `neutral`), `stance_confidence` (`0.0` to `1.0`), and `is_sarcasm`[cite: 1, 8].
   - Thread-pooled batching with auto-checkpointing to resume safely if interrupted[cite: 1, 8].
3. **Iterative Prompt Refinement & Edge-Case Audit**
   - **V1 to V2 Refinement:** Separated internal MU fan frustration (`we/our club`, `Glazers out`, `De Gea`) from rival mockery (`7up`, `Ten Hag masterclass`)[cite: 1, 9].
   - **Multilingual Slang Mapping:** Handled English, Indonesian (`Ipul`, `Emyu`), Korean (`맹구`), Spanish, Portuguese, and Arabic banter[cite: 1, 13].
   - **Deterministic & LLM Audit:** Flagged suspicious short negative comments (e.g., bare player names like `"M salah"`), long off-topic replies, and low-confidence rows (`< 0.70`), correcting **439 misclassifications** into `MU vs Liverpool 7-0 Sentiment_Clean.csv` plus manual outlier calibration[cite: 1].
   - **Extended 8-Trap Guardrails:** Additional audit pipeline documented in the notebook and PDF report covering bare scores/timestamps, third-party rival fans (Real Madrid, Arsenal, Man City), author-level stance consistency, and the 2022/23 season context[cite: 1, 10].
4. **4-Phase Exploratory & Aspect-Based Analysis**
   - Phase 1: Data quality assurance, duplicate checks, score integrity validation (`0` inconsistencies across 15,627 rows)[cite: 1].
   - Phase 2: Stance vs. sentiment cross-tabs, engagement weighting, sarcasm impact, and echo-chamber reply matrix[cite: 1].
   - Phase 3: Temporal emotional decay across 6 post-match windows (`0-6h` to `>30d`) and yearly trends (2023-2026)[cite: 1].
   - Phase 4: Unigram discovery, 35-entity Aspect-Based Sentiment Analysis (ABSA), segment bigrams/trigrams, and country-level comparison[cite: 1].

---

## Core Metrics Summary

| Stance | Comments | Share (%) | Avg Sentiment | Sarcasm Rate (%) | Total Likes | Mean Likes |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `neutral` | 7,457 | 47.72% | +0.179 | 0.11% | 26,649 | 3.57 |
| `support liverpool` | 6,980 | 44.67% | +0.171 | 25.64% | 73,438 | 10.52 |
| `support mu` | 1,190 | 7.62% | -0.667 | 3.28% | 3,731 | 3.14 |

*Note on source selection:* Comments were collected from the official Liverpool FC channel because it generated the highest engagement volume for this match. As a result, a high `support liverpool` share is expected, making the **1,190 MU fan comments** on a rival channel a notable behavioral sample[cite: 1, 5].

---

## Top Narrative Findings

- **Asymmetric Scapegoating:**
  - Rival Liverpool banter targeted **Harry Maguire** (`55.56%` sarcasm, `-0.609` sentiment, despite not playing), **Erik ten Hag** (`46.60%` sarcasm, `-0.556`), and **Casemiro** (`44.00%` sarcasm, `-0.436`)[cite: 1].
  - Internal MU fan frustration targeted ownership and on-pitch leaders with genuine, non-sarcastic anger: **Glazers** (`71.4%` MU share, `-0.657`), **David de Gea** (`59.8%` MU share, `-0.654`), **Luke Shaw** (`54.5%` MU share, `-0.409`), and **Marcus Rashford** (`52.2%` MU share, `-0.572`)[cite: 1].
- **Cross-Stance Respect:** The most-liked MU comment (`646 likes`, `@iradhirawan`) was a respectful concession praising Mohamed Salah's fourth goal[cite: 1, 18].
- **Echo Chambers in Reply Threads:** `56.8%` of replies to Liverpool parent comments (`655 / 1,153`) came from fellow Liverpool fans, while MU fans replied only `51` times (`4.4%`)[cite: 1].

---

## Dashboard Preview

![4-Panel Dashboard](images/dashboard_4_panel.png)

For the full 32-page data journalism report and visual walkthrough, see [`reports/Analisis Sentimen Liverpool 7-0 Manchester United.pdf`](reports/Analisis%20Sentimen%20Liverpool%207-0%20Manchester%20United.pdf)[cite: 2].

---

## How to Run Locally

### 1. Clone the repository
```bash
git clone [https://github.com/raiffaza/liverpool-7-0-man-united-nlp-audit.git](https://github.com/raiffaza/liverpool-7-0-man-united-nlp-audit.git)
cd liverpool-7-0-man-united-nlp-audit
