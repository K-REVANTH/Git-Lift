I'll enhance this into a single, decision-ready final report — first re-verifying the key GitHub, p4-fusion, git-p4, EMU and Perforce Connector facts with fresh primary sources so every claim is properly cited.

# Perforce Helix Core → GitHub Enterprise Cloud with Enterprise Managed Users (GHEC EMU)
## Migration Feasibility Report — Final Consolidated Version

**Type:** Research-only spike report  
**Date:** 9 December 2026  
**Source:** Perforce Helix Core (now also referenced as Perforce P4 in newer material)  
**Target:** GitHub Enterprise Cloud (GHEC), with Enterprise Managed Users (EMU)  
**Outcome:** Decision-ready feasibility assessment for GitLift product planning. No migration, proof of concept, implementation, or production cutover was performed as part of this spike.

> This single consolidated version supersedes earlier drafts. It corrects three material overclaims found in earlier drafts: (1) there is **no confirmed self-service GEI Perforce path**, (2) a released `refs/cl/<CL>` traceability feature in p4-fusion is **not established** from the primary README evidence reviewed and must be treated as RFV, and (3) GitHub/GEI size limits must **not** be blindly applied to a direct Git-push delivery path — limits are delivery-method-dependent and must be validated for the chosen path.

### Classification used throughout
- **Supported:** documented in primary source for the exact path claimed.
- **Conditionally feasible:** documented mechanism exists, but outcome depends on layout, configuration, permissions, identity data, or validation.
- **Unsupported in evaluated path:** the named tool/path does not provide it, or no evidence of support was found. This does not prove a custom future build could never do it.
- **Requires Further Validation (RFV):** evidence is insufficient; missing evidence is named. RFV items must not be presented to customers as confirmed capabilities.

---

## 1. Executive Summary and Decision

**Verdict: Conditionally feasible to convert a bounded Perforce path into Git and publish that Git history to GHEC EMU. Full-fidelity Perforce migration is not established. A self-service GitHub Enterprise Importer (GEI) migration directly from Perforce is unsupported on current evidence.**

Key findings:

1. **No confirmed GEI-native Perforce source.** GitHub lists GEI migration sources to GHEC as Azure DevOps Cloud, Bitbucket Server/Data Center 5.14+, GitHub.com, GHES 3.4.1+, GHE.com (to a different GHE.com enterprise), and GitLab — Perforce is not listed . The GEI CLI README likewise describes general availability for Azure DevOps, GitHub, and GitLab origins, with Bitbucket Server/Data Center in public beta . GitHub does say its Expert Services team can help with large/complex migrations and platforms not supported by GEI , so an expert-led Perforce engagement is a question to put to GitHub — not a capability GitLift can assume.

2. **Best-documented self-service route is converter-first:** Perforce → Git using `git p4` or p4-fusion → validate Git mirror → push Git branches/tags and any required LFS objects to the EMU organization. `git p4` documents full-history clone with `@all` and later import of new changes with `sync` . p4-fusion creates a bare Git repository and a re-run detects the last committed changelist and continues from that point .

3. **Identity/EMU attribution is the highest-risk dependency.** For managed users, GitHub states users cannot add additional email addresses, even if multiple are registered with the IdP; only commits authored with the primary email registered with the IdP can be associated with the managed user account . EMU profile name/email are provided by the IdP, the IdP can provide only one email, and changing that email unlinks the user from contribution history associated with the old email . Therefore the Perforce-historical-identity → IdP-primary-email map must be correct **before** Git history is published; fixing authors later means rewriting history and changing SHAs.

4. **Silent data-loss risk is real.** p4-fusion ignores binary files by default unless `--includeBinaries` is set, and it does not handle `.git` directories in Perforce history . “Exclude binaries from MVP” is therefore only acceptable for a depot path proven to contain no required binaries, or with an explicit approved loss exception.

5. **Perforce semantics do not map 1:1 to Git.** `git p4` documentation itself notes Perforce does not have the same concept of a branch as Git; content is a directory tree where logical branches are in different locations by convention, with `p4 branch` mappings between areas . p4-fusion warns that Perforce integration is not a 1-to-1 mapping onto Git merge and that marking commits as merges without bringing over all changes can cause later merge logic to miss files .

