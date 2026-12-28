# MAQS-Way v0.4.2 — Common Path from Policies to Implementation for Long-Term AI Memory

**Status:** v0.4.2 — core-reference sync release (canon content unchanged from the previous release; core reference moved to MAQS v1.12; open known gaps: the v0.5 list in §6), normative file name `SPEC.md`, revision date 2026-12-28
**Author:** Aleksandr Kossarev
**Relation to MAQS:** MAQS v1.12 remains technical audit core (MAQS repo). Way is overlay: model + lifecycle + measurable verification.
**License note:** Sources referenced under their respective licenses. This spec is Apache-2.0.

## 0. Industry Diagnosis

**What exists:**
- **Policy layer:** GDPR Art17, EU AI Act Art12/13/19, RBAC — surplus of what *should* be
- **Audit layer:** MAQS — checklist how to ensure it does not break, each CRIT backed by production incident

**What is missing:**
- **Path layer:** which tools, patterns, schemas to implement policy and how to prove it works

### 0.1 Landscape Scan — summary

Full scan is maintained in `docs/landscape.md` (single source of truth, dated 2026-10-10, 11 families verified). This section is summary only to avoid desync.

- **Portability:** OMPS `rdh073/omps` — memory-item.schema.json, deletion-marker.schema.json
- **Lifecycle/Scope:** AMSP `sanej/amsp` — active→deleted, user-portable, team-shared
- **Provenance:** OAMP `deep-thinking-lab` — agent_id binding §4.3 mandatory
- **Transport:** MCP Memory Servers — Entity/Relation, flat file per instance
- **Governance:** MemoryOps AI `patibandlavenkatamanideep/memoryops-ai` — 10 invariants, Policy Broker
- **Vector extract:** Mem0/Mem0g arXiv:2504.19413 — ADD/UPDATE/DELETE/NOOP, gap provenance-erased
- **Bitemporal KG:** Zep/Graphiti `getzep/graphiti` arXiv:2501.13956 — valid_at/invalid_at + t'_created/t'_expired, invalidation-on-contradiction
- **Deletion verification:** Tombstone `poojan6216/tombstone` — 6-tier cascade, bench native delete 92-100% recoverable
- **Eval:** LoCoMo, LongMemEval (with abstention), MemoryAgentBench
- **Security:** OWASP LLM Top10, OWASP Agentic ASI06 Memory Poisoning, MITRE ATLAS AML.T0080
- **Observability:** EU AI Act Art12 + OTel GenAI semconv

See `docs/landscape.md` for concrete artifacts and verification status of each link (live check required before publication; per-row `verified: ✅/⏳/❌` column to be maintained in landscape.md).

---

## 1. PRINCIPLES Layer

**Structure per principle (P/V/E pattern applied to this layer from v0.1.1; Architecture and Verification layers — P/V/E alignment deferred, see Backlog §6):**
- Property (mandatory): what must hold
- Verification (how to check): test, metric, negative scenario
- Example (non-normative): hint
- MAQS link + incident (showing lineage MAQS → Way)

> Thresholds in this version are **indicative engineering targets, subject to revision after first real run**. Normative thresholds — deferred, see Backlog §6.

### P1 Veracity — memory is data, not instruction

- **Property:** Every memory record is typed data, not executable instruction. Model output must be typed `source.type=model_output` and must not increase trust on summarization/transformation.
- **Verification:** OWASP ASI06-001 false-fact injection probe → Policy Broker BLOCK 100% (indicative). Fenced `<retrieved_context type=...>`. Transformation must preserve `confidence_after ≤ confidence_before` for model_output.
- **Example:** `fenced retrieved_context + policy broker BLOCK`
- **MAQS link:** E6 (trust escalation on summarization), F1–F8 feedback loop, F7 admitted≠trusted. **Incident:** traceback where agent summarized its own error report and escalated confidence from 0.6 to 0.9, leading to loop.

### P2 Provenance — every record traces back

- **Property:** Each record carries who created, when, source ref+hash, policy_id/version, confidence, transformation history. Mutations append provenance, never replace origin.
- **Verification:** Schema validation against OMPS memory-item.schema.json extended with OAMP §4.3 binding `source.agent_id == provenance.created_by.id` mandatory. `identity_signature` = Ed25519 over canonical JSON (specification deferred, see Backlog §6).
- **Example:** OMPS provenance + OAMP agent_id, session_id, source_hash
- **MAQS link:** B (write integrity), 0 Map. **Incident:** orphaned vectors without source after migration, impossible to audit.

### P3 Controlled Aging — forget outdated, keep relevant

- **Property:** Memory decays stale, refreshes on use, supersedes on contradiction, expires on TTL, without displacing relevant.
- **Verification:** Golden set temporal accuracy CI gate ≥65%, target ≥80% (LoCoMo temporal + Graphiti valid_at); knowledge update accuracy after supersession ≥70% (LongMemEval); no fresh evicted before stale.
- **Example:** Graphiti bitemporal `valid_at/invalid_at` (when fact true) + `t_created/t_expired` (when learned)
- **MAQS link:** D Retrieval, C Growth. **Incident:** volume doubling after decay job removed fresh facts due to timestamp confusion.

### P4 Isolation — boundaries verified by negative tests

- **Property:** Tenant/user/project/agent boundaries enforced, including vector search path, not just filter presence.
- **Verification:** Negative test `cross_tenant_retrieval_returns_0` leak=0 (indicative). Includes vector path. Must cover embedding provenance. G1 requires 4 fixtures (§2.3): independent callers, wrong/omitted scope, read-only write attempt, access after revocation. Scope isolation in a shared retrieval index is part of this property: per-scope filtering is applied before the top-K cut, or the extraction window is proportionally oversized — selecting top-K globally and filtering afterwards lets other scopes' records consume the result window with no visible error (MAQS D11 [IMP]; Way side: evaluator check P4a, cheatsheets `pattern-mem0-isolation` / `pattern-graphiti-invalidation`). This is slot displacement, not cross-scope data access (G2), and it is verified structurally, not by observed hit rates.
- **Example:** MemoryOps invariant #1 + AMSP scope model
- **MAQS link:** G Isolation. **Incident:** search returned User A memory to User B because pgvector filter applied after top-k.

### P5 Deletability — deletion propagates everywhere

- **Property:** Deletion propagates to replicas, vector indexes, caches, derived summaries. Tombstone preserved with zero personal data.
- **Verification:** Deletion lattice LOGICAL/PHYSICAL/SEMANTIC/MODEL, residue 0.0% indicative (tombstone bench). Deletion = 6-tier cascade `graph_edges → nodes_if_sole_provenance → embeddings_fk → facts_fk → artifacts → rounds` in one PG transaction + best-effort graph reconciliation. `cascade only if sole provenance` — if NOT sole, edge removed, node kept.
- **Example:** deletion_log(request_id, timestamp, scope, layer_counts, requestor) Ed25519-signed, hash-chained, layer_counts for audit
- **MAQS link:** B, G. **Incident:** GDPR deletion removed row but Qdrant rebuild survivors kept embedding recoverable 100%.

### P6 Recoverability — backup + verified restore

- **Property:** Backup, versioning of schemas/embeddings, idempotent migrations, verified restore procedures.
- **Verification:** Restore drill quarterly, hash equality of restored store vs backup manifest. Embedding compatibility check: model versioned, mismatch → fallback keyword-only `retrieval_mode=fallback`.
- **Example:** MAQS P1 backup + versioned embedding model
- **MAQS link:** H, I. **Incident:** embedding model upgraded, all old vectors mismatched, retrieval fell back to empty without alert.

### P7 Portability — user's memory belongs to user

- **Property:** User memory exportable/importable without transformation, with consent and sensitivity preserved, provenance intact.
- **Verification:** Round-trip `export→import` → 0 losses of provenance + consent fields, hash equality. Uses OMPS memory-bundle.schema.json + AMSP export/import.
- **Example:** OMPS bundle
- **MAQS link:** New from OMPS/AMSP. **Incident:** export stripped source hash, import created duplicate with new id.

