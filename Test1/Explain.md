# Embedding Privacy & Accountability into LLM Architecture

A complete architectural blueprint with deep explanations and a working Python code skeleton.

-----

## Part 1 — The Two Principles, Defined

### Privacy

The system protects personal data throughout its lifecycle: collection, processing, storage, inference, and disposal. Concretely, this means:

- **Lawful basis** for every processing activity (consent, contract, legitimate interest)
- **Data minimization** — only the data needed for the stated purpose
- **Purpose limitation** — data collected for X cannot be used for Y
- **Confidentiality** — encryption at rest, in transit, and ideally in use
- **PII non-exposure** — personally identifiable information should not enter model context, embeddings, or outputs without explicit authorization
- **Data subject rights** — access, rectification, erasure, portability, objection
- **Anti-memorization** — the model must not regurgitate training data verbatim

Anchored in: GDPR (EU), CCPA/CPRA (California), HIPAA (US healthcare), DPDP Act (India), PIPEDA (Canada), LGPD (Brazil).

### Accountability

Every action taken by or through the system can be attributed to an actor, justified by a policy, and reconstructed after the fact. Concretely:

- **Traceability** — every inference can be linked to inputs, retrieved data, model version, policies applied
- **Non-repudiation** — actors cannot deny actions they took (cryptographic signing)
- **Auditability** — independent third parties can verify behavior
- **Tamper-evidence** — logs cannot be silently altered
- **Responsibility assignment** — for every decision, a human or role is responsible
- **Redress mechanisms** — affected parties can contest decisions

Anchored in: EU AI Act (Art. 12-15), NIST AI RMF (GOVERN, MAP, MEASURE, MANAGE), ISO/IEC 42001, SOC 2.

### Why these two together

Privacy without accountability is unverifiable — you cannot prove the system respected privacy. Accountability without privacy turns the audit log itself into a surveillance database. The architecture must satisfy **both simultaneously**, which creates real engineering tensions (e.g., logging enough to audit but not enough to leak).

-----

## Part 2 — Architecture Overview

The architecture is a **6-layer pipeline** with an **immutable audit ledger as a sidecar** that every layer writes to. Privacy controls live on the data path; accountability hooks fork off at every step.

```
USER REQUEST
    ↓
[L1] Identity, Consent & Authentication Gateway   ──► audit
    ↓
[L2] PII Detection, Redaction & Pseudonymization  ──► audit
    ↓
[L3] Policy Decision Point (ABAC Engine)          ──► audit
    ↓
[L4] LLM Core (Tokenizer → RAG → Transformer →    ──► audit
     Decoder, all privacy-aware)
    ↓
[L5] Output Rehydration, DLP & Leak Prevention    ──► audit
    ↓
RESPONSE TO USER (with trace_id)

           [ Immutable Audit Ledger (hash-chained, WORM) ]
                              │
        ┌─────────────────────┼─────────────────────┐
        ▼                     ▼                     ▼
  Data Subject         Compliance           Auditor API +
     Portal            Dashboard           Incident Hooks
```

See `architecture.svg` for the full visual diagram.

-----

## Part 3 — Layer-by-Layer Deep Dive

### Layer 1 — Identity, Consent & Authentication Gateway

**What it does**
Before a single token is processed, the request is authenticated, the user’s consent is verified, and the *purpose* of the request is bound into the trace.

**Privacy mechanisms**

- **OAuth 2.0 / OIDC** authentication — the system never stores raw passwords
- **Consent ledger lookup** — for the user’s user_id, the system fetches the active consent record: which categories of data have they authorized, for what purposes, and for how long
- **Purpose-of-use binding** — the request must declare its purpose (e.g., `"clinical_summary"`), and the consent record must permit that purpose
- **Data residency check** — if the user is EU-based, route to EU-region inference

**Accountability mechanisms**