6. **Perforce Git Connector is not a Perforce-depot-to-GitHub converter.** Perforce documentation describes the Git Connector as enabling mirroring/caching/replication of **Git repositories into graph depots** in Helix Core Server , after which Git clients can push/clone/pull through it . That is a Git-serving layer inside Perforce, not evidence that classic/stream depot history converts faithfully to GitHub. Treat it as **RFV** for this use case until Perforce confirms suitability in writing for a specific depot type/version.

**Recommendation:** Approve a time-boxed **validation spike** on one representative, explicitly bounded depot path. Do **not** yet commit to a general “complete Perforce-to-GHEC EMU migration” product promise.

---

## 2. Source and Target Assessment

### 2.1 Perforce Helix Core model relevant to migration
- All versioned files reside in a depot, described by Perforce as a shared repository; default local/classic depot and a default graph depot for Git repos are created on installation .
- A **stream depot** contains streams with structured branching, unlike free-form branching in other depot types . Stream specifications define hierarchy/policy; classic depots rely on paths and branch mappings.
- The atomic history unit is the **changelist**: a numbered, atomic submission containing file revisions/actions, author, timestamp, and description. This is discoverable via Perforce commands, but exact fields each converter emits into Git must be verified per tool/version.
- **Labels** can be associated with depot paths/changelists; `git p4` offers `--import-labels`, while `--detect-labels` is documented as limited-usefulness and deprecated .
- **Integrations** record per-file copy/merge relationships between source and target revisions. They are not Git merge commits by nature .

### 2.2 Target: GHEC EMU constraints that affect design
- Confirm hosting variant early (**github.com vs GHE.com**) because available GitHub import tooling and expert options differ by target; GEI itself supports migration **to** GHEC (GitHub.com or GHE.com) only from its listed sources .
- EMU identities are IdP-controlled: users must authenticate via the IdP, and GitHub controls username normalization while profile name/email come from the IdP .
- Commit attribution on EMU depends on exact primary-IdP-email match . This is a hard design constraint, not a cosmetic mapping.

---

## 3. Answers to All 30 Investigation Questions

### A. Discovery

**A1. How are repositories, depots, streams, and branches organized? — Conditionally feasible to inventory; mapping requires human/per-depot definition.**  
Inventory depot types first (classic/local, stream, graph). For classic depots, branches are directory-tree conventions maintained with `p4 branch` mappings between areas . For stream depots, streams are structured branches with hierarchy and policy defined by stream specs . A depot is not automatically one GitHub repository, and a stream is not automatically one Git branch — repository boundaries must be explicitly decided and recorded.

**A2. What source information can be discovered, including file history, changelists, users, permissions, and metadata? — Feasible subject to service-account permissions; completeness RFV until access is tested.**  
Converters rely on Perforce metadata/content operations such as describe/filelog/print in their pipeline (secondary code summary; verify against pinned tool) . In scope for discovery design: depots, streams, branch views/mappings, submitted changelists and affected files, labels, users and historical submitters, protections/groups, client specs, shelves/pending work, jobs/reviews. **Missing evidence:** no live Perforce server was inspected in this spike, so actual visibility for a GitLift service identity, restricted changelists, archived/purged revisions, and server limits remain **RFV**.

**A3. How can depots/streams be mapped to GitHub repositories and branches? — Conditionally feasible for simple layouts; RFV for complex stream graphs.**  
p4-fusion supports `--branch` sub-paths with optional `depot/path:git-alias`, states branching mode “currently only supports very simple branch layouts,” and has a separate `--streamMappings` mode that can consolidate mapped content into master; it also warns a cycle in the mapping graph breaks that mode . `git p4` can use branch mappings to infer relationships, but Perforce branching is path-convention based . Required deliverable before any conversion: a reviewed **mapping manifest** (source depot/path, included/excluded subpaths, stream/classic branch, target org/repo/branch, cross-boundary changelist rule).