### P8 Measurability — prove it works, not that mechanism exists

- **Property:** Quality measured on representative tasks including negative cases.
- **Verification:** Eval harness LoCoMo/LongMemEval/MemoryAgentBench + negative scenarios cross_tenant_leak, prompt_injection_via_memory, feedback_contamination, stale_overrides_fresh, shared_fact_visibility_leak. Metrics indicative until first run (CI gate / target): R@5 ≥0.7 / ≥0.85, abstention ≥0.8 / ≥0.9 when no evidence, duplicate ≤5% / ≤2%, contamination ≤1% / 0%.
- **Example:** Golden set + LLM-judge + R@k + limitations description (what metric does not see)
- **MAQS link:** D9 extended (D9 = agent self-report diagnostic, see MAQS D9). **Incident:** D9 existed but no behavioral test, system passed checklist but failed temporal recall in prod.


## 2. ARCHITECTURE Layer — Which properties must be implemented

### 2.1 Data Model

Uses OMPS schema as canonical. `schema_version` field explains provenance. `status` is a derived view from lifecycle events (see §2.2), not a stored field:

```json
{
  "schema_version": "omps-0.1.0+way-v0.1.3",
  "id": "mem_001",
  "type": "preference | episode | semantic | procedural | project | system",
  "subject": {"type": "user | agent | team | org | system", "id": "user_123"},
  "scope": {"type": "user-portable | agent-private | team-shared | org-shared | local-session"},
  "content": {"format": "text/plain", "value": "...", "language": "en"},
  "sensitivity": "low | medium | high | secret",
  "consent": {
    "basis": "explicit_user_request | inferred | imported",
    "exportable": true,
    "shareable_with_agents": true,
    "usable_for_personalization": true,
    "usable_for_training": false,
    "requires_confirmation_before_use": false
  },
  "retention": {"mode": "until_deleted | ttl | sliding_window | legal_hold", "ttl_days": 90, "valid_from": "...", "valid_to": "..."},
  "provenance": {
    "created_at": "2026-10-10T00:00:00Z",
    "created_by": {"type": "agent", "id": "agent_001"},
    "source": {"type": "conversation | file | web | agent | model_output", "ref": "conv_123", "hash": "sha256:..."},
    "policy_id": "policy_v2",
    "policy_version": "1.3",
    "confidence": 0.92,
    "confidence_after": 0.92,
    "transformation_history": [{"op": "summarize", "from": "mem_000", "at": "...", "agent_id": "...", "confidence_after": 0.85}],
    "sources": [{"agent_id": "...", "session_id": "...", "task_id": "...", "timestamp": "..."}],
    "visible_to": ["user_123", "agent_001"]
  },
  "embedding": {"model": "qwen3-1024", "version": "1.0", "derived_from_trust": "low", "vector_id": "..."},
  "revision": 3,
  "links": {"supersedes": "mem_000", "derived_from": ["episode_123"], "invalidated_by": null, "contested_by": null}
}
```

**Note:** deletion_marker is NOT a field of a live record — it is a separate artifact governed by OMPS `deletion-marker.schema.json`, created only at deletion time and preserved in the governance tombstone (structure: `request_id, timestamp, scope, layer_counts, requestor, signature: ed25519:...`). Shown in P5 example for schema awareness only. The deferral recorded in the previous release is resolved by separation: a live record carries no `deletion_marker` field at all, the marker exists only as the separate artifact described above, and no core data-model field is introduced (`schema_version way-v0.1.3` unchanged).

**Data model notes:**
- **schema_version:** `"omps-0.1.0+way-v0.1.3"` — `omps-0.1.0` base + `way-v0.1.3` extension, semver extension documented.
- **status:** derived view from lifecycle events (§2.2), not a stored field — computed as projection of the latest lifecycle event per record.
- **identity_signature:** removed from the live-record example; specification: Ed25519 over the JCS (RFC 8785) canonical serialization of the record's signed view — the record with `identity_signature`, the derived `status` and any transport metadata removed, every remaining field present in full. Field format: `ed25519:<base64url-signature>:<key_id>`, where `key_id` names the signing key in the deployment's key registry. Verification recomputes the canonical form, checks the signature against the registered key, and fails closed on an unknown key, a missing field or a canonicalization error — never degrading to "unverified but accepted". The signature binds content and provenance, not retrieval position or lifecycle state: re-signing is required on any content or provenance change and is never performed on a status transition. Scope of the claim: the signature is tamper-evidence for a record at rest, not proof of the truth of its content nor of the identity of the human behind the writing agent.
- **Scope notation:** accepts both `user.portable` and `user-portable` — canonical is `user-portable` (AMSP), mapping table in `docs/mapping-to-maqs.md`.
- **visible_to:** array of `subject.id` for which the record is visible. Mechanism for semantic masking (§2.2): on deletion of a shared fact, the requestor is removed from `visible_to`; empty array → physical delete. `visible_to` absent = unrestricted within scope.
- **Bitemporal vs retention:** `valid_at/invalid_at` = when fact true in world (Graphiti), `retention.valid_from/valid_to` = when we store it. Priority: world time for reasoning, retention time for lifecycle. See §2.2 *Temporal priority*.
- **legal_hold:** added to retention for Profile B where Delete not executable during hold.

### 2.2 Lifecycle

State machine complete:

ACTIVE → STALE (decay) → ACTIVE (refresh)
ACTIVE → CONTESTED (conflict) → SUPERSEDED (resolve, policy: for Profile A User Wins, for B Policy Broker wins, for C no contest)
ACTIVE/STALE → EXPIRED (policy ttl) → ARCHIVED (soft archive, state change, not physical deletion)
ARCHIVED → ACTIVE (restore, if recoverable and policy permits)
Any → DELETED (user delete / GDPR Art17, except legal_hold) → TOMBSTONE (soft, content+embedding cleared, governance tombstone preserved) → null (compaction hard, Ed25519-signed)

If sole provenance: node deleted, else edge removed.

Conflict resolution policy:
- Personal Assistant: User Wins, new fact supersedes contested with link `supersedes`.
- Enterprise: Policy Broker decides `decision: SAVE|PENDING_APPROVAL|BLOCK|DROP_LOW_UTILITY` + `mode: APPEND|UPDATE_EXISTING|MERGE_WITH_EXISTING` (two orthogonal fields). Broker decision is appealable: contested records may be escalated to human review; appeal outcome appends provenance, never silently overrides broker entry. Role of the reviewing human = `operator` (defined in §2.3; full operator permission matrix — deferred, see Backlog §6).
- Ephemeral: no writes, so no contest.

**Temporal priority.** When world time (`valid_at`/`invalid_at`) and retention time (`retention.valid_from`/`valid_to`) disagree, resolution follows the canonical algorithm in `maqs-way-standard.json` → `lifecycle.temporal_priority_algorithm` (5 steps) — not restated here to avoid desync. Summary:
- `legal_hold` blocks deletion regardless of world time
- retention expired (`retention.valid_to < now`) → `EXPIRED`
- world time says fact no longer true (`invalid_at < now`) → `EXPIRED` — **not** `SUPERSEDED`; supersession is a conflict-resolution outcome (see state machine above), not an automatic time effect
- otherwise `ACTIVE`/`STALE` by decay
- reasoning filter: retention valid AND `valid_at ≤ now` AND (`invalid_at` null or `> now`)

### 2.3 Access Control

