# LogIQ — System Design Document

**Project:** Hybrid Log Classification System  
**Stack:** Python · FastAPI · Regex · Sentence Transformers (BERT) · Groq LLM (DeepSeek-R1)  
**Author:** [Your Name]

---

## 1. Problem Statement

Modern software systems generate thousands of log lines per minute across many services. Manually reading logs to triage issues is slow and doesn't scale. Traditional approaches use rigid regex rules — these work for known formats but completely fail on unstructured or novel log messages.

**LogIQ** solves this with a three-tier intelligent pipeline: fast pattern matching for known formats, a trained ML semantic classifier for everything else, and an LLM for logs that require real reasoning (like legacy system messages). The result is a REST API + web UI that takes a raw CSV of logs and returns a labelled, categorised output in seconds.

---

## 2. Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Browser / API Client                         │
│                                                                  │
│         Upload CSV (source, log_message columns)                 │
│              POST /classify/                                     │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                  FastAPI Server  (server.py)                     │
│                                                                  │
│   • Validates CSV schema                                         │
│   • Calls classify(logs) from classify.py                        │
│   • Returns labelled CSV as FileResponse                         │
│   • Serves web UI at GET /                                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│               Orchestrator  (classify.py)                        │
│                                                                  │
│   for each (source, log_message):                               │
│                                                                  │
│     if source == "LegacyCRM"                                    │
│         └──► Tier 3: LLM  (processor_llm.py)                   │
│     else                                                         │
│         ├──► Tier 1: Regex (processor_regex.py)                 │
│         │       └── matched? → return label                     │
│         └──► Tier 2: BERT  (processor_bert.py)   [fallback]    │
└─────────────────────────────────────────────────────────────────┘
         │                  │                      │
         ▼                  ▼                      ▼
   8 regex rules     MiniLM embeddings      Groq API
   (instant)         + LogReg model         DeepSeek-R1-70B
                     (models/*.joblib)      (reasoning LLM)
```

---

## 3. Data Flow

1. **Input** — A CSV with columns `source` (originating system) and `log_message` (raw log text).
2. **Routing** — `classify.py` iterates rows. LegacyCRM logs are flagged for LLM; all others go through Regex → BERT.
3. **Tier 1 (Regex)** — 8 compiled regex patterns cover the most common structured formats (logins, backups, file uploads, account creation). If matched, the label is returned immediately — zero ML overhead.
4. **Tier 2 (BERT)** — `all-MiniLM-L6-v2` encodes the log message into a 384-dim embedding. A pre-trained Logistic Regression model (saved as `.joblib`) predicts the label. If max class probability < 0.5, it returns `Unclassified` to avoid hallucinated labels.
5. **Tier 3 (LLM)** — LegacyCRM logs are sent to Groq's API (DeepSeek-R1-distill-llama-70b). A prompt asks the model to output one of two categories inside `<category>` tags. The response is parsed with a regex — structured output without requiring JSON mode.
6. **Output** — Original CSV rows plus a new `target_label` column, returned as a downloadable CSV. The web UI also renders results with per-row processor attribution (Regex / BERT / LLM).

---

## 4. Classification Labels

| Label | Processor(s) | Description |
|---|---|---|
| Security Alert | BERT | Blocked IPs, intrusion attempts, access escalation |
| User Activity / User Action | Regex, BERT | Logins, logouts, user-initiated events |
| File Operations / System Notification | Regex, BERT | Uploads, backups, reboots, version updates |
| HTTP Status | BERT | API responses with status codes |
| Workflow Error | LLM | Failed LegacyCRM processes, broken workflows |
| Deprecation Warning | LLM | Feature retirement notices in LegacyCRM |
| Critical Error | BERT | System crashes, service failures |
| Unclassified | BERT (low confidence) | Logs below the 50% confidence threshold |

---

## 5. Prompt Design (Tier 3)

The LLM prompt is intentionally narrow — it only handles LegacyCRM, so the label space is just two classes (plus Unclassified). Key decisions:

- **Constrained label space** — asking the model to choose between 2 labels rather than 8 reduces hallucination risk significantly.
- **XML tag extraction** — `<category>...</category>` is easier to parse reliably than JSON and more robust to chain-of-thought reasoning leaking into the output (DeepSeek-R1 uses `<think>` blocks internally).
- **Temperature 0.5** — low enough for consistency, not so low it becomes rigid on edge cases.

---

## 6. Model Training (Tier 2)

The BERT + Logistic Regression model was trained on `synthetic_logs.csv` (~4,500 rows, 9 label classes). Training pipeline:

1. Filter out LegacyCRM rows (handled by LLM)
2. Filter out regex-matchable rows (handled by Tier 1)
3. Encode remaining logs with `all-MiniLM-L6-v2`
4. Train `LogisticRegression(max_iter=1000)` with 70/30 train/test split
5. Serialize with `joblib.dump()` → `models/log_classifier.joblib`

Model accuracy on test set: >90% on well-represented classes.

---

## 7. Trade-offs Considered

| Decision | Alternative | Why this choice |
|---|---|---|
| Three-tier pipeline | Single LLM for everything | Cost + latency. LLM API calls cost ~10–50× more per log than a local model. Regex handles ~30% of logs for free. |
| Confidence threshold (0.5) | Always return top-1 prediction | Avoids confidently wrong labels; `Unclassified` is more honest than a hallucinated category. |
| Source-based LLM routing | Content-based routing | LegacyCRM logs have a fundamentally different structure that regex and BERT don't cover. Source is the cleanest signal. |
| Groq (DeepSeek) over OpenAI | GPT-4o, Claude | Groq offers free-tier inference with ~300 tokens/s — fast enough for batch use without cost concerns. |
| `.joblib` model | Re-training at runtime | Serialized model loads in ~200ms vs. minutes of training. Reproducible, portable. |
| CSV API input/output | JSON API | Log files are naturally tabular. CSV requires no transformation from typical log export tools. |

---

## 8. Limitations & Future Work

- **Batch size** — currently processes one row at a time in the LLM tier; a production version would batch LegacyCRM logs into a single API call.
- **Model staleness** — the Logistic Regression model needs retraining as new log formats emerge; a fine-tuning loop or active learning system would help.
- **No streaming** — results are returned all-at-once; large files (10k+ rows) would benefit from Server-Sent Events for progressive display.
- **LLM latency** — Groq is fast but a file with many LegacyCRM rows still waits for serial API calls; parallelisation with `asyncio.gather` would cut this dramatically.

---

## 9. Why This Approach Works

The three-tier design mirrors how a human expert would approach log triage: first, check the obvious patterns (Regex); if that fails, use learned intuition from examples (BERT); if the log is from a legacy system with unusual language, think it through carefully (LLM). Each tier handles what it's best at — the result is a system that is fast, accurate, and cost-efficient at the same time.