**A4. What limitations exist when discovering large Perforce environments? — Conditionally feasible; sizing must be measured, not assumed.**  
Perforce guidance for git-p4 warns against importing an entire depot unless small (the cited guidance uses <100,000 file revisions and <500 MB as a caution threshold) and notes Git performance degrades with repository size . p4-fusion achieves speed via high parallel connections, has no built-in rate limiting per its README summary, and explicitly needs monitoring so the Perforce server is not impacted . Its published benchmark (26 seconds vs ~42 minutes for 3,393 changelists) is maintainer-reported and cache-dependent . **Next action:** count changelists/files/size/binary share and run a throttled load test against the actual server.

### B. User Mapping

**B1. How are users and historical contributors represented? — Feasible to inventory from history, not only current users.**  
Historical authorship lives on submitted changelists/file revisions. Inventory distinct historical submitters from history itself; deleted/inactive users may no longer appear in current user listings. **RFV:** exact author/committer name, email, and timestamp each pinned converter emits must be sampled from real output. A third-party doc notes authors can come from the email in each Perforce user spec and suggests mailmap where missing/stale — treat as a lead to verify, not a guarantee for the chosen tool .

**B2. How can Perforce users be mapped to EMU managed users? — Conditionally feasible only with an approved Perforce → IdP-primary-email map applied before publication.**  
Build: `historical Perforce userid → intended managed user → current primary IdP email`, plus explicit exceptions. This is mandatory because EMU users cannot add emails and only primary-IdP-email-authored commits associate to the managed account , and the IdP supplies only one email per managed user . **RFV:** whether the selected converter supports a custom author remap, or whether GitLift must post-process with a mailmap/history rewrite before first push.

**B3. Can historical authorship and contribution information be preserved? — Commit authorship conditionally; GitHub contribution-graph attribution is a separate, stricter outcome.**  
Author strings can be preserved in Git commits if the converter emits them and the email map is applied. **Attribution to an EMU account** additionally requires the exact primary-IdP-email match . Do not promise contribution-graph restoration until sampled target commits are verified after push. Any GEI “mannequin” mechanism is irrelevant unless GitHub confirms it applies to this converter-based path — **RFV / not assumed**.

**B4. What happens to unmapped, inactive, or deleted users? — Policy decision required; do not silently rewrite authorship.**  
If no managed account/email match exists, commits may remain in history with historical author strings but must not be promised as attributed to a managed user . Options for PO/security/records decision: (a) retain historical name/email unattributed, (b) map to an approved generic/preservation identity with documented loss of personal attribution, or (c) restrict unmapped-user history to archive. Automatically assigning commits to an active employee would misstate authorship and is not recommended.

### C. Initial Migration

**C1. What approaches are available?**

| Approach | Assessment |
|---|---|
| `git p4 clone //path@all` → `git p4 sync` → Git push | **Conditionally feasible candidate.** Documents full-history import and subsequent sync of new changes . Assess performance/fidelity; LFS mode cannot submit back to Perforce . |
| p4-fusion → bare Git repo → validate → Git push | **Conditionally feasible candidate.** Fast C++ converter; rerun continues from last committed CL . Requires Helix Core C++ API (tested versions listed as 2021.1, 2021.2, 2022.1 in README summary)  — verify current pinned release requirements. |
| Perforce Git Connector | **RFV for this migration.** Documented role is mirroring Git repos into graph depots and serving Git push/clone/pull via Helix  , not converting classic/stream history to GitHub. |
| GEI directly from Perforce | **Unsupported as self-service on current evidence**  . Ask GitHub Expert Services scope in writing . |
| GitHub Importer directly from Perforce | **Unsupported.** This path requires a Git repository; it is not a Perforce converter. Do not design around it. |

**C2. Can changelist history, branches, tags/labels, and file revisions be preserved? — Partially/conditionally; blanket “complete preservation” is not supported.**  
Submitted file states and changelist-derived commits can be reproduced for in-scope paths via `@all`/`sync`  or p4-fusion reruns , but: a changelist spanning multiple mapped branches/paths may become multiple Git commits or none for excluded paths; Perforce revision numbers are not Git objects; integrations are not 1:1 merges ; labels import only via `--import-labels` options with constraints, while `--detect-labels` is deprecated/limited . File-revision parity must be proven by checkpoint byte/hash comparison (Section E), not asserted.

