# GitLab CFSE World Model (`GL`)

A practical reference corpus applying **CFSE (Concept Flow Scenarios Explorations)** to a real-world web application (**GitLab CE/EE**, immutable system code `GL`, `.cfserc` `version: "2.0.0"`).

> **Methodology, spec, and tooling:** [cfse.ai](https://cfse.ai) · [github.com/adi0x90/cfse](https://github.com/adi0x90/cfse)

> **CFSE is a formal methodology for security epistemology: a disciplined approach to replacing intuition with structure, and claims with evidence.** It is not a scanner and not a checklist — it models a system through Concepts, Interactions, and Flows, expresses security properties as formal Invariants composed of atomic Predicates, and tests hypotheses through BASE-vs-ATT Explorations backed by traceable evidence.

This repository demonstrates how a CFSE world model works in practice at non-trivial scale: **41 Concepts**, **163 Entry Points**, **71 Interactions**, **38 Flows**, **139 Predicates**, **243 Invariants**, **12 Projections**, **9 Scenarios**, **11 Explorations**, and **1 confirmed Finding**, paired with ASIQL graph queries and a local GitLab CE `16.8.0` interaction guide ([`how-to-interact.md`](how-to-interact.md)).

---

## What This Corpus Demonstrates About CFSE in Practice

1. **Logic Layer vs. Implementation Layer separation.**
   The world model states security properties independently of Ruby/Rails implementation details (`concepts/`, `interactions/`, `flows/`, `invariants/invariant-library.yml`), while Entry Points (`entry_points/`) bind those properties to concrete REST, GraphQL, Web, CLI, and Feed surfaces (`tangible_locations`).
2. **Invariants as Single Source of Truth (SSOT) for policy.**
   Entry Points (`EP-*`) declare surfaces and viewer-agnostic inputs; Projections (`PRJ-*`) slice what a specific viewer context sees across surfaces; neither encodes executable policy logic. Every security rule lives in atomic Predicates (`P-*`) and formal Invariants (`INV-*`) packaged in the canonical **Invariant Library YAML** format (`invariants/invariant-library.yml`).
3. **Exposure modeling exposes parity bugs before a single exploit is sent.**
   Comparing [`PRJ-GL-MR-ASSIGN-WEB-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-WEB-DEV-001.md) against [`PRJ-GL-MR-ASSIGN-API-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-API-DEV-001.md), [`PRJ-GL-MR-ASSIGN-GRAPHQL-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-GRAPHQL-DEV-001.md), and [`PRJ-GL-MR-ASSIGN-CLI-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-CLI-DEV-001.md) for the same `project_developer` viewer surfaces an `INV-GL-API-UI-PARITY` gap directly from model structure.
4. **Delta Analysis (`Delta = ATT - BASE`) with negative controls.**
   HTTP status codes alone never establish an invariant state. In the MR Assignee series, [`E-GL-MR-ASSIGNEE-001-01`](explorations/E-GL-MR-ASSIGNEE-001-01.md)–[`03`](explorations/E-GL-MR-ASSIGNEE-001-03.md) record `ENFORCEMENT_CONFIRMED` for member-authored MRs (non-member assignment rejected/ignored; protected state unchanged), isolating the `VIOLATION_CONFIRMED` counterexample in [`E-GL-MR-ASSIGNEE-001-04`](explorations/E-GL-MR-ASSIGNEE-001-04.md) as **topology-specific** to a non-member fork author mutating an upstream MR.
5. **Preserving uncertainty instead of forcing verdicts.**
   First-pass experiments that do not yet isolate the gadget ([`E-GL-REDOS-CARGO-001-01`](explorations/E-GL-REDOS-CARGO-001-01.md), [`E-GL-XSS-USERNAME-001-01`](explorations/E-GL-XSS-USERNAME-001-01.md)) or hit an edition boundary (Workspaces is EE-only on a CE target in [`E-GL-PATH-TRAVERSAL-002-01`](explorations/E-GL-PATH-TRAVERSAL-002-01.md)) are kept on record as `INCONCLUSIVE` rather than overwritten or hand-waved, with refined follow-up explorations (`-02`) confirming the actual violations.

---

## Corpus Snapshot & Artifact Inventory

Configured in [`.cfserc`](.cfserc) (`version: "2.0.0"`, world `GitLab`, system code `GL`).

| Category | Artifact | ID Prefix | Count | Location |
|---|---|---|---|---|
| **Primary** | Concept | `C-GL-*` | 41 | [`concepts/`](concepts/) |
| **Primary** | Interaction | `I-GL-*` | 71 | [`interactions/`](interactions/) |
| **Primary** | Flow | `F-GL-*` | 38 | [`flows/`](flows/) |
| **Primary** | Scenario | `S-GL-*` | 9 | [`scenarios/`](scenarios/) |
| **Primary** | Exploration | `E-GL-*` | 11 | [`explorations/`](explorations/) |
| **Primary** | Finding | `FD-GL-*` | 1 | [`findings/`](findings/) |
| **Supporting (Core)** | Entry Point | `EP-GL-*` | 163 | [`entry_points/`](entry_points/) |
| **Supporting (Core)** | Predicate | `P-GL-*` | 139 | [`invariants/invariant-library.yml`](invariants/invariant-library.yml) |
| **Supporting (Core)** | Invariant | `INV-GL-*` | 243 | [`invariants/invariant-library.yml`](invariants/invariant-library.yml) |
| **Supporting (Optional)** | Projection | `PRJ-GL-*` | 12 | [`projections/`](projections/) |
| **Reserved Slots** | Trace / Patch / Generator / Split Predicates | `T-GL-*`, `PATCH-GL-*`, `GEN-*`, `P-GL-*` | 0 | `traces/`, `patches/`, `generators/`, `predicates/` |

**Conformance posture:** This corpus populates every **Standard Conformance** artifact class (`C`, `EP`, `I`, `F`, `INV`, `S`, `E`, `FD`) plus **Predicates** (in the canonical Invariant Library YAML format, so `predicates/` is empty by design) and optional **Projections (`PRJ-*`)**. `GEN-*`, `PATCH-*`, and `T-*` directories are provisioned for **Full Conformance** expansion; see [Validation & Current Corpus Debt](#1-validate-corpus-schema--references-cfse) below for the exact static-validation items still open in this living corpus.

---

## The CFSE Pipeline & Traceability Chain

CFSE connects world-model artifacts to evidence-backed security claims through five normative traceability rules (`TR-1` through `TR-5`):

- **TR-1:** Every `FD-*` MUST reference at least one `E-*`
- **TR-2:** Every `E-*` MUST reference exactly one `S-*`
- **TR-3:** Every `S-*` MUST reference at least one `INV-*`
- **TR-4:** Every `INV-*` MUST reference at least one `P-*`
- **TR-5:** Every `PATCH-*` MUST reference exactly one `FD-*`

```mermaid
flowchart LR
  subgraph MODEL["World Model (Logic & Surface Layers)"]
    C["Concept<br/>C-GL-MERGE-REQUEST"]
    EP["Entry Point (Surface SSOT)<br/>EP-GL-MR-API-UPDATE"]
    I["Interaction<br/>I-GL-MR-UPDATE-ASSIGNEES-001"]
    F["Flow<br/>F-GL-MR-ASSIGNEE-UPDATE"]
    PRJ["Projection (Optional)<br/>PRJ-GL-MR-ASSIGN-API-DEV-001"]
    P["Predicate<br/>P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS"]
    INV["Invariant (Policy SSOT)<br/>INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED<br/>INV-GL-MR-ASSIGNEE-IS-MEMBER<br/>INV-GL-API-UI-PARITY"]

    C --> EP
    C --> I --> F
    EP --> PRJ
    P -- "TR-4" --> INV
    INV -. governs .-> C
    INV -. governs .-> EP
    INV -. pre/post .-> I
    INV -. assumptions .-> PRJ
  end

  subgraph TEST["Epistemological Validation (Hypothesis -> Delta -> Claim)"]
    S["Scenario<br/>S-GL-MR-ASSIGNEE-001"]
    E_NEG["Negative Controls<br/>E-GL-MR-ASSIGNEE-001-01..03<br/>ENFORCEMENT_CONFIRMED"]
    E_POS["Bypass Experiment<br/>E-GL-MR-ASSIGNEE-001-04<br/>VIOLATION_CONFIRMED"]
    FD["Finding<br/>FD-GL-MR-ASSIGNEE-001"]

    S -- "TR-3" --> INV
    S -- anchors --> EP
    E_NEG -- "TR-2" --> S
    E_POS -- "TR-2" --> S
    FD -- "TR-1" --> E_POS
    FD -. negative controls .-> E_NEG
  end
```

---

## End-to-End Walkthrough: One Complete Vertical Slice (`CVE-2024-0456`)

To study CFSE in practice, trace the **Merge Request Assignee Authorization Bypass** slice across all eight artifact stages in this repository.

### 1. Concept (`C-GL-MERGE-REQUEST`)
- File: [`concepts/C-GL-MERGE-REQUEST.md`](concepts/C-GL-MERGE-REQUEST.md)
- Defines the security-relevant state of a Merge Request: `source_project_id`, `target_project_id` (explicitly marked as the authorization boundary for assignee validation), `author_id`, `assignees`, `reviewers`, and lifecycle states (`open`, `merged`, `closed`, `locked`).
- Explains the security consequence in its `promise`: assignment triggers notification emails carrying MR title, description, project name, and branch names, making `assignees` a confidentiality and integrity boundary.

### 2. Entry Points (`EP-GL-MR-*`)
- Files: [`entry_points/EP-GL-MR-API-UPDATE.md`](entry_points/EP-GL-MR-API-UPDATE.md), [`entry_points/EP-GL-MR-API-CREATE.md`](entry_points/EP-GL-MR-API-CREATE.md), [`entry_points/EP-GL-MR-GRAPHQL-SET-ASSIGNEES.md`](entry_points/EP-GL-MR-GRAPHQL-SET-ASSIGNEES.md), [`entry_points/EP-GL-MR-WEB-SIDEBAR-ASSIGN.md`](entry_points/EP-GL-MR-WEB-SIDEBAR-ASSIGN.md)
- `EP-GL-MR-API-UPDATE` pins `PUT /api/v4/projects/{project_id}/merge_requests/{mr_iid}`, records concrete `tangible_locations`, flags `attacker_controlled_inputs: [assignee_id, assignee_ids, reviewer_ids]`, and links `governed_by_invariants` for traceability only.

### 3. Predicates & Invariants (`invariants/invariant-library.yml`)
- File: [`invariants/invariant-library.yml`](invariants/invariant-library.yml)
- Verbatim Predicate + Invariant definitions governing this slice:

```yaml
- id: P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS
  name: Assignees Are Project Members
  parameters:
    - name: merge_request
      type: C-GL-MERGE-REQUEST
    - name: project
      type: C-GL-PROJECT
  returns: boolean
  definition: >
    True if every assignee in the proposed assignment set has active
    membership in the target project.

- id: INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED
  status: ACTIVE
  rule: >
    Assignment updates must reject assignees who are not active members of the
    target project.
  logic: |
    FORALL merge_request: C-GL-MERGE-REQUEST.
      FORALL project: C-GL-PROJECT.
        UPDATE(merge_request, project) IMPLIES
          P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS(merge_request, project)
  predicates:
    - P-GL-ASSIGNEES-ARE-PROJECT-MEMBERS
  criticality: P0
  tags:
    - authz
    - membership
```

- Paired with `INV-GL-API-UI-PARITY` (`P0`): APIs must enforce equivalent or stricter authorization and validation than the Web UI.

### 4. Interaction & Flow (`I-GL-MR-UPDATE-ASSIGNEES-001`, `F-GL-MR-ASSIGNEE-UPDATE`)
- Interaction: [`interactions/I-GL-MR-UPDATE-ASSIGNEES-001.md`](interactions/I-GL-MR-UPDATE-ASSIGNEES-001.md) — documents the service-layer control point (`from_concept: C-GL-MERGE-REQUEST`, `to_concept: C-GL-USER`), its `pre_invariants`/`post_invariants` (`INV-GL-ASSIGNEE-PROJECT-MEMBERSHIP-ENFORCED`), and expected `403` error response when any candidate assignee is not a project member.
- Flow: [`flows/F-GL-MR-ASSIGNEE-UPDATE.md`](flows/F-GL-MR-ASSIGNEE-UPDATE.md) — models the normative 3-step sequence:
  1. `I-GL-MR-ASSIGN-USER-001` — authenticate actor and validate update permission in target-project scope
  2. `I-GL-MEMBERSHIP-CHECK-001` — verify each candidate assignee holds project membership
  3. `I-GL-MR-UPDATE-ASSIGNEES-001` — persist validated assignees

### 5. Projections (`PRJ-GL-MR-ASSIGN-*-DEV-001`)
- Compare four viewer-context slices for the exact same `project_developer` role across channels:
  - [`PRJ-GL-MR-ASSIGN-WEB-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-WEB-DEV-001.md) — Web UI dropdown restricts selectable assignees to project members
  - [`PRJ-GL-MR-ASSIGN-API-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-API-DEV-001.md) — REST API accepts arbitrary user IDs
  - [`PRJ-GL-MR-ASSIGN-GRAPHQL-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-GRAPHQL-DEV-001.md) — GraphQL `mergeRequestSetAssignees` mutation
  - [`PRJ-GL-MR-ASSIGN-CLI-DEV-001.md`](projections/PRJ-GL-MR-ASSIGN-CLI-DEV-001.md) — CLI surface inheriting API behavior

### 6. Scenario (`S-GL-MR-ASSIGNEE-001`)
- File: [`scenarios/S-GL-MR-ASSIGNEE-001.md`](scenarios/S-GL-MR-ASSIGNEE-001.md)
- Formulates a falsifiable hypothesis anchored at `EP-GL-MR-API-UPDATE` (`manipulation.type: mutate_param`) targeting four invariants (`INV-GL-MR-ASSIGNEE-IS-MEMBER`, `INV-GL-MR-ASSIGNEE-HAS-ACCESS`, `INV-GL-MR-ASSIGN-AUTHZ`, `INV-GL-API-UI-PARITY`), with concrete `if_vulnerable` vs. `if_secure` acceptance oracles and the negative sequence showing which authorization gates are skipped in a cross-project fork MR topology.

### 7. Explorations (`E-GL-MR-ASSIGNEE-001-01` .. `-05`)
- **Negative controls (`ENFORCEMENT_CONFIRMED`):**
  - [`E-GL-MR-ASSIGNEE-001-01.md`](explorations/E-GL-MR-ASSIGNEE-001-01.md) — baseline vs. non-member assignment attempt
  - [`E-GL-MR-ASSIGNEE-001-02.md`](explorations/E-GL-MR-ASSIGNEE-001-02.md) — member-actor checks on CE `16.4.5` and `16.6.5`
  - [`E-GL-MR-ASSIGNEE-001-03.md`](explorations/E-GL-MR-ASSIGNEE-001-03.md) — member-authored MR on pre-patch CE `16.8.0` (REST `assignee_ids`, deprecated `assignee_id`, GraphQL) — non-member assignment silently ignored; protected state unchanged
- **Bypass reproduction (`VIOLATION_CONFIRMED`):**
  - [`E-GL-MR-ASSIGNEE-001-04.md`](explorations/E-GL-MR-ASSIGNEE-001-04.md) — non-member fork author (`outsider`, id `4`) creates cross-project MR into upstream public project (`members/all` = `[2]`):
    - **BASE:** read initial MR state → `assignees: []`
    - **ATT:** `PUT .../merge_requests/1?assignee_ids[]=1` and deprecated `assignee_id=1` → `200 OK`
    - **Protected-state verification:** independent owner read confirms `assignees: [1]` persisted on the upstream MR
    - **Invariant states:** `INV-GL-MR-ASSIGNEE-IS-MEMBER`, `INV-GL-MR-ASSIGN-AUTHZ`, and `INV-GL-API-UI-PARITY` marked `VIOLATED`
- **Fresh full-vector reproduction (`VIOLATION_CONFIRMED`):**
  - [`E-GL-MR-ASSIGNEE-001-05.md`](explorations/E-GL-MR-ASSIGNEE-001-05.md) — clean fork topology on CE `16.8.0-ce.0`; REST `assignee_ids`, deprecated `assignee_id`, and GraphQL `mergeRequestSetAssignees` all accepted the non-member fork author's mutations and persisted arbitrary assignees. All four targeted invariants `VIOLATED`; extends `-04` with explicit GraphQL coverage.

### 8. Finding (`FD-GL-MR-ASSIGNEE-001`)
- File: [`findings/FD-GL-MR-ASSIGNEE-001.md`](findings/FD-GL-MR-ASSIGNEE-001.md)
- Packages the confirmed violation with full traceability (`S-GL-MR-ASSIGNEE-001`, positive and negative-control explorations, entry points, interactions, flow, `CVE-2024-0456`), attack-surface matrix, topology-sensitivity breakdown, CIA impact, immediate service-layer fix files (`app/services/merge_requests/update_service.rb`, `create_service.rb`, `app/graphql/mutations/merge_requests/set_assignees.rb`), systemic centralization fix, and regression tests.

---

## All Modeled Scenarios, Explorations & Verdicts

| Scenario | Targeted Security Property | Explorations | Latest Verdict | CFSE Practice Illustrated |
|---|---|---|---|---|
| [`S-GL-MR-ASSIGNEE-001`](scenarios/S-GL-MR-ASSIGNEE-001.md) | MR assignee membership & API/UI parity (`CVE-2024-0456`) | [`-01`](explorations/E-GL-MR-ASSIGNEE-001-01.md), [`-02`](explorations/E-GL-MR-ASSIGNEE-001-02.md), [`-03`](explorations/E-GL-MR-ASSIGNEE-001-03.md), [`-04`](explorations/E-GL-MR-ASSIGNEE-001-04.md), [`-05`](explorations/E-GL-MR-ASSIGNEE-001-05.md) | `VIOLATION_CONFIRMED` → [`FD-GL-MR-ASSIGNEE-001`](findings/FD-GL-MR-ASSIGNEE-001.md) | Full vertical slice (`C` → `FD`) + negative controls isolating actor topology |
| [`S-GL-EMAIL-DISCLOSURE-001`](scenarios/S-GL-EMAIL-DISCLOSURE-001.md) | User email privacy in RSS/Atom tags feed (`CVE-2023-5612`) | [`-01`](explorations/E-GL-EMAIL-DISCLOSURE-001-01.md) | `VIOLATION_CONFIRMED` *(Finding pending)* | Alternative rendering channel (Atom feed vs. Web UI) bypassing privacy invariants |
| [`S-GL-XSS-USERNAME-001`](scenarios/S-GL-XSS-USERNAME-001.md) | Username charset & HTML output encoding (`CVE-2023-5933`) | [`-01`](explorations/E-GL-XSS-USERNAME-001-01.md) (`INCONCLUSIVE`), [`-02`](explorations/E-GL-XSS-USERNAME-001-02.md) | `VIOLATION_CONFIRMED` *(Finding pending)* | Iterative refinement from surface scan to browser-verified dangling-markup click gadget |
| [`S-GL-REDOS-CARGO-001`](scenarios/S-GL-REDOS-CARGO-001.md) | Bounded parse/regex time on `Cargo.toml` (`CVE-2023-6159`) | [`-01`](explorations/E-GL-REDOS-CARGO-001-01.md) (`INCONCLUSIVE`), [`-02`](explorations/E-GL-REDOS-CARGO-001-02.md) | `VIOLATION_CONFIRMED` *(Finding pending)* | Refining an inconclusive timing baseline into a controlled `CargoTomlLinker` backtracking repro |
| [`S-GL-PATH-TRAVERSAL-002`](scenarios/S-GL-PATH-TRAVERSAL-002.md) | Devfile registry archive extraction & YAML parser consistency (`CVE-2024-0402`) | [`-01`](explorations/E-GL-PATH-TRAVERSAL-002-01.md) | `INCONCLUSIVE` *(CE lacks EE Workspaces API)* | Multi-trust-boundary supply-chain scenario + honest non-confirmation on CE target |
| [`S-GL-PATH-TRAVERSAL-001`](scenarios/S-GL-PATH-TRAVERSAL-001.md) | Direct `filePath` traversal in workspace file write | — | Unexecuted | Contrasts direct parameter manipulation against `-002`'s supply-chain vector over shared boundary invariants |
| [`S-GL-DEVFILE-PARENT-REGISTRY-BYPASS-001`](scenarios/S-GL-DEVFILE-PARENT-REGISTRY-BYPASS-001.md) | Pre-flatten devfile parent inheritance guard | — | Unexecuted | Hypothesis derived directly from world-model invariants before live execution |
| [`S-GL-DEVFILE-FLATTEN-UNTRUSTED-CONTENT-002`](scenarios/S-GL-DEVFILE-FLATTEN-UNTRUSTED-CONTENT-002.md) | Post-flatten structural constraints & `gl-` reserved prefix blocking | — | Unexecuted | Interaction-anchored scenario (`I-GL-FLATTEN-DEVFILE-001`) targeting an internal processing stage |
| [`S-GL-WORKSPACE-CREATE-AUTHZ-MISMATCH-003`](scenarios/S-GL-WORKSPACE-CREATE-AUTHZ-MISMATCH-003.md) | Cross-namespace project / cluster-agent authorization | — | Unexecuted | GraphQL mutation boundary check (`EP-GL-GQL-WORKSPACE-CREATE`) |

> **Spec note:** Under CFSE v2.0 verdict semantics, every `VIOLATION_CONFIRMED` exploration requires a linked `FD-*` Finding (`TR-1`), and explorations prevented from executing by target/environment capability gaps use `BLOCKED`. Promoting findings for `S-GL-EMAIL-DISCLOSURE-001`, `S-GL-XSS-USERNAME-001`, and `S-GL-REDOS-CARGO-001` — and migrating `E-GL-PATH-TRAVERSAL-002-01` from `INCONCLUSIVE` to `BLOCKED` — are concrete next steps for bringing those slices to full CFSE v2.0 conformance.

---

## Modeled GitLab Domains

The modeled domains cover 32 end-to-end GitLab user and admin operations, mapped to all 38 Flows (`F-GL-*`):

- **Authentication & Credentials** — Sign-in, sign-up, password reset, 2FA enroll/sign-in, PATs, SSH keys (`C-GL-USER`, `C-GL-SESSION`, `C-GL-PAT`, `C-GL-SSH-KEY`)
- **User Profile & Privacy** — Profile rendering/update, privacy settings, RSS/Atom feeds (`C-GL-USER-PROFILE`, `C-GL-PRIVACY-SETTING`, `C-GL-RSS-FEED`, `C-GL-TAGS-FEED`, `C-GL-HTML-RENDERER`)
- **Repositories & Parsers** — Tree/blob viewing, commit history, Git push, branches/tags, `Cargo.toml` parsing (`C-GL-PROJECT`, `C-GL-REPOSITORY`, `C-GL-BRANCH`, `C-GL-COMMIT`, `C-GL-TAG`, `C-GL-FILE`, `C-GL-BLOB-VIEWER`, `C-GL-PARSER`)
- **Issues & Merge Requests** — Issues, comments, MR creation, assignee/reviewer authorization, approvals, notifications (`C-GL-ISSUE`, `C-GL-NOTE`, `C-GL-MERGE-REQUEST`, `C-GL-MEMBERSHIP`, `C-GL-NOTIFICATION`)
- **CI/CD & Registries** — Pipelines, jobs, artifacts, container registry, package registry (`C-GL-PIPELINE`, `C-GL-JOB`, `C-GL-ARTIFACT`, `C-GL-CONTAINER-IMAGE`, `C-GL-PACKAGE`)
- **Workspaces & Devfiles** — Workspace creation/provisioning, devfile parent resolution/flattening, registry trust, archive extraction, cluster agents (`C-GL-WORKSPACE`, `C-GL-WORKSPACE-PROVISIONER`, `C-GL-DEVFILE`, `C-GL-DEVFILE-PARENT`, `C-GL-DEVFILE-PROCESSOR`, `C-GL-DEVFILE-REGISTRY`, `C-GL-ARCHIVE`, `C-GL-AGENT`)
- **Integrations & Administration** — Webhooks, spam logs, admin user blocking, application settings, immutable audit logs (`C-GL-WEBHOOK`, `C-GL-SPAM-LOG-ENTRY`, `C-GL-CONFIG`, `C-GL-AUDIT-LOG`)

---

## Repository Layout

```text
gitlab/
├── .cfserc                       # CFSE v2.0.0 workspace root, patterns, system code GL
├── asiql.yaml                    # ASIQL workspace configuration
├── how-to-interact.md            # Local GitLab CE 16.8.0 interaction guide (REST/GraphQL/Docker/Rails)
├── concepts/                     # 41 Concept artifacts (C-GL-*.md)
├── entry_points/                 # 163 Entry Point surface artifacts (EP-GL-*.md)
├── interactions/                 # 71 Interaction artifacts (I-GL-*.md)
├── flows/                        # 38 Flow artifacts (F-GL-*.md)
├── invariants/
│   ├── invariant-library.yml     # 139 Predicates (P-GL-*) & 243 Invariants (INV-GL-*)
│   └── remediation/              # Invariant-library quality audit & Phase 1–4 backlog
├── projections/                  # 12 viewer-context Projection artifacts (PRJ-GL-*.md)
├── scenarios/                    # 9 Scenario hypothesis artifacts (S-GL-*.md)
├── explorations/                 # 10 BASE-vs-ATT Exploration artifacts (E-GL-*.md)
├── findings/                     # 1 Finding artifact (FD-GL-MR-ASSIGNEE-001.md)
├── traces/                       # Reserved for Trace evidence artifacts (T-GL-*)
├── patches/                      # Reserved for Patch remediation artifacts (PATCH-GL-*)
├── generators/                   # Reserved for Scenario Generator templates (GEN-*)
└── predicates/                   # Reserved if predicates are split out of invariant-library.yml
```

---

## Working With This Corpus

### 1. Validate Corpus Schema & References (`cfse`)

```bash
cfse validate .
# Machine-readable output:
cfse validate --format json .
```

**Current corpus debt (tracked transparently):** CFSE distinguishes static validation from semantic conformance and keeps open issues visible rather than papered over. Running `cfse validate .` today surfaces concrete cleanup items in this living corpus:
- Earlier multi-surface explorations (`E-GL-MR-ASSIGNEE-001-01..05`, `E-GL-EMAIL-DISCLOSURE-001-01`, `E-GL-XSS-USERNAME-001-02`) bundle multiple endpoints and custom `att_results` keys that predate stricter single-surface / `PathResults` schema checks.
- Invariant-library referential integrity, logic-shape, vague-predicate, and `type: any` cleanup is inventoried in [`invariants/remediation/PHASE1-4-REMEDIATION-BACKLOG.md`](invariants/remediation/PHASE1-4-REMEDIATION-BACKLOG.md).

### 2. Query the World-Model Graph (`asiql`)

Inspect artifact neighborhoods and traceability edges deterministically with ASIQL. On a fresh clone, `asiql init .` first generates the local `.asiql/contract.yaml` ingestion contract:

```bash
# 1-hop graph slice around a Concept (GOVERNED_BY invariants, surfaces, interactions)
asiql graph --root . --contract .asiql/contract.yaml --node C-GL-MERGE-REQUEST --hops 1

# Run default CFSE quality gates over the corpus
asiql check --root . --contract .asiql/contract.yaml
```

### 3. Stand Up the Local Target (Optional)

[`how-to-interact.md`](how-to-interact.md) documents standing up the pre-patch target (`gitlab/gitlab-ce:16.8.0-ce.0` on `http://localhost:8941`) and interacting with it via REST, GraphQL, Web, and Rails console to reproduce the scenarios in this corpus.

---

## Suggested Reading Paths

- **Learn CFSE end to end (15 min):** Follow the `CVE-2024-0456` vertical slice in order:
  [`C-GL-MERGE-REQUEST`](concepts/C-GL-MERGE-REQUEST.md) → [`EP-GL-MR-API-UPDATE`](entry_points/EP-GL-MR-API-UPDATE.md) → [`F-GL-MR-ASSIGNEE-UPDATE`](flows/F-GL-MR-ASSIGNEE-UPDATE.md) → [`PRJ-GL-MR-ASSIGN-API-DEV-001`](projections/PRJ-GL-MR-ASSIGN-API-DEV-001.md) → [`S-GL-MR-ASSIGNEE-001`](scenarios/S-GL-MR-ASSIGNEE-001.md) → [`E-GL-MR-ASSIGNEE-001-03`](explorations/E-GL-MR-ASSIGNEE-001-03.md) vs. [`-04`](explorations/E-GL-MR-ASSIGNEE-001-04.md) → [`FD-GL-MR-ASSIGNEE-001`](findings/FD-GL-MR-ASSIGNEE-001.md).
- **Study Scenario & Exploration discipline:** Compare how `INCONCLUSIVE` probes evolved into confirmed violations in [`E-GL-REDOS-CARGO-001-01`](explorations/E-GL-REDOS-CARGO-001-01.md) → [`-02`](explorations/E-GL-REDOS-CARGO-001-02.md) and [`E-GL-XSS-USERNAME-001-01`](explorations/E-GL-XSS-USERNAME-001-01.md) → [`-02`](explorations/E-GL-XSS-USERNAME-001-02.md).
- **Model a new target system:** Review [`invariants/remediation/PHASE1-4-REMEDIATION-BACKLOG.md`](invariants/remediation/PHASE1-4-REMEDIATION-BACKLOG.md) to avoid common early invariant-library pitfalls (missing predicate definitions, `type: any`, vague predicates).