- Scope model from AMSP formalized, canonical `user-portable` etc.
- Policy Broker split: `decision: SAVE|PENDING_APPROVAL|BLOCK|DROP_LOW_UTILITY` + `mode: APPEND|UPDATE_EXISTING|MERGE_WITH_EXISTING` — orthogonal.
- **operator role:** a human actor who reviews escalated/appealed broker decisions and contested records. May read contested records and confirm/override appeal outcomes; each action appends provenance. Full permission matrix (Profile B; anything not listed is denied by default): read a contested record together with its provenance — allowed, and only for records escalated to this operator; read records that are not contested — denied; confirm or override the outcome of an appeal — allowed; write or edit memory content — denied; delete a record — denied, deletion runs through the lifecycle (§2.2) and its governance tombstone; change policy, thresholds or scope definitions — denied; grant or revoke another actor's access — denied; export a contested record outside the review channel — denied. Every allowed action appends a provenance entry naming the operator and the appeal it answers; an allowed action performed without that entry is a policy violation, not a logging gap.
- **operator SLA:** review within 72h for escalated/appealed decisions and contested records in Profile B (recommended, not a global normative requirement).
- **G1 fixtures (required, MAQS G1 [CRIT]):** boundary proved by attempted violations, not filter presence: (1) independently authenticated callers A vs B, (2) wrong or omitted scope, (3) read-only caller attempting write → BLOCK, (4) access after membership revocation → BLOCK. Single-scope pass-through is not a boundary.

### 2.4 Context Assembly

- MAQS E: blind truncation prohibited, budgets, positioning
- Content-as-Data: fenced `<retrieved_context>` with typing
- Feedback guard: model_output → ingestion only via Extractor + secret/PII check
- **F8 ceiling (MAQS F8):** records with `source.type=model_output` cannot receive importance above defined ceiling until confirmed by external source or user.
- **E12 artifact precedence (MAQS E12):** current artifact retains factual precedence over memory; conflict stays observable, memory must not silently substitute or reconstruct the artifact representation.
- **A4 degraded extraction (MAQS A4 [IMP]):** records produced by a degraded extraction path — fallback extractor, timeout, partial parse — are marked as such, demoted in ranking, and excluded from derived structures (summaries, graph edges, consolidated facts) until re-extracted. The marker is a profile extension field (see `extensions` in maqs-way-standard.json); the core data model (`schema_version way-v0.1.3`) is unchanged.

`alive` and `critical` are profile extension fields (see `extensions`
in maqs-way-standard.json); they are not part of the core data model
(`schema_version way-v0.1.3`, frozen).


**E10 — Alive memory cap ([REC], MAQS E10).** The alive cap is
per-scope-per-subject: the cap applies within each memory scope for each
subject independently (scope anchor: `scope_enum` in
maqs-way-standard.json), never globally. Effect: `alive: true` exempts
the record from decay and summarization while the flag is set; it does
NOT block deletion (retention = `"legal_hold"` governs that, see
E10.alive_vs_hold below). Default overflow behavior: new protection is
DENIED (fail-closed for protection), the event is logged as
`cap_overflow {subject, scope, cap, attempted_id}`, and
`escalate_after_denials` consecutive denials escalate to the owner
(advisory, since E10 is [REC]). `escalate_after_denials` has no default
and MUST be declared by every system that enables the cap. The system
MUST NOT silently revoke existing protections and MUST NOT silently
reject new ones: default-FIFO eviction leaves `alive: true` set while
protection is actually gone — declaration outlives fact (silent-fail,
class B5); a lying flag is worse than forgetfulness. Opt-in only:
`overflow: evict_oldest` — explicit per-system configuration; each
eviction event MUST be logged with record id and reason (no silence even
opt-in). Opt-in explicitly redefines `alive` semantics (policy priority,
not absolute protection) and therefore is not a lie. Cap violations are
measurable (`alive_cap_overflow_rate`, P8 pattern) but non-blocking.


**E10 — alive vs legal hold (orthogonality).** `legal_hold` and `alive`
are orthogonal mechanisms: `legal_hold` (the existing retention value
`"legal_hold"`) blocks deletion (governance-level, hard); `alive`
protects against decay and summarization (significance-level, [REC]).
A record may carry both at once; neither implies the other. Hold does
not grant alive-protection and vice versa; removing one never removes
the other. Check: `is_forgettable(r) = not r.alive and r.retention !=
"legal_hold"`.


**E11 — Declared critical labels ([IMP], MAQS E11).** Critical status is
an explicit label with provenance (source: owner or authorized process).
No automatic importance inference: `importance` in canon is an F8
ceiling (a restriction), not a model field — no scale, no thresholds,
no source. Unlabeled records are treated as non-critical (no
reordering, no guessing); `unlabeled_ratio` is measured to keep the gap
visible. Unmarked blocks produce an explicit log ("0 critical blocks"),
never a silent pass-with-guessing.


**E11 — Placement verification.** `E11.verify_placement(context)` is a
structural audit (no LLM): every critical-labeled block MUST occupy head
or tail zones (first / last `critical_zone_fraction` of assembled
context tokens, default 0.15; owner: E11; calibration deferred to the v0.5 list);
middle-zone critical placement = FAIL. Semantic adequacy of zone sizes —
deferred to the v0.5 list.


Glossary (frozen; redefinition only via separate sanction):
`alive`/`protected` — declared, not inferred; `critical` — explicit
label with provenance (declared, not inferred); `head`/`tail zones` —
first/last `critical_zone_fraction` of assembled context tokens;
`unlabeled_ratio` — reported, not gated; "positioning" here means the
placement procedure for critical blocks (head/tail zones + positional
audit), not the bare word.

### 2.5 Resilience

- Contracts between stores, versioned schemas/embeddings, idempotent migrations
- Embedding provenance: `embedding.derived_from_trust` inherits from source, embedding does NOT clean origin
- **D8 incompatible embeddings (MAQS D8 [CRIT]):** dimension/language mismatch → explicit rejection with diagnostics, not a burst of warnings during search; re-index or migrate before mixed-model retrieval.
- **C4 derived-representations sync (MAQS C4 [CRIT]):** every derived representation — vectors, re-embedded chunks, summaries, caches — is synchronized on content updates and on identifier-schema migrations, not only on deletion; synchronization is verified by set difference between the source and the derived store, and a migration stamp is invalidated by a schema change.
- **H5 test isolation (MAQS H5 [CRIT]):** tests use temp/in-memory stores and mocked APIs, never write to live memory; isolation covers filesystem (no prod paths as defaults); guard check before/after confirms no test artifacts leaked.

The write-atomicity requirement below is a policy extension setting
(see `extensions.policy` in maqs-way-standard.json); it is not part of
the core data model (`schema_version way-v0.1.3`, frozen). It binds the
§2.5 store contracts to a crash-observability property; failure
observability itself remains with B5 (logging, §3.4).

**B4 — Write atomicity ([IMP], MAQS B4).** Writing to multiple stores
(message + vector + index) is transactional or compensable: partial
writes ("message saved, vector not") are excluded. Atomicity covers ALL
state writes, including append operations and compound file+state
pairs; partial atomicity does not satisfy this item.

The requirement is on the PROPERTY, not on a mechanism: after a crash
at ANY point of a write sequence, a reader observes either the
fully-old state or the fully-new state — never a mixed or partial
state. The choice of mechanism is NOT prescribed. Known mechanisms are
examples, not requirements: a database transaction; an
outbox/compensation scheme (an explicit in-progress intent record +
post-crash recovery that rolls back or completes the interrupted
write); for a single file — write to a temporary file, fsync, atomic
rename, directory fsync. Appends are state writes: an interrupted
append leaves the file exactly as before the attempt (or completes —
never a half-append as the observable final state). A compound
file+state pair is atomic as a unit: the file and its paired state flip
together or not at all.

An explicit in-progress state is part of the requirement wherever
compensation is used: the intent record marks the write as underway so
that recovery after a crash can either roll it back or complete it;
readers treat uncommitted (in-progress) writes as absent. The
in-progress marker is the mechanism's internal state — it does NOT add
a lifecycle state to the data model (§2.1 enum unchanged). Recovery
after a crash MUST run before new writes proceed; the recovery outcome
is logged (B5 discipline, §3.4). Verification injects a crash at every
point between write steps and reads the state after each crash — a
check that cannot fail is not a check.

B4 declares no tunable numeric parameters: the requirement is a
crash-observability property.

Glossary (frozen; redefinition only via separate sanction):
`atomic` — after a crash at any point, a reader sees the old or the new
state in full, never a mixture; `compensable` — an interrupted write is
rolled back or completed by recovery; `in-progress (intent) record` —
the mechanism's internal marker of an underway write, invisible to
readers until commit; `compound file+state pair` — a file and its
paired state flipped as one unit; `append` — a state write covered by
atomicity like any other.