**C3. How are Perforce metadata/relationships represented in GitHub? — Transformed, with external ledger required.**  
Paths become Git paths; selected codelines/streams become branches or a consolidated branch depending on mode ; eligible labels may become tags ; submitter becomes commit author subject to B2. GitLift must maintain an independent **changelist→commit ledger** supporting 0/1/many mappings — do not rely on an unverified `refs/cl/` feature in a pinned release. Protections, stream policy, jobs, shelves, and integration records have no demonstrated automatic GitHub equivalent in the evaluated path; record them in an evidence/exclusion manifest.

**C4. What limitations exist for large repositories, binaries, and Git LFS? — Potentially blocking; delivery-method-specific.**  
p4-fusion discards binaries by default unless `--includeBinaries` is enabled . `git p4` LFS processing exists via `git-p4.largeFileSystem` (only Git LFS implemented) with extension/threshold controls, but large-file systems do not support `git p4 submit` back to Perforce . **Correction to earlier drafts:** do not quote GEI archive/upload limits as if they govern a direct `git push` + `git lfs push` design. The validation spike must confirm, for the exact chosen delivery method and target hosting: per-file/per-push/repo limits, LFS entitlement and per-file limits, and whether LFS pointers **and objects** arrive complete. A repo with pointers but missing objects is a failed migration.

**C5. Which assets cannot be migrated or require transformation?**  
- **Transform with loss of native semantics:** integrations→possible merge parents ; labels→tags only where representable ; streams/classic branches→Git branches/repo boundaries ; file types/path cases→Git tree entries (verify executable/symlink/case behavior on representative files).
- **Excluded by tool unless explicitly handled:** binaries by default in p4-fusion ; `.git` directories in Perforce history are not handled by p4-fusion .
- **No automatic equivalent evidenced (recreate/archive/exclude by decision):** protections/groups, client specs, stream policies, shelves/pending changelists, jobs/reviews, unrestricted/unavailable (archived/purged) content. Classify custom recreation feasibility as **RFV**, not supported.

### D. Delta Migration

**D1. Can post-initial changes be identified and migrated? — Converter-side yes (documented); end-to-end GitLift delta RFV until tested.**  
`git p4 sync` finds new Perforce changes and imports them as Git commits . p4-fusion rerun on same output detects last committed CL and continues onwards . GitLift still must persist high-water marks per mapped path, target ref SHAs, identity-map version, and converter config version across runs.

**D2. How are added/modified/deleted/renamed files accounted for? — Conditionally; validate file-state outcomes, not rename labels.**  
A secondary code summary maps Perforce add/branch/import→add, edit/integrate→modify, delete/move-delete→remove, move/add→add at new path . Git stores tree states, not Perforce move records, so a rename surfaces as delete+add at tree level. Validation must compare resulting path/content manifests, especially cross-boundary moves, case-only renames, delete/re-add, and integrations.

**D3. Can later changes preserve history/contributor info? — RFV end-to-end.**  
Additional commits via sync/rerun are documented  , but author/timestamp/message/branch correctness for delta output must be audited identically to initial output, using the same frozen identity map. Changing the map mid-stream rewrites authorship and SHAs — treat as a new migration generation requiring revalidation.

