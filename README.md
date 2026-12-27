# SemanticShield

**A Stateful, Math-Consistent Egress Proxy for Multi-Turn LLM Privacy**

*B.Tech Computer Science & Engineering (Specialization in Cloud Computing & Automation) — 4th Semester Project Exhibition & Research/IP Prototype*

[![Repository](https://img.shields.io/badge/GitHub-Parthzh%2FSemanticShield-181717?logo=github)](https://github.com/Parthzh/SemanticShield)
[![Team](https://img.shields.io/badge/Team-5%20Members%20(Owner%20%2B%204%20Collaborators)-0A66C2)](#team-structure--workstreams)
[![Stack](https://img.shields.io/badge/Stack-FastAPI%20%7C%20GLiNER%20%7C%20Redis%207%20%7C%20Chrome%20MV3%20%7C%20React%20%2B%20Vite-2EA44F)](#technology-stack)

---

> ### 🤖 FOR EVERY AI AGENT READING THIS REPO — READ THIS FIRST
>
> You are working inside a **shared group repository** owned by **Parth (`@Parthzh`)** with **4 collaborators (5 members total)**. Each member may run their own AI coding agent against this repo.
>
> **Before you change ANY file or run ANY code change, follow this checklist in order:**
> 1. **Identify your human owner:** Check [`TEAM.md`](./TEAM.md). If you do not know *which teammate* you belong to (name, GitHub handle, assigned track/sub-module), **ask the user before editing code**.
> 2. **Sync before editing (mandatory):**
>    ```bash
>    git fetch origin
>    git status
>    git log -n 10 --oneline --all --graph
>    git pull --rebase origin main
>    ```
>    Never start work on a stale copy of the repo. If teammates pushed new commits, integrate and inspect them first.
> 3. **Read the shared state:**
>    - Read [`AGENTS.md`](./AGENTS.md) for the full agent operating contract.
>    - Read [`AGENT_WALL.md`](./AGENT_WALL.md) to see what every other teammate's agent just did, is currently touching, and plans to do next (avoid file collisions!).
>    - Read [`NOTES.md`](./NOTES.md) for any additional free-form working notes.
>    - Read [`ARCHITECTURE.md`](./ARCHITECTURE.md) for visual diagrams, real-time flow, and the math/privacy theory.
> 4. **Update the wall after EVERY step:** Append a structured entry to [`AGENT_WALL.md`](./AGENT_WALL.md) recording: **timestamp, human owner, agent ID/model, branch/commit, track, what you did exactly, files touched, sync check, blockers/handoffs, and next plan**.
> 5. **Sync back immediately:** Commit atomically with clear messages, pull-rebase again if `origin` moved, and push so every other member's agent stays synchronized. **Never force-push (`git push --force`) to `main`.**

---

## 1. What Is SemanticShield?

**SemanticShield** is a cloud-native, **dual-mode privacy engine** backed by a single **FastAPI + GLiNER2-PII + Redis 7** core. It protects both:

1. **Everyday browser AI users (`chatgpt.com` & `gemini.google.com`)** via a **Chrome Extension (Manifest V3)** — works directly inside the normal Gemini/ChatGPT UI with **no API key needed** and no page refresh.
2. **Developer & enterprise apps** via an **OpenAI-compatible egress API proxy** (`POST /v1/chat/completions`, one-line `base_url` swap).

Alongside them, a **React (Vite) + Tailwind CSS Live X-Ray & Benchmark Dashboard** visualizes the Redis quasi-identifier graph, real-time $R_{\text{session}}$ risk gauge, before/after payloads, and benchmark metrics over WebSockets (`/ws/telemetry`), and acts as a reliable fallback demo playground.

*(Note: The original `.docx` proposal specifies Streamlit for the exhibition UI; the team upgraded the UI layer to **React (Vite) + Tailwind CSS** plus a **Chrome MV3 Extension** for richer real-time graph visualization and direct protection on consumer AI sites.)*

Traditional DLP/privacy proxies suffer from **two critical failures**:

1. **Broken Analytical & Mathematical Utility:** Replacing numbers with `[REDACTED]` or random synthetic values breaks ratios, margins, percentages, and comparative reasoning.
2. **Multi-Turn Emergent ("Mosaic") Leakage:** Stateless single-turn guardrails inspect prompts in isolation. Across multiple turns, harmless quasi-identifiers accumulate into a unique fingerprint:
   - *Turn 1:* City = `Zurich`
   - *Turn 2:* Headcount ≈ `420`
   - *Turn 3:* Domain = `Core-Banking / FinTech` (launched Q3)
   - *Result:* Together, these uniquely identify the organization even though no single prompt triggers standard PII detectors.

### Two Core Innovations

| Innovation | Name | Mechanism | Result |
| :--- | :--- | :--- | :--- |
| **Innovation A** | **Relationship-Preserving & Math-Consistent Substitution** | Bijective categorical aliases (`Apex Corp` → `Organization_A`) + linear scaling of sensitive quantities by a secret per-session scalar key $k$: $x' = k \cdot x$. Restored on egress via $x = x' / k$. | Ratios ($x'_1/x'_2 = x_1/x_2$) and percentage changes remain **100% invariant** while raw values never leave the trust boundary. |
| **Innovation B** | **Multi-Turn Emergent Leakage Session Vault** | TTL-bound in-memory **Redis 7** session vault storing an ephemeral quasi-identifier graph across turns. Computes cumulative re-identification risk $R_{\text{session}} = 1 - \prod (1 - w_i \cdot C_i)$. | Automatically triggers **semantic generalization** (e.g., `Zurich` → `Central European City`, `420` → `~400–500`) before exposure crosses the safety threshold. |

---

## 2. How the App Works in Real Time

```mermaid
flowchart TB
    Ext["Chrome Extension (MV3)<br/>Inline on gemini.google.com & chatgpt.com<br/>(No API key needed)"]
    SDK["Client App / LLM SDK<br/>POST /v1/chat/completions + Session-ID"]

    subgraph Core["SemanticShield Backend (FastAPI + GLiNER2-PII + Redis 7)"]
        S1["Stage 1: Ingress & Session Lookup<br/>Hydrate session state from Redis 7"]
        S2["Stage 2: Local Entity & Quantity Extraction<br/>GLiNER2-PII (CPU) + Regex (preserve dates/versions/HTTP codes)"]
        S3["Stage 3: Multi-Turn Leakage Vault (Innovation B)<br/>Update graph, compute R_session, generalize if > threshold"]
        S4["Stage 4: Math-Consistent Substitution (Innovation A)<br/>Bijective aliases + x' = k · x"]
        S5["Stage 5: Egress Restoration<br/>Un-scale x = x' / k + restore canonical names"]
    end

    LLM["External LLM<br/>(Gemini / ChatGPT Web or Cloud API)"]
    Dash["React (Vite) + Tailwind Dashboard<br/>Live Mosaic Graph, Risk Gauge,<br/>Benchmarks & Fallback Playground<br/>(WebSocket /ws/telemetry)"]

    Ext -->|"POST /v1/sanitize"| S1
    SDK -->|"POST /v1/chat/completions"| S1
    S1 --> S2 --> S3 --> S4
    S4 -->|"Sanitized + Scaled"| LLM
    LLM -->|"Raw Math / Reply"| S5
    S5 -->|"Restored Exact Output"| SDK
    S5 -.->|"POST /v1/restore (in-place UI swap)"| Ext
    Core -.->|"Live Telemetry Stream"| Dash
```

For full sequence diagrams, the **Browser Extension UX flow**, **deployment model comparison** (API Proxy vs. Extension vs. corporate TLS MITM), the Redis vault schema, the math proof, and the multi-agent Git sync flow, see **[`ARCHITECTURE.md`](./ARCHITECTURE.md)**.

---

## 3. Repository Map

| File | Purpose |
| :--- | :--- |
| [`README.md`](./README.md) | This file — primary onboarding & context document for humans and AI agents |
| [`AGENTS.md`](./AGENTS.md) | Auto-read operating contract for every AI agent working in this repository |
| [`AGENT_WALL.md`](./AGENT_WALL.md) | Shared communication wall — every agent posts what it did, files touched, plan, and handoffs |
| [`NOTES.md`](./NOTES.md) | Clean blank collaborative notes document for exact step-by-step notes |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | Deep-dive visual Mermaid diagrams, real-time flow, and underlying math & privacy theory |
| [`TEAM.md`](./TEAM.md) | Team roster (Owner + 4 collaborators) mapped to the 4 engineering tracks |
| [`SemanticShield - 4th Semester Project Proposal.docx`](./SemanticShield%20-%204th%20Semester%20Project%20Proposal.docx) | Original 4th-semester project proposal source document (unchanged) |
| [`SemanticShield_Team_Briefing.pptx`](./SemanticShield_Team_Briefing.pptx) | Visual Zoom briefing deck explaining architecture, extension flow, agent workflow & roadmap |

---

## 4. Technology Stack

| Layer | Selected Technology | Justification |
| :--- | :--- | :--- |
| **Proxy & API Gateway** | Python 3.11 / FastAPI / Uvicorn | Native async I/O, low latency, OpenAI-compatible `/v1/chat/completions`, plus `/v1/sanitize`, `/v1/restore`, and WebSocket `/ws/telemetry` |
| **Local NER Engine** | GLiNER (`gliner_small` / GLiNER2-PII) | Compact bidirectional encoder, <50ms CPU inference, zero external network calls (no local LLM server required) |
| **Session State Store** | Redis 7 (In-Memory KV) | Sub-ms retrieval, native hashes for graph tracking, automatic TTL expiration |
| **Browser Client** | Chrome Extension (Manifest V3) | Direct inline protection on `gemini.google.com` & `chatgpt.com` — zero API keys, in-place UI restoration |
| **Exhibition & Analytics UI** | React (Vite) + Tailwind CSS | Full design control, real-time interactive mosaic graph (`React Flow` / `D3`), risk gauge & benchmark charts (`Recharts`), fallback demo playground *(upgraded from Streamlit)* |
| **Infrastructure** | Docker / Docker Compose / Kubernetes (HPA) | Stateless proxy pods + Redis cluster for horizontal autoscaling |

---

## 5. Evaluation Targets & Benchmarks

| Axis | Target | Baseline / Method |
| :--- | :--- | :--- |
| **Privacy & Mosaic Recall** | **> 95%** PII & multi-turn mosaic catch | 50 synthetic multi-turn enterprise profiles vs. Microsoft Presidio + regex |
| **Downstream Math Accuracy** | **100% Arithmetic Parity** ($\Delta = 0.00\%$) | Absolute relative error on compound growth, margins, and ratios |
| **Proxy Latency Overhead** | **50–150 ms** added end-to-end (<100 ms ingress/egress target) | Asynchronous wall-clock profiling via `cProfile` / `pytest` |

### Regulatory Alignment
- **India DPDP Act** & **EU GDPR**: Configurable Redis TTL policies permanently delete transformation maps and quasi-identifier graphs when sessions end or expire, enforcing storage limitation.

---

## 6. Intellectual Property & Novelty Claims

1. **Claim 1 — Math-Consistent Reversible Proxy Obfuscation:** Inline proxy injection of an ephemeral secret linear scalar $k$ with context-sensitive numeric filtering, preserving scale invariance for remote LLM arithmetic.
2. **Claim 2 — Stateful Cross-Turn Emergent Leakage Vault:** In-memory TTL-bound graph schema tracking distributed quasi-identifiers across multi-turn prompts and applying dynamic taxonomic generalization above a risk threshold.

---

## 7. Team Structure & Workstreams

The original proposal defines **4 core engineering tracks**. With **5 total members** (`@Parthzh` + 4 collaborators), members collaborate across these 4 tracks. Claim your slot and register your agent in **[`TEAM.md`](./TEAM.md)**.

| Track | Proposal Role | Core Scope |
| :--- | :--- | :--- |
| **Track 1** | Cloud Gateway & Streaming | FastAPI core (`/v1/chat/completions`, `/v1/sanitize`, `/v1/restore`, `/ws/telemetry`), upstream connectors, streaming de-aliasing, Docker/K8s |
| **Track 2** | Local NLP & Math Engine | GLiNER2-PII local CPU inference, context-aware regex filters (preserving dates/versions/codes), Innovation A scalar engine & un-scaling parser |
| **Track 3** | Session Vault & Risk Scoring | Redis 7 schema, encryption & TTL policy, Innovation B quasi-identifier graph, $R_{\text{session}}$ scoring, dynamic taxonomic generalization |
| **Track 4** | Browser Extension, Web Dashboard & Benchmarking | Chrome Extension (MV3) for Gemini/ChatGPT, React (Vite) + Tailwind live X-Ray & benchmark dashboard, 50-profile synthetic dataset, Presidio baseline comparison, latency profiling |

---

## 8. 12-Week Implementation Roadmap (Updated with Full Architecture)

Every phase reflects the finalized **FastAPI Core + GLiNER2-PII + Redis 7 + Chrome MV3 Extension + React (Vite) Dashboard** plan:

| Phase | Timeline | Core Deliverables | Verification Milestone |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation & Contracts** | Weeks 1–3 | FastAPI proxy skeleton (`/v1/chat/completions`, `/v1/sanitize`, `/v1/restore`, `/ws/telemetry`, `/health`); Redis 7 + Docker Compose; upstream LLM connector + mock mode; Chrome MV3 extension skeleton (`selectors.js`); React (Vite) + Tailwind dashboard skeleton; shared JSON/Redis/WS contract | Prompt pass-through with active Redis session tracking + MV3/Dashboard connected to `/health` & `/ws/telemetry` |
| **Phase 2: NLP & Math Engine (Innovation A)** | Weeks 4–6 | GLiNER2-PII CPU deployment (no GPU/LLM server); context-aware regex filters (preserving dates, versions, HTTP codes); bijective entity aliaser; linear scalar engine ($x' = k \cdot x$) & un-scaling parser ($x = x' / k$); wire both API proxy and `/v1/sanitize` + `/v1/restore` | 100% round-trip arithmetic parity ($\Delta = 0.00\%$) on obfuscated numbers across both API & extension modes |
| **Phase 3: Session Vault & Live Telemetry (Innovation B)** | Weeks 7–9 | Redis 7 encrypted state schema & DPDP/GDPR TTL policies; multi-turn quasi-identifier graph; noisy-OR $R_{\text{session}}$ scoring; dynamic taxonomic generalization; live WebSocket push to React (Vite) mosaic node graph & risk gauge; MV3 per-chat `Session-ID` tracking | Automatic generalization on multi-turn mosaic test prompts + real-time graph updates visible in React dashboard |
| **Phase 4: Extension Polish, Benchmarks & Exhibition** | Weeks 10–12 | Chrome MV3 inline UX on `gemini.google.com` & `chatgpt.com` (Clean Mode + `[View masked]` Inspector Mode + smooth streaming restore); React (Vite) benchmark charts (50-profile suite vs. Presidio/regex) & fallback chat playground; latency optimization (50–150 ms); DPDP/GDPR TTL expiry demo; patent & paper drafting | Live side-by-side exhibition demo: Gemini/ChatGPT + MV3 Extension on left, React X-Ray Dashboard on right |

### Planned Repository Layout (Next Step — Phase 1 Scaffold)

```text
SemanticShield/
├── backend/       # Track 1 (FastAPI, WS, upstream) + Track 2 (GLiNER, regex, math) + Track 3 (Redis, risk graph)
├── extension/     # Track 4 — Chrome Manifest V3 extension (content scripts, selectors.js, popup, Clean/Inspector UX)
├── dashboard/     # Track 4 — React (Vite) + Tailwind CSS live X-Ray graph, risk gauge, benchmarks & fallback playground
├── benchmarks/    # Track 4 — 50-profile synthetic multi-turn dataset, Presidio baseline & latency profiler
├── infra/         # Track 1 — Docker Compose (FastAPI + Redis 7), Dockerfiles, K8s HPA manifests, .env.example
└── docs / root    # README.md, AGENTS.md, AGENT_WALL.md, NOTES.md, ARCHITECTURE.md, TEAM.md, .pptx, .docx
```

---

## 9. Group Git & Agent Sync Workflow

1. **Before touching anything:**
   ```bash
   git fetch origin
   git status
   git log -n 10 --oneline --all --graph
   git pull --rebase origin main
   ```
2. **Coordinate ownership:** Check [`AGENT_WALL.md`](./AGENT_WALL.md) — do not simultaneously edit the same file another teammate's agent has marked `IN PROGRESS`.
3. **Work on focused changes** (or short-lived feature branches named `track<N>/<github-handle>/<short-topic>` merged cleanly via PR or fast sync).
4. **Update [`AGENT_WALL.md`](./AGENT_WALL.md)** after every meaningful step (and [`NOTES.md`](./NOTES.md) for detailed working notes).
5. **Commit & push immediately:**
   ```bash
   git add <specific-files>
   git commit -m "[track-X][@handle] Concise summary of change"
   git pull --rebase origin main
   git push origin main   # or your feature branch
   ```
   If a merge conflict occurs (especially in `AGENT_WALL.md`), **preserve both teammates' entries** chronologically — never overwrite or drop another member's update.
