# TEAM.md — Team Roster & Track Assignments (5 Members)

The original proposal defines **4 core engineering tracks**. This repository has **1 project owner (`@Parthzh`) + 4 collaborators (5 members total)**, working across those 4 tracks.

> **Instructions for each member / agent:**
> On your first session, replace a blank row below with your **Name**, **GitHub Handle**, **Track**, **Specific Sub-Module**, and **Agent Tool** (if using one), then commit & log it in [`AGENT_WALL.md`](./AGENT_WALL.md).

## Track Summary

- **Track 1 — Cloud Gateway & Streaming:** FastAPI proxy core (`/v1/chat/completions`, `/v1/sanitize`, `/v1/restore`, `/ws/telemetry`), upstream LLM connectors (OpenAI/Gemini/Claude), streaming token de-aliasing, Docker/Compose/K8s HPA.
- **Track 2 — Local NLP & Math Engine (Innovation A):** GLiNER (`gliner_small` / GLiNER2-PII) CPU integration, context-aware regex filters (preserving dates, versions, HTTP codes), linear scalar key engine ($x' = k \cdot x$), un-scaling response parser ($x = x' / k$).
- **Track 3 — Session Vault & Risk Scoring (Innovation B):** Redis 7 state schema, encryption & DPDP/GDPR TTL policies, quasi-identifier graph, $R_{\text{session}}$ noisy-OR risk scoring, taxonomic generalization rules.
- **Track 4 — Benchmarks, Baseline & Non-Visual Plumbing:** 50-profile synthetic multi-turn dataset, Microsoft Presidio + regex baseline, automated benchmark runner exporting JSON metrics for `@Parthzh`'s dashboard, and `extension/selectors.json` (raw DOM selector config only). *(All visual UI for `extension/` and `dashboard/` is owned by `@Parthzh`.)*

## Member Roster

| # | Name | GitHub Handle | Track | Sub-Module / Responsibility | Agent Used |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Parth | `@Parthzh` | Owner, Integration & All UI/UX | Architecture, PR reviews/merges, shared contracts, **all visual UI** (`extension/` UI + `dashboard/` React/Tailwind UI) | Antigravity (Gemini Helium) |
| 2 | *(Collaborator 1)* | `@` | Track 1 | FastAPI Gateway (`/v1/*`, `/ws/telemetry`, `/health`), upstream/mock connectors & Docker/K8s (`backend/gateway/`, `infra/`) | — |
| 3 | *(Collaborator 2)* | `@` | Track 2 | 3-Layer Local NLP (GLiNER2-PII CPU, regex + smart exclusions, denylist) & Innovation A Math Engine (`backend/nlp/`, `backend/math/`) | — |
| 4 | *(Collaborator 3)* | `@` | Track 3 | Encrypted RAM-Only Redis 7 Vault, TTL/Wipe & Innovation B Mosaic Risk Engine (`backend/vault/`, `backend/risk/`) | — |
| 5 | *(Collaborator 4)* | `@` | Track 4 | 50-Profile Synthetic Dataset, Presidio Baseline, Benchmark Runner & `selectors.json` (`benchmarks/`, non-visual only) | — |

### Registered Collaborators (Track TBD)

> Move into the matching Track 1–4 row above once track assignments are finalized with the team.

| Name | GitHub Handle | Track | Agent Used |
| :--- | :--- | :--- | :--- |
| Yashaswi | `@yashaswi09-sh` | TBD (pending team assignment) | Antigravity (Gemini Helium) |