**D4. Risks: duplicates, conflicts, repeated deltas? — Design required.**  
Rerun-skips-committed logic helps idempotency  but crash/partial-failure behavior is **RFV**. Required controls: append-only mirror (a rebuilt mirror produces new SHAs and breaks SHA-indexed downstream state — secondary caution , ledger-based reconciliation after every run, refusal of non-fast-forward target updates, and **single-writer** operation (Perforce authoritative until freeze; no dual-writes to GitHub). Binary-default exclusion and integration/merge drift  apply to every delta, not just initial import.

### E. Migration Validation

**E1. How can source/target completeness be compared? — Feasible to design; must be executed in validation spike.**  
Freeze a source baseline (mapped paths, latest in-scope submitted CL per path, branch/label inventory, exclusions). For checkpoints and final heads, compare normalized manifests: `path → presence, content hash/bytes, mode/symlink where applicable` from Perforce vs Git tree. Reconcile every in-scope CL in the ledger as mapped-to-commit(s), intentionally-zero-commit (with reason), or failed. Any third-party `validate-migration.sh` must be code-reviewed and supplemented with target-side checks; do not treat its existence as proof.

**E2. Can revisions, branches, history, contributors be validated? — Yes, with different tests per claim.**  
File revisions: byte/hash-check selected `path#revision` against mapped Git trees. Branches: reconcile heads and representative historical checkpoints per manifest. History: ledger cardinality + parent/merge-policy audit. Contributors: audit generated author headers against approved map, then sample GitHub attribution after push (EMU rule . Inaccessible/purged revisions are **unverifiable**, not passed.

**E3. How are expected transformation differences identified? — Feasible with pre-approved register.**  
Before conversion, version an **accepted-differences register**: path remapping, split CLs, synthetic/root commits if the tool creates them, integration→parent policy, label eligibility, file-type normalization, LFS pointer substitution, omitted `.git` dirs , binary policy, identity exceptions. During validation, every diff must match a register entry with source object, reason, owner, and approval — otherwise it is a failure candidate.

**E4. What evidence distinguishes success / accepted difference / failure? — Proposed gate (PO to approve thresholds).**
- **Success:** baseline + high-water mark captured; 100% in-scope CLs accounted in ledger; final-head and sampled checkpoint trees match; required branches/tags/LFS objects present on target; author/access/governance samples pass.
- **Accepted difference:** each exception tied to source object + register entry + approver; zero unapproved exceptions.
- **Failure/no-go:** missing in-scope bytes/CLs without approved exception, unexpected author substitution, branch-head mismatch, missing LFS objects, non-fast-forward divergence, or failed access/governance checks.

### F. Cutover

**F1. Prerequisites before moving development to GHEC EMU?**  
Approved scope/exceptions; EMU enterprise + IdP provisioning ready ; identity map frozen; target org/repos/teams/access designed (not auto-created by a source-code push); rulesets/branch protection/default branch/CI/LFS configured by design; representative end-to-end validation passed; delivery method limits confirmed for exact hosting variant; named go/no-go and rollback owners.

**F2. How are final source changes accounted for? — Freeze → final delta → validate → open GitHub writes.**  
Record final high-water mark, stop new Perforce submissions to in-scope paths (operational freeze and/or protections — exact enforcement **RFV** to test), drain in-flight submissions, run final converter delta  , push, reconcile through final mark, then enable GitHub writes. Never cut over on an unreconciled delta.

**F3. Repository, access, governance checks before approval?**  
Target org/repo/branch/tag/LFS inventory vs manifest; representative build/test; author-attribution samples + unmapped-user report; least-privilege team access verification; rulesets/protections/default branch; CI/secrets posture; backup/retention of ledger, configs, logs, and target SHAs. A successful push alone proves none of the governance items.

**F4. Risks/restrictions/recovery before retiring Perforce?**  
Keep Perforce **read-only** for a PO-approved retention period and keep the append-only Git mirror + ledger (rebuilding mirror changes SHAs . Pre-cutover rollback = Perforce remains authoritative; correct and rerun conversion. Post-cutover return to Perforce is a **separate reverse migration**, not an assured rollback: `git p4 submit` exists  but large-file/LFS mode does not support submit . Set a rollback decision deadline; retire only with records/security sign-off.

### G. Overall Feasibility

**G1. Available approaches/solutions?**  
See C1: `git p4`, p4-fusion (both conditional candidates), Git Connector (RFV for this purpose), GitHub Expert Services (ask scope , GEI self-service (**unsupported** for Perforce .

**G2. Feasible / conditional / unsupported / RFV summary:**

| Capability | Classification |
|---|---|
| Inventory accessible depots/streams/CLs/labels/users | Feasible (permission-dependent) |
| Convert bounded submitted history to Git | Conditionally feasible   |
| Converter-side delta (sync/rerun) | Conditionally feasible   |
| Simple branch mapping | Conditionally feasible  |
| Complex stream graphs / cross-depot CLs | RFV  |
| Integrations as faithful Git merges | Partial/RFV — not 1:1  |
| Labels as tags | Conditionally feasible/RFV per label population  |
| Binaries | Conditionally feasible only with explicit inclusion + size/LFS validation   |
| EMU commit attribution | Conditionally feasible only via primary-IdP-email authorship  |
| Protections/shelves/jobs/reviews auto-migration | Unsupported in evaluated path; custom handling RFV |
| GEI-native Perforce import | Unsupported pending written GitHub confirmation  |
| Bidirectional parallel running (esp. LFS) | RFV/high-risk; not recommended. LFS mode blocks `git p4 submit`  |

**G3. Perforce-specific gaps GitLift must address:** depot/stream discovery, mapping manifest, cross-boundary CLs, integration policy, label policy, binary/LFS strategy, historical identity + exceptions, protections/collaboration-asset disposition, file-type/path normalization, `.git`-dir handling , server-load throttling, independent CL ledger, validation reporting, freeze/cutover runbook.

**G4. Dependencies/risks affecting completeness:** Perforce permissions/server capacity  ; IdP email quality ; converter pinned-version behavior/maintenance (verify p4-fusion feature set in exact release, incl. any CL-ref ledger claim); layout complexity ; target hosting/limits; dual-write divergence. Highest risk: a “successful” run that silently omitted binaries, paths, labels, or attributions.

**G5. Recommended approach/scope:** See Sections 5–6. In short: validate one bounded path end-to-end (initial + repeated delta + freeze cutover + target verification) before committing to build-out; expand scope only per-capability as gates pass.

---

## 4. Metadata Preservation Matrix

| Perforce item | Target treatment | Status |
|---|---|---|
| In-scope submitted file states | Git trees/blobs or LFS pointers+objects | Conditional — prove by hash/byte checks |
| Changelist ID/description | Commit message where emitted **plus external GitLift ledger** | Conditional; support 0/1/many commits |
| Submitter/timestamp | Git author/committer | Conditional on IdP-email map  |
| File revision number | Ledger key only | Not native to Git |
| Stream/classic branch | Git branch or repo boundary per manifest | Conditional  |
| Integration record | Possible Git parent(s) + retained source record | Partial — not 1:1  |
| Label | Git tag if representable | Conditional/RFV  |
| Binary file | Blob or LFS object | Conditional; excluded by default in p4-fusion  |
| Protections/groups/client/stream policy | Separately designed GitHub teams/access/rulesets | No auto-preservation evidenced |
| Shelves/jobs/reviews/pending work | Archive/recreate/exclude by decision | RFV |
| `.git` dirs in history | Exception inventory | Not handled by p4-fusion  |

---

## 5. Limitations Register (Impact → Evidence → Next Action)

| ID | Limitation | Impact | Next action |
|---|---|---|---|
| L1 | No self-service GEI Perforce source  | GEI-based design invalid | Written GitHub confirmation incl. Expert Services scope/hosting  |
| L2 | Simple-layout limits; stream-graph cycles break modes  | Wrong/missing branches | Mapping manifest + complex-layout tests |
| L3 | Integrations ≠ Git merges  | Future merge misses files | Merge-policy decision + fidelity test; consider no-merge policy |
| L4 | Binaries ignored by default  | Silent content loss | Binary inventory; include/LFS or approved exception; reconcile counts |
| L5 | Labels constrained; detect-labels deprecated  | Missing/misplaced tags | Label inventory + import test |
| L6 | EMU attribution = primary IdP email only  | Lost attribution | IdP audit + frozen map before conversion |
| L7 | LFS mode import-only back to Perforce  | No bidirectional LFS rollback | Single-writer freeze design; LFS delivery test |
| L8 | Server load/performance   | Server degradation/time overrun | Throttled sizing run on real server |
| L9 | `.git` dirs not handled  | Omitted content | Depot scan + exception register |
| L10 | Unverified pinned-release features (e.g., CL refs) | Broken traceability if assumed | Pin version, inspect release, build independent ledger |
| L11 | Permissions/purged content may hide history | False completeness | Access audit + unverifiable-content report before claims |

---

## 6. Recommended Migration Approach and Proposed Scope

**Recommended journey (for validation, not yet a build commitment):**
1. **Discover & classify** — depots, streams/classic branches, CLs, file types/sizes (binary share), labels, integrations, historical users, protections, shelves/jobs/reviews, unavailable content.
2. **Approve mapping manifest + accepted-differences register.**
3. **Converter bake-off on representative path** — pinned `git p4` vs pinned p4-fusion; measure fidelity, delta behavior, runtime, and server load. Do not select on benchmark claims .
4. **Convert to staging bare Git mirror** with frozen identity map; generate CL ledger + exclusion report; include required binaries or stop.
5. **Validate** checkpoints + final heads (trees, branches, tags, authors, LFS objects).
6. **Publish to EMU org** via tested Git/LFS push method for the exact hosting variant; re-verify attribution/access/governance on target.
7. **Delta + freeze cutover** — Perforce authoritative until final delta/reconciliation/go-no-go; then Perforce read-only retention.

**Candidate MVP only if validation gates pass:** one bounded depot path/stream; accessible submitted history; **all required content including binaries if present**; reproducible conversion; author-exception report; tested delta rerun; GitHub push; evidence pack; freeze cutover.  
**Excluded until separately proven:** arbitrary multi-depot stream graphs, faithful integration semantics, universal label conversion, auto-migration of shelves/jobs/reviews/protections, bidirectional coexistence, guaranteed attribution for unmapped users.

**Validation-spike exit gates (proposed, PO to approve):** 100% in-scope CLs ledger-accounted; 0 unapproved final-head tree diffs; sampled historical checkpoints pass; mapped-author samples use correct primary IdP emails; ≥2 successful delta runs with no duplicates; interrupted-run recovery demonstrated; target branches/tags/LFS verified complete; server load within agreed bounds.

---

## 7. GitLift Gaps and Candidate Backlog

| Pri | Candidate item | Closes when |
|---|---|---|
| P0 | GitHub written position: GEI/Expert scope, hosting variant, limits for chosen delivery | Letter/ticket referencing Perforce→GHEC EMU |
| P0 | Representative converter validation spike (pinned releases) | Section 6 exit gates evidenced |
| P0 | Discovery + mapping manifest + asset inventory | Signed manifest incl. unavailable content |
| P0 | Identity mapping + exception policy | Historical-user inventory; frozen map; target samples pass |
| P0 | CL ledger + validation/evidence pack | 0/1/many reconciliation report generated |
| P0 | Binary/LFS + target delivery assessment | Objects verified on target; limits confirmed |
| P1 | Delta idempotency + freeze cutover runbook | Repeated/interrupted delta tests pass |
| P1 | Branch/integration/label policy | Real-graph tests + developer acceptance |
| P1 | Access/governance recreation design | Signed Perforce→GitHub access matrix validated |
| P2 | Shelves/jobs/reviews disposition | Archive/recreate/exclude decision per asset |
| P2 | Tool governance | License/maintenance/version pinning/support owner recorded |

**Capability gaps to build (if PO proceeds):** Perforce source adapter, identity mapper, CL ledger, exclusion/validation reporting, LFS-aware publisher, freeze/cutover checks.

---

## 8. Decisions Required from the Product Owner

1. Target hosting: **github.com or GHE.com** EMU enterprise?
2. Will GitHub confirm any supported/expert Perforce path in writing (L1)?
3. Unmapped/deleted users: retain unattributed, generic identity, or archive-only?
4. Binaries/LFS: required-complete (expected) or approved-loss exceptions per path?
5. Integration policy: merge-parent fidelity vs linear/no-merge history shape?
6. Cutover freeze window acceptable? Retention period for read-only Perforce + mirror/ledger?

## 9. Acceptance / Definition-of-Done Mapping

- **AC1:** Sections 3A–3F cover discovery, user mapping, initial migration, delta, validation, cutover. ✔
- **AC2:** Section 5 gives each limitation impact (context), evidence citations, and next action. ✔
- **AC3:** Insufficient-evidence capabilities are marked **RFV** with missing evidence named (notably: pinned p4-fusion CL-ref feature, complex streams, label coverage, LFS-at-scale, delta crash recovery, Git Connector suitability, expert-services scope). ✔
- **AC4:** Sections 6–7 recommend approach, phased scope, gaps, risks, follow-up backlog. ✔
- **Remaining DoD step outside this document:** Product Owner review/sign-off must be recorded separately; this report is the decision-ready input to that review, not a substitute for it.

**Bottom line for GitLift:** Proceed to a bounded validation spike. Market nothing broader than what that spike proves on a representative depot — especially around GEI support, binaries/LFS, labels/integrations, and EMU attribution.
