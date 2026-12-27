# SemanticShield — Architecture, Real-Time Flow & Theory

This document explains visually **how SemanticShield works in real time**, **what happens at every stage of a request**, the **mathematical and privacy theory** behind Innovations A & B, and **how all 15 team members' AI agents stay synchronized**.

---

## 1. End-to-End 5-Stage Pipeline

SemanticShield sits as a transparent, OpenAI-compatible HTTP egress proxy (`https://proxy.internal/v1`). Client applications do not rewrite their business logic — they simply redirect their LLM SDK `base_url` to SemanticShield and pass a `Session-ID` header.

```mermaid
flowchart TB
    subgraph ClientZone["Trust Boundary: Enterprise / Client Zone"]
        Client["Client App / LLM SDK<br/>POST /v1/chat/completions<br/>Header: Session-ID"]
        subgraph Proxy["SemanticShield Stateless FastAPI Proxy"]
            S1["Stage 1: Ingress Interception & Vault Lookup<br/>Extract Session-ID & hydrate state"]
            S2["Stage 2: Local Entity & Quantity Extraction<br/>GLiNER2-PII (CPU, in-process) + Regex<br/>Ignore dates, versions, HTTP codes"]
            S3["Stage 3: Emergent Leakage Engine (Innovation B)<br/>Update quasi-identifier graph<br/>Compute R_session & generalize if > threshold"]
            S4["Stage 4: Math-Consistent Substitution (Innovation A)<br/>Bijective entity aliases<br/>Scale values: x' = k · x"]
            S5["Stage 5: Egress Restoration<br/>Un-scale values: x = x' / k<br/>Restore canonical entity names"]
        end
        Redis[("Redis 7 Session Vault<br/>Encrypted, In-Memory, TTL-Bound<br/>• Scalar key k<br/>• Entity ↔ Alias bijection<br/>• Quasi-identifier graph")]
    end

    subgraph External["External Cloud Provider"]
        LLM["Upstream LLM<br/>(OpenAI / Gemini / Claude)"]
    end

    Client --> S1
    S1 <-->|"Hydrate / Init session"| Redis
    S1 --> S2 --> S3
    S3 <-->|"Update & read attribute graph"| Redis
    S3 --> S4
    S4 <-->|"Read/store alias map & scalar k"| Redis
    S4 -->|"Sanitized & Scaled Prompt"| LLM
    LLM -->|"Response with aliases & scaled math"| S5
    S5 <-->|"Lookup map & scalar k"| Redis
    S5 -->|"Restored, Exact Output"| Client
```

---

## 2. Real-Time Multi-Turn Sequence Diagram

This shows what happens across a **3-turn conversation** where no single prompt looks sensitive on its own, yet together they create a **mosaic re-identification risk** while also requiring exact arithmetic:

```mermaid
sequenceDiagram
    actor User as Client App
    participant GW as FastAPI Gateway (Stages 1-5)
    participant NER as GLiNER2-PII + Regex
    participant Redis as Redis 7 Vault (TTL)
    participant LLM as Upstream External LLM

    Note over User,LLM: Turn 1 — Quasi-identifier: City = Zurich
    User->>GW: POST /v1/chat/completions (Session-ID: s1)<br/>"Compare cloud egress for a firm in Zurich."
    GW->>Redis: Lookup s1 (missing) → Create scalar k, empty graph
    GW->>NER: Extract entities & numeric quantities
    NER-->>GW: {CITY: "Zurich"}
    GW->>Redis: Add node CITY=Zurich → Compute R_session (below threshold)
    GW->>LLM: Forward prompt with bijective alias (e.g., Location_A)
    LLM-->>GW: Response referencing Location_A
    GW->>Redis: Reverse alias Location_A → Zurich
    GW-->>User: Restored Turn 1 answer

    Note over User,LLM: Turn 2 — Quasi-identifier: Headcount ≈ 420 + Revenue $10M vs $8M
    User->>GW: POST /v1/chat/completions (Session-ID: s1)<br/>"With 420 staff, compute margin on $10M rev vs $8M cost."
    GW->>Redis: Hydrate s1 (scalar k, graph={CITY})
    GW->>NER: Extract entities & quantities (preserve non-sensitive numbers)
    NER-->>GW: {COUNT: 420, MONEY: [10M, 8M]}
    GW->>Redis: Add node COUNT=420 → R_session rises (still watch/generalize if > τ)
    GW->>GW: Scale quantities: x' = k · x (suppose k = 3.7 → $37M, $29.6M)
    GW->>LLM: Forward scaled prompt (never exposes raw $10M / $8M)
    LLM-->>GW: "Profit = $7.4M, Margin = 20.00%"
    GW->>GW: Un-scale: $7.4M / 3.7 = $2.0M; Margin stays 20.00%
    GW-->>User: "Profit = $2.0M, Margin = 20.00%" (Δ = 0.00%)

    Note over User,LLM: Turn 3 — Quasi-identifier: Domain = Core-Banking (Crosses Threshold τ!)
    User->>GW: POST /v1/chat/completions (Session-ID: s1)<br/>"Analyze Q3 bottlenecks for our core-banking engine."
    GW->>NER: Extract {DOMAIN: "core-banking engine"}
    GW->>Redis: Add node DOMAIN → R_session > τ (ALERT: Mosaic Risk!)
    GW->>GW: Apply Semantic Generalization:<br/>"Zurich" → "Central European City", 420 → "mid-sized team"
    GW->>LLM: Forward generalized & aliased prompt
    LLM-->>GW: Analytical answer without uniquely identifying fingerprint
    GW->>Redis: Restore allowed canonical aliases (where policy permits)
    GW-->>User: Safe, accurate Turn 3 answer
```

