# TEAM.md — Team Roster & Track Assignments (5 Members)

The original proposal defines **4 core engineering tracks**. This repository has **1 project owner (`@Parthzh`) + 4 collaborators (5 members total)**, working across those 4 tracks.

> **Instructions for each member / agent:**
> On your first session, replace a blank row below with your **Name**, **GitHub Handle**, **Track**, **Specific Sub-Module**, and **Agent Tool** (if using one), then commit & log it in [`AGENT_WALL.md`](./AGENT_WALL.md).

## Track Summary

- **Track 1 — Cloud Gateway & Streaming:** FastAPI proxy core (`/v1/chat/completions`, `/v1/sanitize`, `/v1/restore`, `/ws/telemetry`), upstream LLM connectors (OpenAI/Gemini/Claude), streaming token de-aliasing, Docker/Compose/K8s HPA.
- **Track 2 — Local NLP & Math Engine (Innovation A):** GLiNER (`gliner_small` / GLiNER2-PII) CPU integration, context-aware regex filters (preserving dates, versions, HTTP codes), linear scalar key engine ($x' = k \cdot x$), un-scaling response parser ($x = x' / k$).
- **Track 3 — Session Vault & Risk Scoring (Innovation B):** Redis 7 state schema, encryption & DPDP/GDPR TTL policies, quasi-identifier graph, $R_{\text{session}}$ noisy-OR risk scoring, taxonomic generalization rules.
- **Track 4 — Extension, Web Dashboard, Benchmarking & Research:** Chrome Extension (Manifest V3) for inline protection on `gemini.google.com` & `chatgpt.com`, React (Vite) + Tailwind CSS live X-Ray & benchmark dashboard *(upgraded from Streamlit)*, 50-profile synthetic multi-turn dataset, Microsoft Presidio + regex baseline, latency profiling (`cProfile` / `pytest`), exhibition demo, patent & paper drafting.

## Member Roster

| # | Name | GitHub Handle | Track | Sub-Module / Responsibility | Agent Used |
| :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | Parth | `@Parthzh` | Owner / TBD | Project Owner, Architecture & Repo Integration Lead | Antigravity (Gemini Helium) |
| 2 | *(Collaborator 1)* | `@` | Track 1 | FastAPI Gateway, `/v1/*` + `/ws/telemetry`, Streaming & Docker/K8s | — |
| 3 | *(Collaborator 2)* | `@` | Track 2 | GLiNER2-PII CPU NER, Context Regex & Innovation A Math Engine | — |
| 4 | *(Collaborator 3)* | `@` | Track 3 | Redis 7 Vault, TTL/Encryption & Innovation B Mosaic Risk Graph | — |
| 5 | *(Collaborator 4)* | `@` | Track 4 | Chrome MV3 Extension, React/Vite Dashboard & 50-Profile Benchmarks | — |