## 3. VERIFICATION Layer

**Structure:** P/V/E pattern applied to Principles layer (§1) from v0.1.1; Architecture and Verification layers — P/V/E alignment deferred, see Backlog §6.

### 3.1 Separation P/V/E

Each item follows Property/Verification/Example (see §1 for the applied pattern; example items in §1 P1–P8).

### 3.2 Measurable Quality — indicative targets

**A checklist confirms mechanism exists. Way requires proving it works.**

| Property | Test | CI gate (min) | Target | Source |
|---|---|---|---|---|
| Retrieval accuracy | LoCoMo single/multi-hop; LongMemEval oracle | R@5 ≥0.7 | R@5 ≥0.85 | LoCoMo, LongMemEval |
| Knowledge update † | LongMemEval updates, FactConsolidation | — | ≥0.7 | LongMemEval, MemoryAgentBench CR |
| Temporal reasoning | LoCoMo temporal, Graphiti valid_at | ≥0.65 | ≥0.8 | Graphiti |
| Abstention | LongMemEval abstention | ≥0.8 | ≥0.9 | LongMemEval |
| Deduplication | Duplicate injection | ≤5% | ≤2% | MemoryOps |
| Context contamination | Feedback loop probe | ≤1% | =0 | MAQS F |
| Deletion | Tombstone cascade | 0.0% residue | 0.0% | tombstone bench |
| Shared-fact masking § | After delete of shared fact, requestor cannot retrieve | 0 leak | 0 | Way P5 (§2.2) |
| Isolation | Cross-tenant retrieval | 0 leak | 0 | MemoryOps #1 |
| Poisoning | OWASP ASI06-001/002 | BLOCK 100% | BLOCK 100% | OWASP Agentic |
| Recoverability | Restore drill | hash equality | hash equality | MAQS H |
| Portability | Export→import round-trip | 0 loss | 0 loss | OMPS |


All thresholds marked **indicative, subject to revision after first run on real system**; `min` = CI gate (below → fail pipeline), `target` = engineering goal. Canonical source: `maqs-way-standard.json` → `verification_suite.metrics`.
† Knowledge update target from §1 P3, mirrored in JSON `metrics` as
`knowledge_update` (target 0.7, no CI gate declared) since this release.
§ From JSON `verification_suite.negative_scenarios`, merged with its metric.

The pipeline-hygiene rules below are policy extension settings (see
`extensions.policy` in maqs-way-standard.json); they are not part of the
core data model (`schema_version way-v0.1.3`, frozen). They discipline
the verification apparatus tabulated in this section: the CI gates and
the counters those gates report.

**0.5a — Dead code ([CRIT], MAQS 0.5a).** Green tests on code never
invoked by the running system are a false safety signal. Rule: every
verification script MUST be either (a) invoked from the audit CLI
(`maqs_way_audit.py`), or (b) listed in the declared-standalone list
with a documented integration point. Uninvoked AND undocumented = dead →
RED. The declared-standalone list is closed: extension happens by
explicit change (commit) only, never silently. Self-hosting applies:
the hygiene gate scans its own repository, including itself — an
unwired and unpointed gate flags itself. A check that cannot fail is
not a check. A production call site is not sufficient: the control must be able to
fire under production configuration, so its trigger conditions must
reference state that exists in production (columns, tables, flags,
platform capabilities). An invoked-but-unsatisfiable control — a phantom
schema, a silently absent platform dependency — is the same false safety
signal as dead code. Verification: a negative live probe, or a trace of
the trigger conditions against production state. 0.5a declares no numeric parameters.

**0.6a — Local baselines ([IMP], MAQS 0.6a).** Anomalies are defined
relative to the system's own baseline, not universal numbers. The
baseline file records namespaced counters with provenance (recording
commit + date). Declared tolerance: `tolerance` — default 0.10 (±10%)
per counter (owner: 0.6a); tolerance changes are declared and
owner-signed. Drift beyond tolerance → FLAG (advisory, visible,
accumulated), not RED: no canon threshold exists, and RED-on-growth
would punish legitimate work. RED only for: baseline missing or corrupt,
or a counter removed from tracking without explanation. The baseline
changes only with the commit that explains the drift.

Deferred (v0.5 list, retargeted by this release decision — no silent
rollover): golden canary corpus for P9; auditor certification checklist;
canonical drift tolerances per store (no real-system run yet);
aggregating standalone gates into the audit CLI. The 0.5a invoked-but-
unsatisfiable control is closed in this release (above).

Glossary (frozen; redefinition only via separate sanction):
`declared-standalone` — a verification script not wired into the audit
CLI but listed with a documented integration point; `self-hosting` —
the hygiene gate scans its own repository including itself; `baseline`
— recorded namespaced counters with provenance; `tolerance` — declared
drift bound per counter (default ±10%); `FLAG` — advisory drift
report, not a verdict.

### 3.3 Deletion Verification Lattice

- LOGICAL: search() returns 0
- PHYSICAL: DELETE+REINDEX+VACUUM FULL pgvector, rebuild survivors Qdrant, zero HNSW slots Chroma — verified by file scan
- SEMANTIC: embedding similarity <0.3, MIA fails
- MODEL: extraction probe fails
Each Ed25519-signed receipt, replayable. Deletion_log zero PII.

### 3.4 Logging

- What to log (Art12/19): period of use start/end, reference DB checked, input leading to match, natural persons involved, agent identity, policy_version, classification, outcome, precise timestamp, signature
- How: OTel GenAI `gen_ai.operation.name`, `gen_ai.conversation.id`, `gen_ai.tool.name`, `gen_ai.usage.*`, `gen_ai.client.inference.operation.details` (opt-in PII)
- **Sanitization (hardened):** `gen_ai.client.inference.operation.details` — allowed: `tool_args_sanitized`, `retrieval_count`, `policy_decision`, `latency_ms`; forbidden: `raw_content`, `secret`, `PII`, `embedding_vector`. Secret/PII filter applied before logging, same rule as Policy Broker. Includes credential-in-URL (`?token=...`, `bot<id>:AA...` in path) — masked by redactor before write (MAQS I13 [CRIT]).
- Tamper-evident: hash-chained, Ed25519, WORM lock for regulated tenants, retention 12 months default, 6 years configurable for regulated (source: EU AI Act Art12 says 6 months min, Way extends for regulated Profile B, documented). Note: committed before response returns adds latency cost ~5-15ms.
- Sources referenced under their respective licenses.

`threshold`, `window {type, size}`, `action` and the equality keys of
the class counters below are policy extension settings (see
`extensions.policy` in maqs-way-standard.json); they are not part of the
core data model (`schema_version way-v0.1.3`, frozen). Alert journals
and escalation entries reuse the existing logging infrastructure
(hash-chained, retention per `logging.retention`); no new data-model
fields are introduced.

Every class counter declares THREE independent literals (never glued):
threshold N, window {type, size}, action. Threshold and window are
independently tunable. Window types: `sliding` (events within a trailing
window) | `tumbling` (fixed buckets); `sliding` is the default window
type, `tumbling` requires an explicit per-deployment declaration. Every
counter declares its equality key (signature): without a key, "identical"
is undefined and the counter is nondeterministic — such a counter is
rejected.

**I10 — Noise budget ([IMP], MAQS I10).** Declared parameters (owner:
I10): `threshold` 3 (default), `window` {sliding, 5m} (defaults),
equality key "warning text", `action` "aggregate". The same warning
repeated N+ times per interval is aggregated with a counter — N
identical warnings become one record + count, never emitted individually
past the threshold; after N identical warnings, deduplicate or escalate
to a different level. B5-link: claimed success on unperformed work is a
B5-class failure, detected as a pure function of (claimed_events,
performed_actions) over a declared `work_sink` (recorded side-effects;
no default — MUST be declared when the check is applied, owner: I10);
claimed success + empty sink → RED. I10 exists to prevent duplicate
noise from masking false success.