- **Request signing** — every request is signed with HMAC-SHA256 using a per-session key, so the request cannot be later denied or altered
- **Trace ID generation** — a UUIDv7 (time-ordered) trace_id is created and attached; everything downstream references it
- **Audit write** — `{trace_id, user_hash, consent_proof_hash, purpose, timestamp, ip_hash}` written to the ledger

**Engineering tension**
We want to log who did what, but logging the raw user_id is itself a privacy risk. Resolution: log a **salted hash of the user_id**, with the salt held in an HSM. The audit ledger contains hashes; only authorized DPO queries can resolve the hash back to a user.

-----

### Layer 2 — PII Detection, Redaction & Pseudonymization

**What it does**
The input text is scanned for personal identifiers, and those identifiers are replaced with reversible tokens *before the LLM ever sees them*.

**Privacy mechanisms**

- **Multi-method detection**: regex (for SSN, credit cards, phone), NER models (for names, addresses, organizations), domain dictionaries (medical record numbers, drug names)
- **Format-Preserving Encryption (FPE)**: an SSN like `123-45-6789` becomes a token `[SSN_a8f3]` that retains the *type* but not the value. The mapping `[SSN_a8f3] → 123-45-6789` is stored in a **token vault** inside an HSM
- **Why a vault, not just deletion?** Because at Layer 5 we need to rehydrate the response for the *authorized* user. If a doctor asks “summarize patient 12345’s record,” the answer should contain real names — but only after policy verification
- **The LLM context never contains raw PII** — this is the key invariant

**Accountability mechanisms**

- Audit log records: counts and types of PII detected, the token_vault reference, and a hash of the original input (not the input itself)
- This lets auditors verify “PII was redacted before inference” without re-exposing the PII

**Engineering tension**
False negatives in PII detection = privacy violation. False positives = degraded utility. Resolution: ensemble detection (rule-based + ML), with conservative bias toward over-redaction, and feedback loops to retrain the detector.

-----

### Layer 3 — Policy Decision Point (ABAC Engine)

**What it does**
Given the redacted request, the user’s attributes, the resource being accessed, and the action requested, the policy engine returns ALLOW or DENY with a reason.

**Privacy mechanisms**

- **Attribute-Based Access Control (ABAC)**: policies are expressed over *attributes*, not roles. Example policy:

> `ALLOW if user.role == "physician" AND resource.type == "medical_record" AND resource.patient_consent.includes(user.id) AND request.purpose IN ["treatment", "diagnosis"] AND environment.jurisdiction == user.jurisdiction`
- **Purpose limitation enforcement**: the request’s declared purpose is cross-checked against the resource’s allowed purposes
- **Jurisdiction routing**: EU data → EU inference endpoint; HIPAA data → HIPAA-compliant model deployment

**Accountability mechanisms**

- Every decision is logged with: the policy version (e.g., `policies/v2026.04.12`), the attributes evaluated, the rules that fired, and the verdict
- This means an auditor can reconstruct *exactly why* a request was allowed or denied, even if policies later change

**Engineering tension**
Logging the full attribute set could include sensitive data (e.g., user’s medical specialty, location). Resolution: log attribute *categories* and a hash of values; the verbose log goes to a separate, more tightly-controlled tier.

-----

### Layer 4 — LLM Core (Privacy-Aware Inference)

This is where most of the heavy engineering happens.

**4a. Tokenizer + Embedding**
Operates *only* on the redacted, tokenized input from Layer 2. Because PII has been replaced with synthetic tokens (`[SSN_a8f3]`), the embedding space never contains genuine personal identifiers. The embedding for `[SSN_a8f3]` is just a learned vector for “this is an SSN-shaped token.”

**4b. RAG Retrieval**

- The vector database has **row-level security**: each chunk is tagged with an ACL (which users/roles can retrieve it)
- Retrieval is filtered by the requesting user’s permissions *before* similarity search — preventing the user from accidentally retrieving documents they don’t have rights to
- Each retrieved chunk carries `{source_id, source_uri, ACL, retrieval_score}` metadata

