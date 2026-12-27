# TASKS.md — Phase 1 Assignments & Verification Checklists

> **Mandatory Workflow:**
> - **All visual UI / user-facing design** (`extension/` UI + `dashboard/` UI) is owned by **Parth (`@Parthzh`)**.
> - **Every teammate** works on a feature branch named `track<N>/@<github-handle>/<short-topic>` and opens a **Pull Request (PR)** targeting `main`.
> - **Nothing merges into `main`** until **`@Parthzh`** reviews and runs the verification checklist below.

---

## Owner — Parth (`@Parthzh`) · Integration Lead & All Visual UI/UX
- **Owns:** `extension/` (all UI/UX, overlays, popup), `dashboard/` (React + Tailwind X-Ray, clue graph visuals, risk gauge, built-in *"Try with API Key"* UI), shared API/Redis contracts, PR reviews & merges.
- **Phase 1 Tasks:**
  - [ ] Approve shared JSON schemas for `/v1/sanitize`, `/v1/restore`, `/v1/chat/completions`, `/v1/telemetry/session/{id}`, and `/ws/telemetry`.
  - [ ] Scaffold visual shells for `extension/` (Clean Mode + `[View masked]` Inspector Mode) and `dashboard/` (React Vite + Tailwind dark X-Ray layout).
  - [ ] Review, verify, and merge PRs from Tracks 1–4.

---

## Track 1 — Member 2 · Backend Gateway, Streaming & Cloud Infra
- **Folders:** `backend/gateway/`, `infra/`
- **Branch format:** `track1/@handle/phase1-gateway`
- **Tasks:**
  - [ ] Build FastAPI app skeleton exposing all 6 endpoints (stub/mock responses first):
    - `GET /health`
    - `POST /v1/sanitize`
    - `POST /v1/restore`
    - `POST /v1/chat/completions` (OpenAI-compatible)
    - `GET /v1/telemetry/session/{session_id}`
    - `WS /ws/telemetry` (broadcasts JSON events to the dashboard)
  - [ ] Configure CORS for the Chrome extension and local React dev server.
  - [ ] Add `.env.example` (placeholders only — **never** real keys).
  - [ ] Create `infra/docker-compose.yml` running FastAPI + Redis 7 (`save ""`, `appendonly no` for RAM-only storage).
  - [ ] Build upstream LLM connector wrapper with a **`mock` mode** (echoes scaled math back with zero API credits) plus real Gemini/OpenAI API mode.
- **Verification Checklist (for `@Parthzh`):**
  - [ ] `docker compose up --build` starts cleanly; `GET /health` returns `{"status": "ok", "redis": "connected"}`.
  - [ ] Swagger UI (`/docs`) shows all REST endpoints matching the agreed JSON schema.
  - [ ] WebSocket client receives a live JSON event from `/ws/telemetry`.
  - [ ] No `.env` or hardcoded API keys committed.

---

## Track 2 — Member 3 · Local NLP Detection & Math Engine *(Innovation A)*
- **Folders:** `backend/nlp/`, `backend/math/`, `backend/tests/test_nlp_math.py`
- **Branch format:** `track2/@handle/phase1-nlp-math`
- **Tasks:**
  - [ ] Build `extract_sensitive(text, custom_denylist=None)` implementing the **3-layer local hybrid detector**:
    - **Layer 1:** `GLiNER` (`gliner_small` / GLiNER2-PII on CPU) with zero-shot labels: `person`, `organization`, `city`, `job_title`, `product_name`, `headcount`, `project_codename`, `financial_metric`.
    - **Layer 2:** Deterministic regex catching emails, phones, Aadhaar/PAN/SSN, API keys, card numbers, currency/amounts — **plus smart exclusions** skipping years (`2026`), quarters (`Q3`), versions (`Python 3.11`, `v2.0`), HTTP codes (`404`, `500`).
    - **Layer 3:** Support optional `custom_denylist` terms.
  - [ ] Build `alias_entities()` (1-to-1 reversible map: `Apex Corp` ↔ `Organization_A`).
  - [ ] Build `scale_numbers(text, k)` ($x' = k \cdot x$) and `unscale_numbers(text, k)` ($x = x' / k$) preserving currency units (`$`, `₹`, `€`, `M`, `Cr`, `K`) while leaving `%` values unscaled.
  - [ ] Add pytest suite covering 20 sample prompts proving $\Delta = 0.00\%$ round-trip parity and non-sensitive exclusions.
