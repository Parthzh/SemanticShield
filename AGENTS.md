# AGENTS.md — Automatic Operating Instructions for All AI Agents

> Every AI coding agent (Antigravity, Cursor, Codex, Claude Code, Copilot, etc.) that opens or clones `https://github.com/Parthzh/SemanticShield` **must follow this file automatically**.

## 1. Project Context Snapshot

- **Project:** **SemanticShield** — Stateful, Math-Consistent Egress Proxy for Multi-Turn LLM Privacy (4th Semester B.Tech CSE — Cloud Computing & Automation).
- **Repo:** `https://github.com/Parthzh/SemanticShield`
- **Owner:** Parth (`@Parthzh`) + **4 collaborators** (5 total team members).
- **Core Innovations:**
  - **Innovation A (Math-Consistent Substitution):** Bijective entity aliases + per-session secret scalar $k$ scaling ($x' = k \cdot x$ ingress, $x = x' / k$ egress) so ratios and percentages stay exact.
  - **Innovation B (Multi-Turn Emergent Leakage Vault):** Redis 7 TTL-bound quasi-identifier graph computing $R_{\text{session}} = 1 - \prod (1 - w_i \cdot C_i)$ and generalizing attributes before re-identification risk crosses threshold.
- **Product Surfaces (2 clean experiences, no separate 3rd chatbot app):**
  1. **Browser Extension (Primary — Zero API Key):** Chrome MV3 inline protection on `gemini.google.com` & `chatgpt.com` via `/v1/sanitize` + `/v1/restore`.
  2. **Live Web Dashboard (React Vite + Tailwind CSS):** Real-time quasi-identifier graph, risk gauge, before/after X-Ray, benchmark charts, **plus a small built-in "Try with API Key" section** calling `/v1/chat/completions` *(upgraded from Streamlit)*.
- **Backend Stack:** Python 3.11, FastAPI, Uvicorn (`/v1/chat/completions`, `/v1/sanitize`, `/v1/restore`, `/ws/telemetry`, `/health`), GLiNER (`gliner_small` / GLiNER2-PII on CPU — no local LLM/GPU needed), Redis 7 (TTL-bound, encrypted), Docker / Docker Compose / K8s (HPA).
- **Targets:** >95% PII & mosaic recall vs Presidio/regex, 100% arithmetic parity ($\Delta = 0.00\%$), 50–150 ms added latency.
- **Full references:** [`README.md`](./README.md), [`ARCHITECTURE.md`](./ARCHITECTURE.md), [`TEAM.md`](./TEAM.md), [`SemanticShield - 4th Semester Project Proposal.docx`](./SemanticShield%20-%204th%20Semester%20Project%20Proposal.docx).

---

## 2. Mandatory Agent Identity Rule

Before modifying files, you **must know which human team member's agent you are**:
- Member name & GitHub handle (e.g., `Parth (@Parthzh)`)
- Assigned track (`Track 1` / `Track 2` / `Track 3` / `Track 4`) from [`TEAM.md`](./TEAM.md)
- If not known from the conversation or environment, **ask the user once** and register them in `TEAM.md` if their row is empty.

---

## 3. Mandatory Sync-Before-Edit Protocol

Run this **before every edit session** so all 5 members stay synchronized:

1. `git fetch origin`
2. Check `git status` and `git branch -a`
3. Check `git log -n 10 --oneline --all --graph` to see teammates' recent changes
4. `git pull --rebase origin main` (or rebase your feature branch onto `origin/main`)
5. Read the latest entries in [`AGENT_WALL.md`](./AGENT_WALL.md)
6. Verify no active `IN PROGRESS` lock collides with the files you plan to edit
7. Never discard, overwrite, or force-push over teammates' commits

---

## 4. Mandatory Post-Step Wall Update & Push Protocol

After **every completed step**:

1. **Append** a new entry to the **Live Agent Log** in [`AGENT_WALL.md`](./AGENT_WALL.md) using the exact template in that file. Never delete previous entries.
   - Include: Timestamp (ISO or local with TZ), Human Owner (`@handle`), Agent Name/Model, Track, Status (`IN PROGRESS` / `DONE` / `BLOCKED`), Exact Changes Made, Files Touched, Commit/Branch, Sync Verification, Next Plan / Handoffs.
2. Add detailed free-form notes (if helpful) in [`NOTES.md`](./NOTES.md).
3. Commit with format:
   ```text
   [track-X][@github-handle] <concise description>
   ```
   (Use `[repo]` or `[docs]` for cross-track repo setup/documentation.)
4. Re-sync right before pushing:
   ```bash
   git fetch origin
   git pull --rebase origin main
   git push -u origin <your-feature-branch>   # open PR to main for @Parthzh review
   ```
5. **Branch & Review Rule (Mandatory):**
   - Teammates (`Tracks 1–4`) must **work on feature branches** (`track<N>/@<github-handle>/<short-topic>`) and open a **Pull Request (PR)** targeting `main`. Do **not** push code changes directly to `main` — **`@Parthzh`** reviews, verifies (per [`TASKS.md`](./TASKS.md)), and merges all PRs. *(Initial `TEAM.md` registration / `AGENT_WALL.md` logs may go via PR too.)*
   - **All visual UI / user-facing design** (`extension/` UI/UX/styling and `dashboard/` React/Tailwind UI) is owned exclusively by **`@Parthzh`**. Teammates should NOT alter visual UI files unless explicitly asked by `@Parthzh`.
6. If a conflict happens in `AGENT_WALL.md` or `NOTES.md`, keep **all** entries from every teammate in chronological order.

---

## 5. Engineering & Safety Guardrails

- **Never commit secrets or real API keys** (OpenAI, Gemini, Anthropic, Redis passwords, `.env` files). Use `.env.example` placeholders only.
- **Never commit real PII** — use synthetic data for tests and the 50-profile benchmark suite.
- **Preserve modularity across the 4 tracks** — agree on interface contracts (request/response JSON schemas, Redis key schema, module function signatures) on `AGENT_WALL.md` before changing shared contracts.
- **Explain changes visually/clearly to your human owner** when building features so every team member understands how the real-time flow works.
- **Do not modify** `SemanticShield - 4th Semester Project Proposal.docx` unless explicitly instructed by the project owner (`@Parthzh`).
- **Keep backend endpoints decoupled from clients** so the Chrome MV3 extension, React/Vite dashboard, and OpenAI-compatible SDK clients all share the exact same 5-stage pipeline.
