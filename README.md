# 🪵 LogIQ — Hybrid Log Classification System

> A three-tier AI pipeline that classifies log messages using **Regex → BERT → LLM**, exposed as a FastAPI REST API with a built-in web UI.

![Python](https://img.shields.io/badge/Python-3.9+-blue) ![FastAPI](https://img.shields.io/badge/FastAPI-0.115-green) ![Groq](https://img.shields.io/badge/LLM-Groq%20DeepSeek-orange) ![BERT](https://img.shields.io/badge/ML-MiniLM%20%2B%20LogReg-purple)

---

## 🧠 How the Pipeline Works

```
Incoming Log
     │
     ├─── source == "LegacyCRM" ──────────────────► LLM (Groq / DeepSeek-R1)
     │                                               Workflow Error / Deprecation Warning
     │
     └─── All other sources
               │
               ├──► Tier 1: Regex  ── matched? → return label (instant)
               │
               └──► Tier 2: BERT   ── MiniLM embeddings + Logistic Regression
                                       (fallback for unstructured logs)
```

| Tier | File | When Used | Speed |
|---|---|---|---|
| Regex | `processor_regex.py` | Known patterns (logins, backups, uploads) | ~0ms |
| BERT | `processor_bert.py` | All other non-LegacyCRM logs | ~50ms |
| LLM | `processor_llm.py` | LegacyCRM logs requiring reasoning | ~500ms |

---

## 🚀 Quick Start

### 1. Clone
```bash
git clone https://github.com/YOUR_USERNAME/Log-Classification-System.git
cd Log-Classification-System
```

### 2. Install
```bash
pip install -r requirements.txt
```

### 3. Configure
```bash
cp .env.example .env
# Edit .env and add your GROQ_API_KEY (free at console.groq.com)
```

### 4. Run
```bash
uvicorn server:app --reload
```

Open **http://localhost:8000** — the web UI will load automatically.

---

## 🌐 Web UI

Upload a CSV log file via the browser interface. Results are shown with:
- Color-coded labels per row
- Processor attribution (which tier classified each log)
- Stats bar showing Regex / BERT / LLM breakdown
- Filter by label
- Download classified CSV

---

## 📡 API

### `POST /classify/`

Upload a CSV with `source` and `log_message` columns. Returns a CSV with an added `target_label` column.

```bash
curl -X POST "http://localhost:8000/classify/" \
  -F "file=@resources/test.csv"
```

**Input CSV columns:**
| Column | Description |
|---|---|
| `source` | System that generated the log (e.g. `ModernCRM`, `LegacyCRM`) |
| `log_message` | Raw log text |

**Interactive docs:** http://localhost:8000/docs

---

## 🗂 Project Structure

```
Log-Classification-System/
├── server.py              # FastAPI server + web UI route
├── classify.py            # Orchestration — routes logs through the pipeline
├── processor_regex.py     # Tier 1: Regex pattern matching
├── processor_bert.py      # Tier 2: MiniLM embeddings + Logistic Regression
├── processor_llm.py       # Tier 3: LLM via Groq API (DeepSeek-R1)
├── templates/
│   └── index.html         # Web UI (single-file, no build step)
├── models/
│   └── log_classifier.joblib   # Trained LR model
├── training/
│   ├── log_classification.ipynb # Training notebook
│   └── dataset/synthetic_logs.csv
├── resources/
│   ├── test.csv           # Sample input
│   ├── output.csv         # Sample output
│   └── arch.png           # Architecture diagram
├── requirements.txt
├── .env.example
└── SYSTEM_DESIGN.md       # Architecture & design decisions
```

---

## 🏷 Classification Labels

| Label | Source |
|---|---|
| Security Alert | BERT |
| User Activity / User Action | Regex + BERT |
| System Notification / System Operations | Regex + BERT |
| File Operations | BERT |
| HTTP Status | BERT |
| Workflow Error | LLM |
| Deprecation Warning | LLM |
| Critical Error | BERT |
| Unclassified | BERT (low confidence) |

---

## 📋 Requirements

- Python 3.9+
- Groq API key (free — [console.groq.com](https://console.groq.com))

---

## 📄 License

MIT