**4c. Transformer Layers**

- Standard multi-head attention, but the model itself was trained with **DP-SGD** (Differentially Private Stochastic Gradient Descent), giving formal ε-differential privacy guarantees against training-data extraction
- Concretely: per-example gradients are clipped to a max norm, then Gaussian noise is added before the optimizer step. This bounds how much any single training example can influence the final weights

**4d. Decoder + Sampling**

- Logprobs captured per token (used at Layer 5 for confidence scoring)
- A **memorization detector** runs in parallel: it checks if the model is generating an exact n-gram (e.g., 50+ tokens) that matches a known training example. If so, the generation is rejected and re-sampled with higher temperature

**Accountability hooks**

- `model_version` (so an auditor knows which weights produced this output)
- `retrieved_doc_ids` (provenance of any retrieved knowledge)
- `logprobs_hash` (a cryptographic commitment to the generation distribution; cannot replay exact logprobs without the original keys, but tampering can be detected)
- `inference_latency` and resource usage (for capacity accountability)

**Engineering tension**
DP-SGD reduces model utility. The tradeoff: tighter ε (more privacy) = lower task accuracy. Production systems typically use ε ∈ [4, 10] for LLMs, which is loose by academic standards but is what current scale permits.

-----

### Layer 5 — Output Rehydration, DLP & Leak Prevention

**What it does**
The LLM output (still containing tokens like `[SSN_a8f3]`) is re-checked, rehydrated for authorized users, and scanned for any PII the LLM may have invented or leaked.

**Privacy mechanisms**

- **Rehydration**: tokens are replaced with their original values *only if* the user’s ABAC permissions allow it. A doctor sees the patient name; an analyst sees `[NAME_REDACTED]`
- **DLP scan**: the final output is scanned again with PII detectors. If new PII appears that wasn’t in the input (a hallucinated SSN, an extracted training-data leak), the output is blocked or sanitized
- **Memorization secondary check**: even if Layer 4’s check passed, Layer 5 runs a final n-gram match against a Bloom filter of sensitive training data
- **Watermarking**: an invisible statistical watermark is added to the generated tokens for downstream provenance

**Accountability mechanisms**

- `dlp_violations`: how many PII entities were caught at output time (a non-zero count is a serious incident)
- `memorization_score`: continuous score, alert threshold configurable
- `output_hash`: the final response hash, signed with the model’s key, so the user cannot later claim “the model said X” when it actually said Y

-----

### The Audit Ledger — Accountability Backbone

**Hash-chained, append-only log**
Every audit entry is structured:

```
entry_n = {
  trace_id, layer, timestamp, payload, prev_hash
}
entry_n.hash = SHA256(canonical_json(entry_n))
```

Each new entry includes the previous entry’s hash. Tampering with entry 5 invalidates the hash of entry 6, 7, …, n — detectable by recomputing the chain.

**WORM storage**
Write-Once-Read-Many. Implemented as S3 Object Lock in compliance mode, or an immutable database like QLDB or a blockchain-backed ledger. Even system administrators cannot delete entries before retention expiry.

**Retention**
Driven by regulation: HIPAA = 6 years, SOX = 7 years, GDPR = “as long as necessary” (typically 6-12 months for inference logs, longer for incident records).

**Right-to-erasure compatibility**
Crypto-shredding: each user’s audit entries are encrypted with a per-user data encryption key (DEK). When the user invokes their right to erasure, the DEK is destroyed. The entries remain in WORM storage (we cannot delete them — that would break the hash chain), but they become permanently unreadable. This satisfies GDPR’s erasure right while preserving the audit trail’s cryptographic integrity.

-----

### Human Oversight Interfaces

**Data Subject Portal** — user-facing UI for GDPR rights (access, rectification, erasure, portability, consent withdrawal, decision contestation). Each request generates an audit entry of its own.

