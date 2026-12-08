<div align="center">

# 🧠 Dynamic Neural Network Inference

### *Just enough intelligence. Not one layer more.*

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg?style=for-the-badge&logo=python&logoColor=white)](https://python.org)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.100+-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com)
[![React](https://img.shields.io/badge/React-18+-61DAFB.svg?style=for-the-badge&logo=react&logoColor=black)](https://reactjs.org)
[![SQLite](https://img.shields.io/badge/SQLite-003B57.svg?style=for-the-badge&logo=sqlite&logoColor=white)](https://sqlite.org)
[![Google Gemini](https://img.shields.io/badge/Gemini-API-8E75B2.svg?style=for-the-badge&logo=google&logoColor=white)](https://deepmind.google/technologies/gemini/)

**An adaptive inference system that activates only the neural pathways a query needs.**

[Explore the Code](https://github.com/vishakha2121/dynamic-neural-inference) • [Report Bug](https://github.com/vishakha2121/dynamic-neural-inference/issues) • [Request Feature](https://github.com/vishakha2121/dynamic-neural-inference/issues)

</div>

---

## 📌 The Problem

Deep neural networks are expensive. Every query — whether it's `"Hi"` or `"Explain the difference between quantum and classical computing with real-world examples"` — runs through the exact same stack of layers. 

That means **a one-word input costs the same compute as a paragraph-sized question.** In production systems, this is wasteful: GPU time, latency, energy, and money all scale linearly with the number of inputs, not their difficulty.

## 💡 The Solution

This project explores **conditional computation** — a design philosophy where a neural network dynamically chooses *how much of itself* to execute for each input.

Instead of running all layers all the time, our system runs *just enough*. It is inspired by real research directions like:
- **Mixture-of-Experts (MoE)** — sparse routing to specialized sub-networks.
- **Early-Exit Networks** — stop at an intermediate layer if confidence is high.
- **Adaptive Computation Time (ACT)** — learn when to stop thinking.

---

## ⚙️ How It Works

1. **Complexity Analyzer**: Every incoming query is scored `0.0 – 1.0` based on word count, lexical richness, punctuation, question marks, and the presence of reasoning keywords (`"compare"`, `"explain"`, `"why"`, `"analyze"`).
2. **Dynamic Layer Selector**: The score determines which layers activate:
   - 🟢 **LIGHT** mode (`0.0 – 0.3`): 2 layers (Tokenizer, Output)
   - 🟡 **MEDIUM** mode (`0.3 – 0.7`): 5 layers (Adds Attention, Context, Refinement)
   - 🔴 **HEAVY** mode (`0.7 – 1.0`): All 9 layers (Includes Knowledge Retrieval + Gemini API)
3. **Pipeline Execution**: Only the chosen layers run. Each layer logs its own execution time, giving a per-layer breakdown.
4. **Response & Metadata**: The user gets the AI output, complexity score, layers activated vs. total, time taken vs. static baseline, and compute saved percentage.
5. **Persistent Logging**: Every inference is stored in SQLite for history, stats, and dashboard analytics.

---

## 🏗️ Architecture Flow

```text
[ User Input ]
      │
      ▼
[ React Frontend ] ──(POST /api/infer)──► [ FastAPI Backend ]
                                                │
                                                ▼
                                     [ Complexity Analyzer ]
                                                │
                                                ▼
                                     [ Dynamic Layer Selector ]
                                                │
                   ┌────────────────────────────┴────────────────────────────┐
                   ▼                            ▼                            ▼
             [ LIGHT MODE ]               [ MEDIUM MODE ]              [ HEAVY MODE ]
           (2 Layers Active)            (5 Layers Active)            (All 9 Layers Active)
                   │                            │                            │
                   │                            │                            ├─► [ Gemini API Call ]
                   │                            │                            │
                   └────────────────────────────┴────────────────────────────┘
                                                │
                                                ▼
                                     [ SQLite Database ]
                                     (Logs inference data)
                                                │
                                                ▼
                                     [ JSON Response to UI ]


                                     dynamic-neural-inference/
│
├── 📂 backend/
│   ├── requirements.txt
│   ├── main.py                 # FastAPI app entry point
│   ├── .env                    # API keys (Gitignored)
│   ├── 📂 app/
│   │   ├── core/               # Complexity analyzer, layer selector, Gemini client
│   │   ├── layers/             # 9 simulated neural layers
│   │   ├── models/             # Pydantic schemas & SQLAlchemy DB models
│   │   ├── database/           # SQLite connection & CRUD operations
│   │   └── api/                # API Endpoints (infer, history, stats)
│   └── 📂 data/                # SQLite DB files (auto-generated)
│
├── 📂 frontend/
│   ├── package.json
│   ├── vite.config.js
│   ├── tailwind.config.js
│   ├── index.html
│   └── 📂 src/
│       ├── api/                # Axios API calls
│       ├── components/         # UI components (LayerGrid, ComplexityMeter, etc.)
│       ├── pages/              # Home, Dashboard, About
│       ├── hooks/              # Custom React hooks
│       └── App.jsx
│
└── 📂 docs/                    # Architecture diagrams & screenshots


# Create virtual environment
python -m venv venv

# Activate (Windows)
venv\Scripts\activate
# Activate (Mac/Linux)
source venv/bin/activate