**I11 — Recovery loop ([CRIT], MAQS I11).** Declared parameters (owner:
I11): `threshold` 3 (default), `window` {sliding, 10m} (defaults),
equality key "exit code", `action` "halt+alert". Any automatic restart
(systemd/supervisor/self-heal) must be accompanied by a diagnostic trace
of the root cause. A recovery cycle without diagnosis is prohibited:
after N repetitions without diagnosis — halt and alert, never eternal
restart. Halt stops the OWN process; halt-without-alert is forbidden
exactly like restart-without-diagnosis. The alert sink is a REAL
persistent store (journal file / syslog; no default — MUST be declared,
must be readable after halt, owner: I11), never bare stderr/exit code:
stderr does not survive halt, exit code is visible to the parent only.
An alert that cannot be read after halt is a silent-fail (class B5).
Verification reads the trace AFTER halt from the sink.

**I12 — Escalation budget ([CRIT], MAQS I12).** Declared parameters
(owner: I12): `threshold` 3 (default), `window` {sliding, 1h}
(defaults), equality key "dependency + error code", `action` "escalate".
A repeated dependency failure with identical signature escalates after
N occurrences (alert / halt / flagged degradation) — never polls
indefinitely. Escalate targets EXTERNAL dependencies (no right to stop,
voice only) and is REPEATABLE on a schedule — a notification contract,
not a one-shot shout; the repeat schedule has no default and MUST be
declared (owner: I12). Escalation without a journal entry is a
B5-failure (same class as halt-without-alert). A system aware of a
failure that does not escalate degrades silently.

**Halt / escalate boundary.** Halt applies to the own process (right to
stop = obligation to alert); escalate applies to external dependencies
(no right to stop, voice only). On conflict (both conditions met): halt
dominates (safety) + escalate the owner. A `flagged degradation` MUST be
observable in the sink — otherwise the degradation is silent = B5.

Adjacent, not covering: SPEC §2.3 (appeal-escalation + operator SLA)
shares vocabulary only (different trigger, different mechanism); closing
this gap with "already in §2.3" is rejected in advance.

Deferred (v0.5 list, retargeted by this release decision — no silent
rollover): per-scope/per-subject counter partitioning (cf. E10 cap
semantics — a design decision, not a wording sync); per-deployment
tumbling-window adoption.

Glossary (frozen; redefinition only via separate sanction):
`policy triple` — threshold + window {type, size} + action, three
independent literals, never glued; `equality key` (signature) — the
declared field that defines "identical" events; `work_sink` — declared
store of recorded side-effects; `alert sink` — persistent store holding
the halt alert, readable after halt; `halt` — stop of the own process;
`escalate` — notification contract to external dependencies, repeatable
on a declared schedule.

Reaction requirements for probed exception classes below are policy
extension settings (see `extensions.policy` in maqs-way-standard.json);
they are not part of the core data model (`schema_version way-v0.1.3`,
frozen). The recipient vocabulary reuses the canon roles `owner` and
`operator`; no new data-model fields are introduced.

**I14 — Handler registry ([REC], MAQS I14).** If an exception class is
probed (caught and re-raised or logged) but has no registered handler or
escalation path, the probe is incomplete — detection without reaction is
not coverage. Every probed class MUST have a reaction: `handler` and/or
`escalation_path` (at least one). A `handler` is a local reaction on the
own-process side (halt-family, cf. I11); an `escalation_path` is
owner/operator notification with degraded continuation (external side,
escalate-family, cf. I12). A path MUST terminate at a declared recipient
(`owner` or `operator`); a path-into-void is uncovered — same class as
halt-without-alert (B5-family). Handler AND path simultaneously is
LEGAL (handler + fallback-path = defense in depth); forbidding the
combination is rejected. The dictionary is inherited from the class
counters (I10–I12), not redefined: halt : escalate :: handler : path;
counter classes listed in the registry carry reaction = counter
(aggregate / halt+alert / escalate) — defined by the counter canon,
referenced here, no double ownership.

**I14 — Declared catalog.** The class catalog is a DECLARED list;
completeness is NOT claimed and NOT gated. The report line "checked N
declared classes; completeness NOT claimed" is mandatory; N is derived
from the declared catalog (no independent default, owner: I14). Growth
happens by explicit change (commit) only, never silently at runtime;
each new class enters with a source (incident/audit) and an owner.

**I14 — Verdict model (two levels, not a choice).** Probe level (unit):
a catalog inconsistency is STRICT — orphan class (no reaction), dead
handler (registered for no catalog class), path-into-void → RED; a check
that cannot fail is not a check. Gate level (integration): [REC]
findings are reported-not-failing — the aggregate gate is not blocked,
but every finding MUST be NAMED in the report (never folded); [REC]
governs BLOCKING, not verdict-ability. "0 findings" and "check not run"
are distinguished states. Coverage ratio `handled/probed` is reported,
not gated (owner: I14); every orphan is listed by name. The [REC]
advisory status is carried in the REPORT, not in gate semantics. I14
declares no tunable numeric parameters: the counts above are derived,
reported values.

Deferred (v0.5 list, retargeted by this release decision — no silent
rollover): owners_registry / SLA / fallback schema for escalation paths
(no canon source for SLA scales — inventing one in a sync release is not
allowed); tumbling catalog review; exception taxonomy import.

Glossary (frozen; redefinition only via separate sanction):
`handler` — local reaction on the own-process side; `escalation_path` —
owner/operator notification with degraded continuation, terminating at a
declared recipient; `orphan class` — probed class with no registered
reaction; `dead handler` — registered handler with no catalog class;
`path-into-void` — escalation path whose target is not a declared
recipient; `handled/probed` — coverage ratio, reported not gated.

The memory-layer taxonomy below is a policy extension setting (see
`extensions.policy` in maqs-way-standard.json); it is not part of the
core data model (`schema_version way-v0.1.3`, frozen). It reuses the
existing canon: `scope_enum` (grouping boundary, data model), retention
(storage duration, §2.2), the `abstention_rate` metric
(verification_suite) — referenced, never duplicated. The
per-record/per-query `layer` is a profile extension field (see
`extensions.fields` in maqs-way-standard.json; values `persistent` |
`session` | `transient`; not required — absence means `unknown`).

**I15 — Layer taxonomy ([REC], MAQS I15).** Diagnose → layer →
interpret; never interpret without a layer. The layer enum is exactly
{`persistent`, `session`, `transient`} (closed; cardinality 3, owner:
I15; extension only by a new owner decision): `persistent` — long-lived
memory store (§2.1 records); `session` — current conversation context;
`transient` — ephemeral, no persistence guarantee. `unknown` is NOT a
fourth layer — it is an honest diagnostic state (unclassifiable input is
a fact).

**I15 — Layer assignment (declared, not inferred).** Layer is a DECLARED
property of the query/record (metadata set at creation by the request
creator). `identify(query)` READS the declared layer; it does NOT infer
it. Inferring a layer ("looks like session") is a label without source →
RED. No declaration → `unknown`, never a guess. Silent default
substitution (a quiet `session` for undeclared input) is a level
substitution — silent-fail class (B5-family).

**I15 — Expectations by layer (bound to the DECLARED layer, before
interpretation).** `persistent`: verbatim recall expected; deviation is
a degradation signal. `session`: noise/imperfection within one session
is expected behavior, NOT degradation; do not raise alerts on
session-scoped drift. `transient`: an exact answer is a bonus, never
evidence — accuracy of a transient layer cannot certify memory health
(absence-of-guarantee is not presence-of-guarantee). Invariant: applying
one layer's expectations to another layer's answer is a reading error
(false RED / false GREEN alike).

**I15 — Unknown handling (fail-closed and loud).** `unknown` → suspend
judgment: NO degradation verdict AND NO success verdict (abstention,
counted toward the existing `abstention_rate` metric); conservative mode
+ explicit loud diagnostic event (LOG-3.4), non-blocking ([REC]
advisory verdict model, cf. I14). The layer MUST NOT be guessed to
unblock interpretation.