- **Verification Checklist (for `@Parthzh`):**
  - [ ] `pytest backend/tests/test_nlp_math.py` passes 100%.
  - [ ] `"Apex Corp in Zurich made $10M rev, $8M cost in Q3 2026 (API v2.0, HTTP 404)."` (`k=3.7`) scales `$10M → $37M`, `$8M → $29.6M`, hides `Apex Corp`/`Zurich`, and keeps `Q3`, `2026`, `v2.0`, `404` intact.
  - [ ] Un-scaling `"Organization_A profit is $7.4M, margin 20.00%"` returns `"Apex Corp profit is $2.0M, margin 20.00%"`.

---

## Track 3 — Member 4 · Redis Vault, Security & Mosaic Risk *(Innovation B)*
- **Folders:** `backend/vault/`, `backend/risk/`, `backend/tests/test_vault_risk.py`
- **Branch format:** `track3/@handle/phase1-vault-risk`
- **Tasks:**
  - [ ] Build `SessionVault` storing `scalar_key_k`, `alias_map`, `reverse_alias_map`, `quasi_id_graph`, and `risk_score`.
  - [ ] Encrypt all payloads with **AES-256-GCM / Fernet** using `VAULT_MASTER_KEY` from env (plus optional caller-supplied per-session key for zero-trust mode).
  - [ ] Enforce Redis TTL expiry on every key, implement `wipe_session(session_id)`, disable RDB/AOF disk persistence, and **never** log raw prompts, entities, or `k`.
  - [ ] Implement noisy-OR scorer $R_{\text{session}} = 1 - \prod_i (1 - w_i \cdot C_i)$ with configurable weights $w_i$ and threshold $\tau$ (default `0.70`).
  - [ ] Create `backend/risk/generalization_map.json` (e.g., `Zurich → Central European City`, `420 employees → mid-sized team (100–500)`, `core-banking engine → regulated enterprise software platform`).
  - [ ] Add pytest suite covering encryption-at-rest, multi-turn risk breach, generalization trigger, TTL expiry, and wipe.
- **Verification Checklist (for `@Parthzh`):**
  - [ ] `pytest backend/tests/test_vault_risk.py` passes 100%.
  - [ ] Raw `redis-cli GET <key>` shows **unreadable ciphertext** (no plaintext `"Zurich"` or `"Apex Corp"`).
  - [ ] `wipe_session(id)` deletes state immediately and returns `None`.
  - [ ] Turns 1 → 2 → 3 cross `0.70` and trigger automatic generalization.

---

## Track 4 — Member 5 · Benchmarks, Baseline, Dataset & Non-Visual Plumbing
- **Folders:** `benchmarks/`, `backend/tests/integration/`, `extension/selectors.json` *(no UI/CSS!)*
- **Branch format:** `track4/@handle/phase1-benchmarks`
- **Tasks:**
  - [ ] Create `benchmarks/dataset_50_profiles.json` — **50 completely synthetic** multi-turn enterprise conversations (3–5 turns each) with labeled PII, mosaic quasi-identifiers, math ground truth, and non-sensitive numbers to ignore.
  - [ ] Write Microsoft Presidio + basic regex baseline comparison script.
  - [ ] Build `benchmarks/run_benchmarks.py` exporting `benchmarks/results.json` with PII/Mosaic Recall (`%`), Arithmetic Parity (`Δ %`), and per-stage latency (`p50`, `p95` in `ms`) for `@Parthzh`'s dashboard charts.
  - [ ] Maintain `extension/selectors.json` (raw DOM selectors only — input box, send button, reply container — for `gemini.google.com` & `chatgpt.com`).
- **Verification Checklist (for `@Parthzh`):**
  - [ ] Spot-check 5 random profiles: zero real PII, clean labels, verified expected math.
  - [ ] `python benchmarks/run_benchmarks.py --mock` outputs valid `benchmarks/results.json`.
  - [ ] Presidio baseline script runs cleanly and produces comparison figures.
