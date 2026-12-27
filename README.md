# SemanticShield

**A Stateful, Math-Consistent Egress Proxy for Multi-Turn LLM Privacy**

*B.Tech Computer Science & Engineering (Specialization in Cloud Computing & Automation) — 4th Semester Project Exhibition & Research/IP Prototype*

[![Repository](https://img.shields.io/badge/GitHub-Parthzh%2FSemanticShield-181717?logo=github)](https://github.com/Parthzh/SemanticShield)
[![Team](https://img.shields.io/badge/Team-15%20Members%20(Owner%20%2B%2014%20Collaborators)-0A66C2)](#team-structure--workstreams)
[![Stack](https://img.shields.io/badge/Stack-FastAPI%20%7C%20GLiNER%20%7C%20Redis%207%20%7C%20Streamlit-2EA44F)](#technology-stack)

---

> ### 🤖 FOR EVERY AI AGENT READING THIS REPO — READ THIS FIRST
>
> You are working inside a **shared group repository** owned by **Parth (`@Parthzh`)** with **14 collaborators (15 members total)**. Each member may run their own AI coding agent against this repo.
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

**SemanticShield** is a cloud-native, OpenAI-compatible API egress proxy placed transparently between client applications and external commercial LLM providers (OpenAI, Google Gemini, Anthropic Claude, etc.). Clients simply point their SDK base URL to the proxy (e.g., `https://proxy.internal/v1`).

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
    Client["Client Application<br/>(POST /v1/chat/completions + Session-ID)"]
    S1["Stage 1: Ingress Interception & Session Lookup<br/>FastAPI Gateway hydrates encrypted session state from Redis 7"]
    S2["Stage 2: Local Entity & Quantity Extraction<br/>GLiNER2-PII (CPU, in-process) + Deterministic Regex (preserve dates/versions/HTTP codes)"]
    S3["Stage 3: Multi-Turn Emergent Leakage Vault (Innovation B)<br/>Update quasi-identifier graph in Redis<br/>Compute R_session = 1 - Π(1 - w_i · C_i)<br/>Generalize if R_session > threshold"]
    S4["Stage 4: Math-Consistent Transformation (Innovation A)<br/>Bijective aliasing + Linear scaling: x' = k · x"]
    LLM["Upstream External LLM<br/>(OpenAI / Gemini / Claude)<br/>Sees only aliases & scaled quantities"]
    S5["Stage 5: Egress Restoration & Delivery<br/>Un-scale values: x = x' / k<br/>Restore canonical entity names from Redis map"]
    Out["Client Output<br/>(Exact, De-redacted Answer)"]

    Client --> S1 --> S2 --> S3 --> S4
    S4 -->|"Obfuscated Payload"| LLM
    LLM -->|"Raw Math / Analytical Output"| S5
    S5 -->|"Restored Exact Result"| Out
```

For full sequence diagrams, the Redis vault schema, the mathematical invariance proof, and the multi-agent Git synchronization flow, see **[`ARCHITECTURE.md`](./ARCHITECTURE.md)**.

---

## 3. Repository Map

| File | Purpose |
| :--- | :--- |
| [`README.md`](./README.md) | This file — primary onboarding & context document for humans and AI agents |
| [`AGENTS.md`](./AGENTS.md) | Auto-read operating contract for every AI agent working in this repository |
| [`AGENT_WALL.md`](./AGENT_WALL.md) | Shared communication wall — every agent posts what it did, files touched, plan, and handoffs |
| [`NOTES.md`](./NOTES.md) | Clean blank collaborative notes document for exact step-by-step notes |
| [`ARCHITECTURE.md`](./ARCHITECTURE.md) | Deep-dive visual Mermaid diagrams, real-time flow, and underlying math & privacy theory |
| [`TEAM.md`](./TEAM.md) | Team roster (Owner + 14 collaborators) mapped to the 4 engineering tracks |
| [`SemanticShield - 4th Semester Project Proposal.docx`](./SemanticShield%20-%204th%20Semester%20Project%20Proposal.docx) | Original 4th-semester project proposal source document |

---

## 4. Technology Stack

| Layer | Selected Technology | Justification |
| :--- | :--- | :--- |
| **Proxy Gateway** | Python 3.11 / FastAPI / Uvicorn | Native async I/O, low latency, OpenAI-compatible REST API |
| **Local NER Engine** | GLiNER (`gliner_small` / GLiNER2-PII) | Compact bidirectional encoder, <50ms CPU inference, zero external network calls |
| **Session State Store** | Redis 7 (In-Memory KV) | Sub-ms retrieval, native hashes for graph tracking, automatic TTL expiration |
| **Infrastructure** | Docker / Docker Compose / Kubernetes (HPA) | Stateless proxy pods + Redis cluster for horizontal autoscaling |
| **Exhibition UI** | Streamlit Live Dual-Inspector | Side-by-side view of raw prompt, masked egress payload, and restored output |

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

The original proposal defines **4 core engineering tracks**. With **15 total members** (`@Parthzh` + 14 collaborators), members are organized into pods across these 4 tracks. Claim your slot and register your agent in **[`TEAM.md`](./TEAM.md)**.

| Track | Proposal Role | Core Scope |
| :--- | :--- | :--- |
| **Track 1** | Cloud Gateway & Streaming | FastAPI gateway, OpenAI-compatible `/v1/chat/completions`, upstream connectors, streaming de-aliasing, Docker/K8s |
| **Track 2** | Local NLP & Math Engine | GLiNER2-PII local CPU inference, context-aware regex filters (preserving dates/versions/codes), Innovation A scalar engine & un-scaling parser |
| **Track 3** | Session Vault & Risk Scoring | Redis 7 schema, encryption & TTL policy, Innovation B quasi-identifier graph, $R_{\text{session}}$ scoring, dynamic taxonomic generalization |
| **Track 4** | Dashboard & Benchmarking | Streamlit dual-inspector UI, 50-profile synthetic dataset, Presidio baseline comparison, latency profiling, exhibition/paper/patent assets |

---

## 8. 12-Week Implementation Roadmap

| Phase | Timeline | Core Deliverables | Verification Milestone |
| :--- | :--- | :--- | :--- |
| **Phase 1: Foundation** | Weeks 1–3 | FastAPI proxy skeleton; Redis integration; upstream API routing | Basic prompt pass-through with active Redis session tracking |
| **Phase 2: Math Engine** | Weeks 4–6 | GLiNER local deployment; Innovation A linear scalar engine & de-scaling parser | Accurate round-trip arithmetic on obfuscated numbers |
| **Phase 3: Session Vault** | Weeks 7–9 | Innovation B multi-turn attribute graph; quasi-identifier scoring; dynamic generalization | Automated generalization on multi-turn mosaic test prompts |
| **Phase 4: Hardening & Exhibition** | Weeks 10–12 | Streamlit live inspector; latency optimization; patent & paper drafting | Live demonstration at 4th Semester Project Exhibition |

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