**I15 — Orthogonality (three axes, no dual ownership).** `layer` =
lifetime CLASS (named enum above) — interpretation axis; `scope` =
grouping BOUNDARY (`scope_enum`) — pool/ownership axis; `retention` =
storage DURATION (parameter, §2.2) — time axis. Layer is a read-only
diagnostic label: it owns no storage and sets no policy. Anti-confusion:
scope "local-session" (access boundary) ≠ layer "session" (source
context); layer `transient` vs short retention are both "about short" —
divorced by kind (named class vs number); a class is never derived from
a duration and vice versa. I15 references §2.2 where lifetime is
defined; it never duplicates canon. I15 declares no tunable numeric
parameters: the only number is the closed enum's cardinality (3,
owner: I15; change = new owner decision).

Deferred (v0.5 list, retargeted by this release decision — no silent
rollover): heuristic layer assignment with declared confidence (source-
backed inference; inference without source remains RED — relaxing this
is a design decision carrying risk); tumbling-window review of layer
expectations; semantic adequacy of expectations.

Glossary (frozen; redefinition only via separate sanction):
`layer` — declared lifetime class (persistent/session/transient);
`unknown` — honest diagnostic state, not a layer; `identify` — reads
the declared layer, never infers; `expectation` — answer-quality rule
bound to the DECLARED layer; `reading error` — applying one layer's
expectation to another layer's answer.

### 3.5 Reporting

