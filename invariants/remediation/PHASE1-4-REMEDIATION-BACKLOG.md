# GitLab Invariant Library Remediation Backlog (Phases 1-4)

Scope:
- Execute phases 1-4 only (no CI gate implementation in this pass).
- Target file: `invariants/invariant-library.yml`.

## Baseline (current state)

- Phase 1 (referential integrity): `117` missing predicate references across `113` invariants, `95` unique missing predicate IDs.
- Phase 2 (logic validity): `27` flagged logic-shape issues (`6` high-confidence structural issues).
- Phase 3 (vague/high-risk semantics): `164` predicates used in P0/P1 invariants; top-risk subset captured as 30-item queue.
- Phase 4 (`type: any`): `46` predicates have `type: any`; `40` are used by P0/P1 invariants.

Source inventories:
- `invariants/remediation/phase1-missing-predicate-definitions.tsv`
- `invariants/remediation/phase1-missing-predicate-summary.tsv`
- `invariants/remediation/phase2-logic-validity-issues.tsv`
- `invariants/remediation/phase3-high-risk-vague-predicates.tsv`
- `invariants/remediation/phase3-priority-top30.tsv`
- `invariants/remediation/phase4-type-any-usage.tsv`

## Recommended execution order

1. Phase 1: close missing predicate definitions first.
2. Phase 2: repair invalid logic forms and unbound context roots.
3. Phase 3: decompose vague/magic predicates into atomic checks.
4. Phase 4: replace `type: any` with concrete concept or primitive types.

Rationale:
- Phases 1 and 2 are correctness prerequisites.
- Phase 3 and 4 improve falsifiability and long-term maintainability.

## Phase 1 backlog (missing predicate definitions)

Goal:
- Every predicate referenced by an invariant exists in the predicate library.

Primary queue:
- Work directly from `phase1-missing-predicate-definitions.tsv` and `phase1-missing-predicate-summary.tsv`.
- Prioritize predicates that appear in P0/P1 invariants using `phase3-priority-top30.tsv`.

Definition of done:
- `phase1-missing-predicate-definitions.tsv` has zero data rows.
- Each newly added predicate has:
  - typed parameters (avoid `any` unless unavoidable),
  - atomic definition,
  - one clear true-case and false-case interpretation.

## Phase 2 backlog (logic validity repairs)

Goal:
- Remove malformed domain syntax and unbound context references from `logic` blocks.

High-confidence first fixes:
- Invalid quantifier domain:
  - `FORALL file: C-GL-FILE CREATED_BY extraction.` (line 1194).
- Unbound context roots:
  - `archive.extraction_root` usage (line 1179).
  - `extraction.root` usage (line 1195).
  - `instance.registry_allowlist` usage (lines 1335, 3727).
  - unbound user/feed in feed auth logic (line 1399 and related feed-consumer usage lines).

Secondary queue:
- Noncanonical domain expressions listed in `phase2-logic-validity-issues.tsv` (for example `FORALL entry: feed.entries.`).

Definition of done:
- `phase2-logic-validity-issues.tsv` contains no rows classified as:
  - `invalid_quantifier_domain`
  - `unbound_context_root`
  - `likely_unbound_variable_usage`

## Phase 3 backlog (vague predicate decomposition)

Goal:
- Remove “magic predicate” semantics for P0/P1-critical paths.

Primary queue:
- Use `phase3-priority-top30.tsv` in order.
- Start with high-usage missing predicates:
  - `P-GL-PROJECT-VISIBLE-TO`
  - `P-GL-CONTENT-SANITIZED`
  - `P-GL-IS-ADMIN`
  - `P-GL-OUTPUT-ENCODING-MATCHES-CONTEXT`

Known vague defined predicates to decompose early:
- `P-GL-API-UI-SAME-AUTHZ`
- `P-GL-API-VALIDATION-COMPLETE`
- `P-GL-REGEX-SAFE`
- `P-GL-REGISTRY-RESPONSE-WELL-FORMED`
- `P-GL-PARSE-FAILSAFE`
- `P-GL-SETTINGS-VALIDATED`
- `P-GL-WEBHOOK-CONFIGURED`

Decomposition pattern:
- Replace broad predicate with 2-5 atomic predicates (one check each).
- Update invariants to compose atomic predicates with explicit logic.

Definition of done:
- For targeted predicates, `vague_signal` no longer includes `id_vague_token` or `definition_vague_wording`.
- Predicate definitions are operational (explicit criteria, not adjectives).

## Phase 4 backlog (`type: any` reduction)

Goal:
- Replace `type: any` in high-impact predicates first.

Primary queue:
- Work from `phase4-type-any-usage.tsv`.
- Prioritize rows with highest `used_in_P0` then `used_in_P1`.

Typing rules:
- Prefer `C-*` concept types.
- Use primitives (`string`, `integer`, etc.) only when concept typing is not appropriate.
- Keep `any` only when truly untyped payload semantics are intended.

Definition of done:
- `phase4-type-any-usage.tsv` rows with `used_in_P0 > 0 OR used_in_P1 > 0` are fully typed.

## Practical work cadence

Suggested tranche size:
- Tranche A: 20 predicates + all linked invariants.
- Tranche B: next 20 predicates + linked invariants.
- Tranche C: remaining queue.

Per tranche checklist:
- Add/modify predicate definitions.
- Update affected invariants.
- Re-run inventory scripts to refresh phase TSVs.
- Confirm no new missing references introduced.