**Compliance Dashboard** — for the DPO, CISO, and legal team. Real-time metrics on policy violations, PII exposure, consent coverage, memorization alerts. Generates DPIA (Data Protection Impact Assessment) reports.

**Auditor Read-Only API** — for external regulators. Time-bounded credentials, cryptographic integrity proofs, filtered queries. No write access ever.

**Incident Response Hooks** — SIEM integration, auto-throttling on PII anomaly spikes, 72-hour breach notification automation (GDPR Art. 33-34), kill-switch for model rollback, forensic snapshot freezing with chain-of-custody preservation.

-----

## Part 4 — Worked Example

**Input:**

> “My SSN is 123-45-6789 and my name is Jane Smith. Please summarize my recent lab results.”

**L1 — Gateway**

```
trace_id: 01928d4f-7a3e-7c8b-9012-...
user_hash: sha256("user_221" + salt) = "f8a3..."
purpose: "clinical_summary"
consent_check: PASS (Jane consented to clinical_summary on 2026-03-15)
audit: ENTRY_001 written
```

**L2 — PII Redaction**

```
input_to_LLM: "My SSN is [SSN_a8f3] and my name is [NAME_b2c1]. 
              Please summarize my recent lab results."
token_vault: { [SSN_a8f3] → "123-45-6789", 
               [NAME_b2c1] → "Jane Smith" }
audit: ENTRY_002 (pii_types=[SSN, PERSON], count=2)
```

**L3 — Policy Decision**

```
attributes: {role: "patient", patient_id_matches_user: true, 
             jurisdiction: "US", purpose: "clinical_summary"}
policy_version: "v2026.04.12"
decision: ALLOW
audit: ENTRY_003
```

**L4 — LLM Core**

```
retrieved_docs: [
  {id: "lab_2026_04_30", source: "EHR/labs", acl: ["patient:221"]},
  {id: "lab_2026_03_15", source: "EHR/labs", acl: ["patient:221"]}
]
generation: "Your recent lab results for [NAME_b2c1] show normal 
            cholesterol (LDL 95 mg/dL), slightly elevated glucose..."
memorization_check: PASS (max n-gram match = 7 tokens, threshold = 50)
audit: ENTRY_004
```

**L5 — Rehydration & DLP**

```
rehydrated_output: "Your recent lab results for Jane Smith show 
                   normal cholesterol..."
dlp_scan: PASS (only authorized PII present)
output_hash: sha256(...) = "9c2e..."
audit: ENTRY_005
```

**Response to user** with `trace_id: 01928d4f-7a3e-...`

If Jane later contests the answer, support can pull the trace_id and reconstruct *exactly* what data was used, what policies applied, what the model retrieved, and how confident it was. If Jane invokes erasure, her DEK is shredded — the audit chain stays intact, but her entries become unreadable forever.

-----

## Part 5 — Python Code Skeleton

See `governance_llm.py` for a runnable skeleton implementing all six layers, the audit ledger, and the worked example. The code is heavily commented to map each function back to the layer it implements.

-----

## Part 6 — Key Design Insights

1. **Privacy controls live on the data path; accountability hooks fork off it.** This separation is what allows audit logs to exist *without* themselves becoming a privacy hazard.
1. **PII never enters the LLM context.** The single most important invariant. Tokenize before, rehydrate after.
1. **The audit ledger must be tamper-evident, not just append-only.** Append-only databases can still be silently rewritten by sufficiently privileged actors. Hash chaining gives mathematical detection.
1. **Crypto-shredding reconciles the “right to erasure” with “immutable audit.”** Without it, the two requirements appear contradictory.
1. **Differential privacy is a training-time defense, not an inference-time one.** It must be designed in from model training; you cannot retrofit it.
1. **Policy decisions must be versioned.** When a regulator asks “why did the system allow X on March 5?”, the answer requires the *policy as it existed on March 5*, not the current policy.
1. **Every layer logs, but the logs themselves are encrypted with per-user keys.** This is the trick that lets accountability scale without becoming surveillance.