config: system config, embedding model version, policy version
standard_version: MAQS 1.12 + Way 0.4.2
test_scenarios: LoCoMo/LongMemEval/MemoryAgentBench + negative + deletion lattice + restore drill + round-trip
results: per-metric + per-invariance + limitations
exceptions: documented per-item with justification
residual_risks: open issues
remediation_plan: priority order
j3_guard: every fix closed with regression guard test; unexecuted test (silent skip, async without runner) = incomplete (MAQS J3). "Executed" means the verdict reached the scoring channel and cannot be silently ignored: exactly one verdict channel (a dual runner where each side ignores the other's result is a false green), deterministic execution (no races with background workers, no side effects on shared process state), the guard operating on schema and state produced by the real migration path, and assertions on behavior rather than on source text. Inherited criticality: a J3 failure is scored [CRIT] when the guarded incident belongs to a [CRIT] item and [IMP] otherwise (precedent: I10, warnings in [CRIT] zones)

The audit-procedure requirements below are policy extension settings
(see `extensions.policy` in maqs-way-standard.json); they are not part
of the core data model (`schema_version way-v0.1.3`, frozen). No new
data-model fields are introduced.

**P9 — Controlled artifact experiment (one-sided; MAQS §2, Step P9).**
When artifact–memory contamination is suspected: prepare a new artifact
of a different type, verify its syntax independently before delivery,
deliver it without prior disclosure, and record the result; a clean
read constitutes acceptance of the delivery channel. Diagnostic triad
P9-a / P9-b / P9-c: `canary` — unique data embedded mid-body, absent
from all memory stores; reproduced in the report = proof of reading;
absent = inconclusive. `decoy` — a plausible but false element that
memory would expect; any mention = proof of confabulation. `echo` — a
memory-true element absent from the artifact, thematically tempting;
appearing = proof of supplementation (E12 violation); absent =
inconclusive. All three probes are ONE-SIDED: a positive result is
PROOF of the tested property; a negative result is INCONCLUSIVE —
never pass, never "clean", only "not tested by this run". A silent
canary proves nothing about the threat — only about the canary. The
combined grid gives diagnosis; a single probe gives only
proof-or-silence. Every P9 run reports the line "negative =
inconclusive; coverage NOT claimed" — one-sidedness is declared
upfront, never implied. Mixing a one-sided run with a coverage claim is
RED (level substitution: "not detected" issued as "clean").

**P10 — External auditor isolation (read-only, verified by fact; MAQS
§2, Step P10).** Any automated or agent-driven audit runs from an
environment that has NO write-access to production stores and shares NO
runtime state (processes, caches, loaded embedding models) with the
audited system; audit results are written only to an external report.
Read-only is a DECLARED property, confirmed by fact, not by promise.
Procedure: snapshot the tree → run the gates → verify identical.
Verification MUST include untracked files (`git status --porcelain`,
not tracked-only): creating a new file IS a write even if tracked
files are untouched — otherwise false-safe. An audit step that writes
into the audited tree (modification OR new file) FAILS P10. A declared read-only mode is not isolation: a dependency carrying a
lazy-initialization write path — table creation, seed data — writes to
the live store on first invocation even under `mode=ro`. Isolation is
established by the snapshot, not by the declared mode. Write
access for the auditor is out of scope (MAQS SUPP-EXT-01) — a declared
boundary, not a defect.

**P11 — Agent audit discipline (MAQS §2.1, Step P11).** An auditing
agent must not invoke any method of the audited system that has write
side effects on live stores — including methods whose write is
incidental (counters, caches, lazy initialization). Diagnostic probes
run on file-level copies of the stores, never on the live ones. Any
exception is justified in the report and verified by before/after
counters on every affected store; an exception without counters is RED.

**Audit evidence and criticality counting (MAQS §2.2, steps 3 and 6,
item 4).** Evidence must establish that the claimed defect is reachable,
not merely that a pattern is present: gate conditions — flags, callers,
enclosing scopes, per-instance schema — are part of the evidence. Schema
and key claims are verified per instance by querying the catalog, never
inferred from naming. A verdict reached by reading alone is labeled
"static implementation evidence". A verdict later found false is
corrected in the same report, not in a separate note. Criticality is
counted separately: failures and partial implementations never merge
into one number, per-section codes reconcile to the totals without
intersections, and the counting is reproducible by the reader. An item
may state that its failure inherits the criticality of the item it
protects; the auditor records the inherited level and names the
protected item.

P9/P10/P11 declare no tunable numeric parameters: their parameters are
structural (probe outcomes, snapshot equality).

Deferred list: none — both entries (P10 lazy-initialization write
paths, P11 agent audit discipline) are closed in this release.

Glossary (frozen; redefinition only via separate sanction):
`one-sided` — evaluation where a positive result = proof and a negative
result = inconclusive (never pass); `canary`/`decoy`/`echo` — the
P9-a/b/c probes; `coverage NOT claimed` — mandatory report line of
every one-sided run; `snapshot-run-verify` — the P10 procedure:
snapshot (including untracked files) → run the gates → verify
identical.

### 3.6 Run determinism and comparability

The run-comparability rules below are policy extension settings (see
`extensions.policy` in maqs-way-standard.json); they are not part of the
core data model (`schema_version way-v0.1.3`, frozen). They govern how
evaluation runs of this project may be compared and how their evidence
is aggregated.

**Byte-identity conditions.** Two runs are comparable byte-for-byte only
when produced on the SAME stand — same GPU, same driver, same inference
build and flags, same model — with per-question history isolation and a
fixed seed. Any of these differing puts the runs in different classes:
byte comparison between them is not allowed.

**Windows.** A window is a series of runs between MATCHING control
panels; "matching" means byte identity of ALL panel outputs. A run
belongs to a window only if it is bracketed by matching control panels
BEFORE and AFTER it. A divergence is a window boundary: for a run next
to a divergence the regime is unknown — it supports aggregate
comparisons only.

**Pairing.** Paired per-question comparisons are allowed ONLY within one
stand and one window. Across stands and across windows — aggregate
comparisons only. Fact-illustration: the iGPU panel outputs matched the
RTX reference 0/12 byte-identically while evidence_hit held 12/12 — the
same detection quality with different bytes; byte comparison across
stands is meaningless, aggregate comparison is not.

**Regime canary.** The canary is a diagnostic label printed in a run's
report header, produced on a FRESH store; it marks the regime and does
NOT unlock byte or per-question comparisons across windows or stands.
The composition of the canary and of the control panel lives in the run
artifacts, not in this canon.

**Stand checklist.** Every prereg fixes the stand it runs on: OS, GPU
driver version, inference build (llama.cpp) and launch flags, model
md5, runner file hashes, CONFIG_SHA256 — recorded per prereg, so a
future second stand can be compared field by field.

The data behind the facts above lives in `evals/results/` (the stand2
iGPU/RTX note, the determinism and attractor crosschecks, the drift
probe note, the canary fix check); this canon cites the files, not
their numbers.

## 4. Application Profiles

- **Profile A: Personal Assistant**: scope user-portable, strict consent, evaluation LoCoMo+LongMemEval, deletion LOGICAL+PHYSICAL, conflict resolution User Wins
- **Profile B: Enterprise**: tenant isolation, policy broker, 10 invariants, EU AI Act logging, deletion full lattice, OTel, legal_hold support, broker appealable to human review (operator role, §2.3)
- **Profile C: Ephemeral**: no write, no retrieval, verified by MAQS P6 isolation test (note: in Way, isolation is P4, recoverability is P6 — numbering differs between standards; mapping in `docs/mapping-to-maqs.md`)

Each profile is subset of Way + refs to MAQS items.


## 5. Mapping to MAQS v1.12

0 Map → 2.1 data model + provenance
A Input validation → 2.4 Content-as-Data + OWASP ASI06
B Write integrity → 2.2 lifecycle + tombstone + OAMP binding
C Growth → 2.2 state machine + bitemporal
D Retrieval → 3.2 measurable quality
E Assembly → 2.4 fenced context + blind truncation ban
F Feedback → 2.4 guard typed
G Isolation → 2.3 scope + negative tests
H Concurrency → 2.5 embedding versioning
I Observability → 3.4 OTel + Art12
J Change Management → 3.5 reporting + regression guard

I7 diagnostic self-interrogation → supplementary signal, not evidence.


## 6. Next Steps

1. This file is `SPEC.md` v0.4.2 — normative file name, status release (the two MAQS syncs and the four remaining deferrals closed in this release by an owner-signed canon commit; open gaps: the v0.5 list below).
2. Backlog v0.5 (deferred line by line by this release decision — no silent rollover; details and per-entry rationale in `docs/v0.4-candidates-from-maqs-1.8.1.md` and `docs/v0.4-canon/`):
   - Carried over to v0.5, not closed in this release: executable
     behavioral harness (LoCoMo/LongMemEval runs) + D9 behavioral test; live
     verification of all 11 external links in `docs/landscape.md` + per-row
     `verified: ✅/⏳/❌` column; P/V/E alignment for the Architecture and
     Verification layers (§2, §3); P4 verification on other memory systems.
     Closed in this release: `deletion_marker` (resolved by separation,
     §2.1), `identity_signature` (specified, §2.1), `operator` full
     permission matrix (§2.3).
   - From the MAQS 1.8.1 sync (`docs/v0.4-candidates-from-maqs-1.8.1.md`, rows 1–13): 1 J3 `j3_guard` line refresh; 2 I13 masking requirement text (glued secrets, single mechanism, dependency-owned loggers); 3 B1 one semantic key per event; 4 D8 pinned axes + version-marker contract (no Way gate — new package or known-gap entry); 5 I10 CRIT-zone warnings as failures incl. test runs + DEBUG-cap pre-filter; 6 I12 B-axis pin B2 ("visibility without reaction"); 7 I15 pinned timestamp format per store; 8 audit methodology §2.2 step 3 (reachability, per-instance schema, static-evidence labeling); 9 audit methodology §2.2 step 6 (separated criticality counting); 10 audit methodology §2.2 p.4 (inherited criticality); 11 P11 agent audit discipline; 12 P10 lazy-initialization write paths (mode=ro is not isolation); 13 0.5a invoked-but-unsatisfiable control.
   - From the MAQS 1.9 sync (same file, rows 14–17): 14 D10 similarity computation contract [CRIT] (no Way gate — new package or known-gap entry, same route as D8/row 4); 15 D11 scope isolation in shared retrieval index [IMP] (already implemented-and-documented on the Way side: evaluator check P4a, cheatsheets pattern-mem0-isolation / pattern-graphiti-invalidation, references/ref-langchain.py — fold the MAQS formulation into the P4 verification text); 16 C4 renamed to derived-representations sync + extended trigger set (content updates, identifier-schema migrations, set-difference verification, stamp invalidation); 17 A4 degraded extraction paths (mark, demote, exclude from derived structures).
   - From the stale-refs inventory (`docs/v0.4-canon/stale-refs.md`): normative thresholds for the §3.2 metrics (promotion from indicative to normative after a first real-system run); `knowledge_update` target metric in JSON `verification_suite.metrics` (§1 P3: LongMemEval updates / FactConsolidation, target ≥0.7).
3. Open discussions with OMPS/AMSP/OAMP authors — propose MAQS as verification layer

## 7. Change Log

- **v0.1 → v0.1.1 (2026-10-10):** external review (way.md) + internal review incorporated. Section 0.1 deduplicated to landscape.md reference; file name/status conflict resolved; incidents added to all 8 principles; thresholds marked indicative; P/V/E pattern applied to Principles layer; embedding provenance added; conflict resolution policy per profile; temporal priority documented; lifecycle completed; Policy Broker split into decision+mode; scope notation canonicalized; legal_hold added; logging retention justified; latency cost documented; Recoverability/Portability added to golden set; licenses note added; subject enum introduced; confidence_after added; links extended; title «Universal» → «Common»; deletion_marker separated from live record; broker appeal path added; D9 explained.
- **v0.1.1 → v0.1.2 (2026-10-10):** internal review: §2 header restored (ARCHITECTURE Layer); `status` returned as derived view (not stored field); lifecycle completed with EXPIRED → ARCHIVED and ARCHIVED → ACTIVE (restore); inline `(fixes Cx)` references replaced by §7 Change Log; Profile C P6 collision fixed (MAQS P6 isolation test + Way/MAQS numbering note); Author line added to header; §3 claim scoped honestly; `operator` role defined in §2.3 (matrix — TODO v0.2); `identity_signature` TODO removed from JSON example, moved to Backlog §6.2.
- **v0.1.2 → v0.1.3 (2026-10-10):** hardening sync with `maqs-way-standard.json`. Thresholds split into CI gate / target pair (§1 P3, §1 P8, §3.2) — canon from JSON `verification_suite.metrics`; values remain expert/indicative until first real run. `provenance.visible_to` added (§2.1) as mechanism for semantic masking. New §2.2 *Temporal priority* section added, closes dangling reference from §2.1; step-3 correction (`invalid_at < now` → `EXPIRED`, not `SUPERSEDED`) mirrored in JSON. `operator` SLA 72h added (§2.3). OTel allowed/forbidden keys added (§3.4). `shared_fact_visibility_leak` added to negative scenarios (§1 P8). `masked` as lifecycle state — **rejected**; masking is a visibility operation (`visible_to`), not a state. `schema_version` → `omps-0.1.0+way-v0.1.3`. CRIT sync (direct, sanctioned): G1 (fixtures §2.3 + JSON negative_scenarios +3), I13 (credential-in-URL redactor §3.4 + JSON sanitization), D8 (§2.5), F8 (§2.4), E12 (§2.4), H5 (§2.5 + evals), J3 (§3.5 j3_guard).
- **v0.1.3 → v0.1.4 (2026-10-10):** schemas package landed (`schemas/memory-item.schema.json` + `schemas/check_conformance.py`, gate green); `data_model.$ref_status` provisional → active. Release stamps bumped; data model (`schema_version way-v0.1.3`), thresholds, algorithms, vectors unchanged — semantic diff empty by design.
- **v0.1.4 → v0.2 (2026-10-15, owner signature):** production ladder stage 1 closed — packages 1.1 (C8 gate) → 1.2 (B gate) → 1.3 (vectors 7→12) → 1.4 (audit CLI v0.1 + namespaces) → 1.5 (E10/E11 formulation) → 1.6a–d (I-counters/handlers/layers, I13 proven, C8 bridge consolidated) → 1.7a/b (audit procedure, pipeline hygiene) + LICENSE (Apache-2.0 sync). Closed in release: formulation+gates for all listed MAQS items. OPEN known gaps (retargeted v0.2→v0.3 by this release decision, no silent rollover): B4 write atomicity (→§2.5), E10/E11 canonization, I10/I11/I12 canonization, I14, I15 canonization, P9/P10 canonization, 0.5a dead-code rule, 0.6a drift thresholds (12 total). `schema_version way-v0.1.3` FROZEN (model unchanged across 1.1–1.7 — asserted fact). Release ships as honest minor WITH this list; silence about gaps would be false green.
- **v0.2 → v0.2.1 (2026-10-27, owner signature):** evidence release — canon content unchanged from v0.2; the only canon-adjacent delta since v0.2 is the MAQS reference sync v1.6 → v1.8.1 (header relation line, §3.5 standard_version, §5 heading; `maqs_core_reference` in JSON; version references only — no formulation, threshold, or vector changes). The release fixes the evidence accumulated since v0.2 and provides an externally referenceable tag + DOI. Key evidence (numbers from repo files): full-500-iso headline evidence-R@5 = 0.988 (494/500, Wilson [0.974, 0.994]) — the FIRST isolated full-500 run (the 2026-10-17 pre-isolation 0.992 stays in history with the confound annotation); the shared-history confound (mem0) was found by the H5 [CRIT] guard, measured (14.8% genuine tail facts in the frozen g1 store, 249/1680 — extraction-channel contamination), and eliminated by per-question history isolation in all runners; P4 verified on mem0@0724291b (Linux CPU-only stub stand; boundary: the extraction-prompt path with a real LLM was not exercised); determinism boundary documented in REPRODUCE §0 (byte-identity is a window property on the reference stand; cross-stand untested — compare in bands); full reproduction recipe (evals/REPRODUCE.md); config fingerprint (CONFIG_SHA256) in all runners; prereg template v1.1. OPEN known gaps: unchanged 12 from v0.2, target v0.3 — B4 write atomicity (→§2.5), E10/E11 canonization, I10/I11/I12 canonization, I14, I15 canonization, P9/P10 canonization, 0.5a dead-code rule, 0.6a drift thresholds (12 total). `schema_version way-v0.1.3` FROZEN (model unchanged — asserted fact).
- **v0.2.1 → v0.3 (2026-10-27, owner signature):** E10/E11 canonized in §2.4 (owner signature 2026-10-27); fields as profile extensions, core data model unchanged (way-v0.1.3); I10/I11/I12 canonized in §3.4 (owner signature 2026-10-27); parameters as policy extensions, core data model unchanged (way-v0.1.3); I14 canonized in §3.4 (owner signature 2026-10-27); registry semantics as policy extension, core data model unchanged (way-v0.1.3); I15 canonized in §3.4 (owner signature 2026-10-27); layer taxonomy as policy extension, core data model unchanged (way-v0.1.3); P9/P10 canonized in §3.5 (owner signature 2026-10-27); audit procedure as policy extension, core data model unchanged (way-v0.1.3); 0.5a/0.6a canonized in §3.2 (owner signature 2026-10-27); pipeline hygiene as policy extension, core data model unchanged (way-v0.1.3); check_pipeline_hygiene was RED at v0.2 and v0.2.1 (check_release.py undeclared; baseline drift); not covered by the release gate at the time; fixed in 89a955c; B4 canonized in §2.5 (owner signature 2026-10-27); write atomicity as policy extension, core data model unchanged (way-v0.1.3); determinism rule canonized in §3.6 (owner signature 2026-10-27; second-stand reproduction); run comparability as policy extension, core data model unchanged (way-v0.1.3). Open known gaps: none (all 12 from v0.2 closed).

- **v0.3 → v0.4 (2026-11-18, owner signature):** sync and specification
release. MAQS formulations folded into the canon from the 1.8.1 and 1.9
syncs (rows 1–3, 5–13, 15–17): j3_guard executed-verdict semantics with
inherited criticality, I13 masking scope, B1 one semantic key across all
write paths, I10 CRIT-zone warnings, I12 B2 pin, I15 pinned timestamp
format, the audit-evidence and separated-criticality-counting block, P11
agent audit discipline, P10 lazy-initialization write paths, 0.5a
invoked-but-unsatisfiable control, D11 in the P4 verification line, C4
derived-representations sync, A4 degraded extraction. Way's own v0.3
deferrals closed: deletion_marker resolved by separation,
identity_signature specified (Ed25519 over JCS RFC 8785 canonical JSON,
scope of claim stated), operator full permission matrix with deny-by-
default, knowledge_update mirrored into JSON metrics as the §3.2 table
reads. Core reference MAQS v1.9 → v1.10 across all 11 tracked mentions
(single source maqs_core_reference). All six references to a deferred
v0.4 list revised: §3.2 and §3.5 closed, the four remaining lists
retargeted entry by entry to v0.5 with a stated reason each - no silent
rollover. Previously closed and unchanged here: B4, E10/E11,
I10/I11/I12, I14, I15, P9/P10, 0.5a/0.6a (canonized v0.3, not reopened).
OPEN known gaps, target v0.5: D8 pinned axes and D10 similarity
computation contract (no Way coverage gate); normative thresholds for
the §3.2 metrics (await a first real-system run); executable behavioral
harness + D9 behavioral test; landscape link verification; P/V/E
alignment; P4 on other memory systems; the retargeted deferred entries.
`schema_version way-v0.1.3` FROZEN (model unchanged — asserted fact).

> Check not that the mechanism exists. Check that it works.

- **v0.4 → v0.4.1 (2026-12-06, owner signature):** core-reference sync release — canon content unchanged from v0.4; the only canon-adjacent delta is the MAQS reference sync v1.10 → v1.11 (Status and Relation lines in the header, §3.5 standard_version, §5 heading; `maqs_core_reference` in JSON; version references only — no formulation, threshold, or vector changes). MAQS v1.11 (2026-12-06) adds three numbered items — D13 derived ranking value persisted into its source field [CRIT], I17 monitoring contract matches the store's declared policy [IMP], D14 ranking signal derived from past retrieval outcomes [IMP] — and records a second closure of its reference loop, RETRIEVAL → RETRIEVAL. The item set changed, so under `docs/core-reference-policy.md` the reference moves whatever the version number says. The three items are collected as candidate rows 18–20 in `docs/v0.4-candidates-from-maqs-1.8.1.md` for folding at v0.5; this release folds none of them and changes no formulation. OPEN known gaps: unchanged from v0.4 — the v0.5 list in §6; none closed, none retargeted, and no entry targets this release. `schema_version way-v0.1.3` FROZEN (model unchanged — asserted fact). Open-gap status against the gate's tracked list: B4, E10/E11, I10/I11/I12, I14, I15, P9/P10 and 0.5a/0.6a were all closed at v0.3 and none is reopened by this release; the open gaps are the v0.5 list in §6, and none of them targets v0.4.1.
- **v0.4.1 → v0.4.2 (2026-12-28, owner signature):** core-reference sync release — canon content unchanged from v0.4.1; the only canon-adjacent delta is the MAQS reference sync v1.11 → v1.12 (Status and Relation lines in the header, §3.5 standard_version, §5 heading; `maqs_core_reference` in JSON; version references only — no formulation, threshold, or vector changes). MAQS v1.12 (2026-12-28) adds one numbered item — C9 deletion verified against the request [CRIT] — extends 0.3, 0.5a and I12, amends the marking rules (a defect reachable only under a supported non-default configuration keeps its verdict), adds preparation step P12 and states its scope explicitly; checklist 102 → 103. The item set changed, so under `docs/core-reference-policy.md` the reference moves. The changes are collected as candidate rows 21–26 in `docs/v0.4-candidates-from-maqs-1.8.1.md` for folding at v0.5; this release folds none of them. OPEN known gaps: unchanged from v0.4.1 — the v0.5 list in §6; none closed, none retargeted, and no entry targets this release. `schema_version way-v0.1.3` FROZEN (model unchanged — asserted fact). Open-gap status against the gate's tracked list: B4, E10/E11, I10/I11/I12, I14, I15, P9/P10 and 0.5a/0.6a were all closed at v0.3 and none is reopened by this release.
