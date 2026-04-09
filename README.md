# EduAgent — AI Educational Content Pipeline

A production-quality two-agent system that generates grade-appropriate educational content, reviews it against a structured rubric, and refines it when quality falls short.

---

## Architecture Overview

```
ai_assessment/
├── agents/          # Generator and Reviewer agent implementations
├── config/          # Centralised config + structured logging
├── models/          # Pydantic domain schemas + API response models
├── pipeline/        # Orchestration (AgentPipeline) + decision logic
├── prompts/         # System prompt templates (plain text, version-controlled)
├── services/        # DeepSeek HTTP client with retry + JSON mode
├── ui/              # Streamlit interface
└── utils/           # JSON extraction + semantic validation helpers
```

### Layer Responsibilities

| Layer | Module(s) | Responsibility |
|---|---|---|
| **Config** | `config/config.py`, `config/logger.py` | Environment loading, structured logging |
| **Models** | `models/schemas.py`, `models/responses.py` | Typed contracts between layers |
| **Services** | `services/deepseek_client.py` | HTTP, retry, JSON mode, telemetry |
| **Agents** | `agents/generator_agent.py`, `agents/reviewer_agent.py` | Prompt rendering, LLM calls, response parsing |
| **Pipeline** | `pipeline/agent_pipeline.py`, `pipeline/decision_engine.py` | Orchestration, branching |
| **Utils** | `utils/json_parser.py`, `utils/validators.py` | Defensive parsing + semantic validation |
| **UI** | `ui/app.py` | Streamlit interface, pipeline result display |

---

## Pipeline Flow

```
User Input (grade, topic)
        │
        ▼
┌───────────────┐
│   Generator   │  temperature=0.7  →  explanation + 3–5 MCQs
└───────┬───────┘
        │  GeneratorOutput
        ▼
┌───────────────┐
│   Reviewer    │  temperature=0.2  →  pass|fail + feedback + score
└───────┬───────┘
        │  ReviewerOutput
        ▼
┌───────────────┐
│ DecisionEngine│
└───────┬───────┘
        │
   ┌────┴────────────────┐
   │ status == "fail"    │ status == "pass"
   ▼                     ▼
Generator             Final = initial_output
(+ feedback)
   │
   ▼
refined_output
   │
   ▼
Final = refined_output
```

---

## Agent Design

### Generator Agent

- **Temperature:** 0.7 — allows natural variation in phrasing
- **Prompt strategy:** grade-band vocabulary tables + explicit MCQ rules + example output
- **Refinement mode:** reviewer feedback is injected verbatim into the next prompt
- **Output:** `GeneratorOutput` (Pydantic-validated)

### Reviewer Agent

- **Temperature:** 0.2 — deterministic, consistent critique
- **Prompt strategy:** 5-dimension rubric with explicit point values, pass/fail thresholds
- **Extras:** `quality_score` (0–10) and `confidence` (0–1) for observability
- **Output:** `ReviewerOutput` (Pydantic-validated)

---

## Setup

### Prerequisites

- Python 3.10+
- A [DeepSeek API key](https://platform.deepseek.com/)

### Install

```bash
git clone <repo>
cd ai_assessment
python -m venv .venv
source .venv/bin/activate      # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

### Configure

```bash
cp .env.example .env
# Edit .env and set DEEPSEEK_API_KEY=sk-...
```

### Run

```bash
streamlit run ui/app.py
```

Open [http://localhost:8501](http://localhost:8501).

---

## Environment Variables

| Variable | Default | Description |
|---|---|---|
| `DEEPSEEK_API_KEY` | *(required)* | Your DeepSeek API key |
| `DEEPSEEK_BASE_URL` | `https://api.deepseek.com` | API base URL |
| `DEEPSEEK_MODEL` | `deepseek-chat` | Model name |
| `MAX_RETRIES` | `3` | HTTP retry attempts |
| `REQUEST_TIMEOUT` | `60` | Request timeout in seconds |
| `LOG_LEVEL` | `INFO` | Python logging level |

---

## Design Decisions

**Why separate `DecisionEngine`?**
Branching logic (pass/fail threshold, confidence floor) changes frequently during experimentation. Isolating it means the pipeline orchestrator never needs to be touched when rules evolve.

**Why `temperature=0.2` for the Reviewer?**
Deterministic critique is essential — we need consistent feedback across runs so the refinement signal is reliable. The Generator uses `0.7` to allow natural content variation.

**Why plain-text prompt files?**
Prompts live in `prompts/*.txt`, not in Python strings. This makes them diff-friendly in git, editable by non-engineers, and easy to swap without touching code.

**Why `tenacity` over manual retry loops?**
Exponential back-off with jitter is subtle to implement correctly. `tenacity` is the community standard and keeps the client code clean.

**Why Pydantic v2?**
`model_validator(mode="after")` lets us express cross-field constraints (e.g. answer ∈ options) as part of the schema, not as separate imperative checks.

---

## Future Improvements

- **Streaming UI:** Stream tokens from the Generator in real time using the DeepSeek streaming endpoint.
- **Async pipeline:** Replace `httpx.Client` with `httpx.AsyncClient` and run Generator + Reviewer concurrently on retry.
- **Evaluation dataset:** Build a golden-set of (grade, topic, expected_output) triples and run automated rubric scoring.
- **Prompt versioning:** Add a `prompt_version` field to `PipelineResult` so you can trace which prompt produced which output.
- **Multi-turn refinement:** Allow more than one refinement pass with a configurable max-attempts ceiling.
- **Export:** Add a "Download PDF" button to the UI for classroom distribution.
- **Auth:** Add API key input to the Streamlit sidebar for multi-user deployments.