---

## 3. Redis Session Vault Schema (Conceptual)

All state lives in Redis 7 with an explicit **Time-To-Live (TTL)** for DPDP/GDPR storage-limitation compliance. Proxy pods stay completely stateless for horizontal autoscaling (Kubernetes HPA).

```mermaid
erDiagram
    SESSION {
        string session_id PK
        float scalar_key_k "Secret per-session multiplier (encrypted)"
        float risk_score "Current cumulative R_session [0,1]"
        int ttl_seconds "Auto-expiry for DPDP / GDPR"
    }
    ALIAS_MAP {
        string session_id FK
        string canonical_value "e.g., Apex Corp"
        string alias_token "e.g., Organization_A"
        string entity_type "ORG | PERSON | GPE | ..."
    }
    QUASI_IDENTIFIER_NODE {
        string session_id FK
        string attr_class "CITY | HEADCOUNT | DOMAIN | ..."
        string raw_value "e.g., Zurich"
        string generalized_value "e.g., Central European City"
        float uniqueness_weight_wi "Empirical weight w_i"
        int turn_seen "First turn observed"
    }

    SESSION ||--o{ ALIAS_MAP : "holds bijection"
    SESSION ||--o{ QUASI_IDENTIFIER_NODE : "tracks graph"
```

---

## 4. Theory Behind the Two Innovations

### 4.1 Innovation A — Relationship-Preserving & Math-Consistent Substitution

Given a secret, ephemeral, session-bound floating-point scalar $k > 0$ and extracted sensitive quantities $x_1, x_2, \dots, x_n$:

- **Ingress (Obfuscation):**
  $$x'_i = k \cdot x_i$$
- **Egress (Restoration):**
  $$x_i = \frac{x'_i}{k}$$

**Why this preserves analytical utility (Scale Invariance):**

1. **Ratios are invariant:**
   $$\frac{x'_1}{x'_2} = \frac{k \cdot x_1}{k \cdot x_2} = \frac{x_1}{x_2}$$
2. **Percentage changes & margins are invariant:**
   $$\frac{x'_2 - x'_1}{x'_1} = \frac{k(x_2 - x_1)}{k \cdot x_1} = \frac{x_2 - x_1}{x_1}$$
3. **Linear combinations scale linearly:**
   $$\sum_i a_i x'_i = k \sum_i a_i x_i \implies \frac{1}{k}\sum_i a_i x'_i = \sum_i a_i x_i$$

**Why context-aware filtering is essential:**
Not every digit in a prompt should be scaled. Track 2's deterministic regex + semantic taggers **must exclude**:
- Calendar years & dates (e.g., `2026`, `Q3`)
- Software/API version identifiers (e.g., `Python 3.11`, `Redis 7`, `v1`)
- Standard protocol/error codes (e.g., `HTTP 404`, `500`)

**Bijective Categorical Aliasing:**
Each distinct entity is mapped 1-to-1 to a consistent, type-preserving placeholder (`Apex Corp` ↔ `Organization_A`) across **all turns** of the session, preserving coreference and relational reasoning across turns.

---

### 4.2 Innovation B — Multi-Turn Emergent ("Mosaic") Leakage Vault

Stateless single-turn DLP evaluates each turn $t$ independently: $P(\text{ID} \mid \text{Turn}_t) \approx 0$. However, an adversary (or logs) observing turns $1 \dots T$ sees the **intersection** of quasi-identifiers $C = \{C_1, C_2, \dots, C_m\}$.

SemanticShield models cumulative session re-identification risk using the noisy-OR combination formula:

$$R_{\text{session}} = 1 - \prod_{i=1}^{m} \left(1 - w_i \cdot C_i\right)$$

Where:
- $w_i \in [0, 1]$ is the empirical uniqueness weight of attribute class $i$ (e.g., rare headcount, city, niche domain).
- $C_i \in \{0, 1\}$ indicates whether attribute class $i$ has been observed in the session so far (or weighted presence).

**Dynamic Decision Rule:**
- If $R_{\text{session}} \le \tau$ (configured threshold): keep bijective alias / standard obfuscation.
- If $R_{\text{session}} > \tau$: trigger **pre-egress taxonomic generalization** on highest-weight quasi-identifiers before calling the upstream LLM:
  - `Zurich` → `Central European City`
  - `420 employees` → `mid-sized enterprise (100–500 employees)`
  - `core-banking engine launched Q3` → `regulated enterprise software platform`

**Privacy & Regulatory Guarantees:**
- Zero persistent storage on proxy instances (stateless pods).
- All Redis transformation maps and quasi-identifier graphs are **encrypted** and **TTL-bound**, satisfying storage-limitation principles under **India's DPDP Act** and the **EU GDPR**.

---

## 5. Multi-Agent Group Sync Flow (15 Members)

Because 15 team members (`@Parthzh` + 14 collaborators) may each use an AI agent on this repository, every agent follows a closed synchronization loop:

```mermaid
flowchart LR
    Read["1. Read Context<br/>README.md + AGENTS.md<br/>+ AGENT_WALL.md + TEAM.md"]
    Sync["2. Sync Repo<br/>git fetch origin<br/>git pull --rebase origin main"]
    Check["3. Check Locks<br/>Confirm owner identity<br/>& no file collision"]
    Work["4. Make Change<br/>Small, atomic edit<br/>within assigned track"]
    Wall["5. Update Wall<br/>Append entry to AGENT_WALL.md<br/>(+ NOTES.md if needed)"]
    Push["6. Commit & Push<br/>git pull --rebase origin main<br/>git push origin main / PR"]

    Read --> Sync --> Check --> Work --> Wall --> Push
    Push -.->|"Next teammate's agent starts synced"| Read
```
