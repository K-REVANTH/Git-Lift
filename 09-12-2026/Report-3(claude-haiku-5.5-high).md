# Perforce Helix Core → GHEC EMU Migration Feasibility Report

**Status:** Research spike, research-only. No implementation, proof of concept, or migration was performed.
**Date of assessment:** 2026-12-09

## Evidence limits (read first)

- **Search budget:** I used all 5 searches allowed for this session on the first batch. A second batch of 4 searches was rejected by the limit. The planned checks were not run: the Perforce Helix Core Git Connector, Perforce permissions and protections, p4-fusion label and LFS support, and resolution of the GitHub documentation conflict on Perforce.
- **Source quality:** Most primary evidence comes from GitHub documentation and the git-p4 and p4-fusion tool documentation. Several points rely on third-party blogs, a DeepWiki page, a Medium article, and an RFC patch. These are flagged where used.
- **Unverified claims:** Anything marked *general knowledge* comes from my background knowledge and was not checked in this session.
- **Classification rule:** Where I could not find evidence, the capability is marked **Requires Further Validation (RFV)** and the missing evidence is named. Nothing is treated as confirmed without a source.

---

## 1. Executive Summary

**Verdict: Conditionally feasible for text-based history through open-source converters. Not established as a GitHub-supported path. Full fidelity is not established.**

- **No confirmed GitHub-supported importer.** GitHub's GEI supported-sources page lists Azure DevOps, Bitbucket Server/DC, GitHub.com, GHES, GHE.com, and GitLab. Perforce is not on it . The GEI CLI README also lists only Azure DevOps, GitHub, and GitLab as generally available sources . A GitHub migration-paths page appears to list "Any Perforce repository to GitHub.com" with GEI tooling , but the extracted text is garbled and the row-to-tooling binding is unclear. **Until GitHub confirms in writing, treat a GEI-native Perforce path as unsupported.**
- **Best-documented route:** Convert Perforce history to Git with an open-source tool (p4-fusion or git-p4), then push to GitHub. p4-fusion reads changelist metadata and file history and maps each changelist to a commit .
- **Identity is the largest risk.** On EMU, users cannot add email addresses to their accounts. Only commits authored with the user's primary IdP email attribute to managed user accounts . The Perforce-to-IdP identity map must exist before conversion.
- **Known silent-loss risk:** p4-fusion ignores binary files by default unless `--includeBinaries` is set .
- **Largest gaps:** binaries and LFS, labels, branch integrations, permissions, unmapped/deleted users, cutover freeze, and a validation method.
- **Recommendation:** Approve a time-boxed follow-up validation spike. Do not commit to a full-fidelity Perforce migration build yet.

---

## 2. Source SCM Assessment (Perforce Helix Core)

| Aspect | Finding | Evidence | Confidence |
|---|---|---|---|
| Branching model | Perforce has no native Git-style branch. It organizes content as directory trees and places logical branches by convention. The `p4 branch` command records mappings between areas. |  | High |
| Stream model | Stream specs exist. p4-fusion has a stream-mapping mode that uses them. |  | Medium |
| Changelists | The atomic unit of history. p4-fusion creates one Git commit per changelist and a `refs/cl/<CL>` ref for traceability. |  | High |
| Labels | Not global. A label can sit on a view or subdirectory, which complicates partial imports. |  | High |
| Integrations | Perforce integrations do not map 1:1 to Git merges. Partial and cherry-pick integrations have no Git equivalent. |  | High (tool docs); Medium (secondary source for partial/cherry-pick) |
| Ecosystem tools | git-p4 (ships with Git), p4-fusion (Salesforce, C++), Perforce's Git Connector (described in a secondary source only), Git Fusion (legacy; secondary sources describe 2017 documentation). |  | Medium |

---

## 3. Migration Feasibility by Phase

Status key: **S** = Supported (documented), **C** = Conditionally feasible, **U** = Unsupported (documented or no evidence of support), **RFV** = Requires Further Validation.

### A. Discovery

**A1. How are repositories, depots, streams, and branches organized?**
Perforce stores content as a directory tree. Branches are conventions, and relationships are recorded with branch mappings . p4-fusion supports a branch mode with depot sub-paths and a stream-mapping mode . **Status: RFV** for full depot and stream hierarchy, stream types, and graph shape.

**A2. What source information can be discovered?**
- Changelist descriptions come from `p4 describe`. File history comes from `p4 filelog`. Content comes from `p4 print`. Actions include add, edit, delete, move, integrate, and branch .
- git-p4 can use client specs . Preserving users requires Perforce admin privileges .
- **Not verified:** user specs, protections (permissions), shelved changes, jobs, and review metadata. **Status: RFV.**

**A3. How can depots or streams map to GitHub repositories and branches?**
- p4-fusion takes a depot path and maps `--branch` sub-paths to Git branches, with an optional `depot/path:git-alias` form .
- git-p4 detects branches from subdirectories with `--detect-branches`, but states that branch relationships are difficult to infer automatically. An explicit `git-p4.branchList` setting is the fallback .
- p4-fusion's branching mode "currently only supports very simple branch layouts" .
- **Status: C** for simple, single-depot layouts. **RFV** for complex stream graphs. A secondary source says cyclic stream mapping graphs break git-p4 .

**A4. What limitations exist when discovering large environments?**
- git-p4.py has performance issues on depots larger than 1 GB and is single-threaded Python 2 .
- p4-fusion can generate over 150,000 requests in seconds with high thread counts. It has no built-in rate limiting . Monitor the server during conversion .
- Speed depends on cache state. A cold cache makes the first runs much slower .
- The benchmark (26 seconds vs 42 minutes for 3,393 changelists) is self-reported by the tool's maintainers .
- **Status: C.** Needs a sizing run against your own server (changelist count, depot size, binary share).

### B. User Mapping

**B1. How are users and contributors represented in Perforce?**
Changelists carry a user identity, which `p4 describe` exposes . In Perforce, the user spec carries an email field (*general knowledge, not verified*). **Status: RFV** for the exact fields each tool reads.

**B2. How can Perforce users map to EMU managed users?**
- EMU users cannot add emails to their accounts. Only commits authored with the user's primary IdP email attribute to managed accounts. Commits using a GitHub noreply address cannot be reattributed .
- **Implication (inference):** The Perforce-to-IdP-email map must be applied during conversion, because the author is stored in the commit object. Correcting it later means rewriting history, which changes SHAs ( notes that rebuilding a mirror produces new SHAs).
- **Status: C**, dependent on IdP data quality. The tool's author-remap capability is **RFV**.

**B3. Can historical authorship and contribution be preserved?**
- Commit authorship can be preserved if the author email maps to a managed user's primary email .
- Mannequins are a GEI mechanism for non-commit activity such as issues and comments. Mannequins are documented for GEI migrations only . Perforce has no equivalent artifacts (inference), so this mechanism is largely not applicable.
- **Status: C** for commit authorship. **N/A** for mannequins.

**B4. What happens to unmapped, inactive, or deleted users?**
- **Documented:** Commit attribution depends on email matching . A mannequin can only be reclaimed by an existing organization member .
- **Not documented:** The behavior for commits whose author matches no account, and any Perforce handling of deleted or inactive users.
- **Status: RFV, plus a PO decision.** Options are to keep the original name and email (unattributed) or remap to a designated identity (loses attribution).

### C. Initial Migration

**C1. What approaches exist to migrate Perforce content and history to GHEC?**

| Approach | What it does | Notes | Status |
|---|---|---|---|
| git-p4 | Imports full history with `@all`, labels, and branch detection . | Ships with Git. LFS mode is import-only; it cannot submit back to Perforce . | C |
| p4-fusion | Fast C++ converter with branch and stream-mapping modes and incremental re-runs . | Requires Helix Core C++ API 2021.1+ and OpenSSL 1.1.1 . | C |
| Perforce Git Connector / Git Fusion | Perforce's Git server layer. | Described in secondary sources only; Git Fusion docs are from 2017 . | RFV |
| GEI (GitHub-native) | GitHub's importer. | Perforce is not on the supported-sources list . | U (pending GitHub confirmation) |
| GitHub Importer | Imports Git repos. | Does not support non-Git VCS such as Mercurial, Subversion, or TFVC . Not available on GHE.com . | U |

**C2. Can complete changelist history, branches, tags or labels, and file revisions be preserved?**

| Artifact | Status | Basis |
|---|---|---|
| Changelist history | C | One commit per changelist, traceable through `refs/cl/<CL>`  |
| File revisions | Partial (RFV for exact revision equivalence) | Tool reads filelog and print ; no revision-level parity test found |
| Branches | C for simple layouts |  |
| Integrations as merges | Partial | Not 1:1; later merges may miss files  |
| Labels / tags | RFV | Labels are not global; import can fail if a label's changelist is outside imported branches . `--detect-labels` is deprecated . p4-fusion label support not verified. |
| Binary files | C (flag required) | Ignored by default; `--includeBinaries` changes this  |

**C3. How are Perforce-specific metadata and relationships represented in GitHub?**
- Changelist number: `refs/cl/<CL>` ref .
- Labels: annotated tags on the mapped commit , where a matching commit exists.
- Streams and branches: Git branches, or consolidation into a single branch via stream mapping .
- Users: commit author, subject to B2.
- Permissions, jobs, shelves, client specs: no evidenced GitHub equivalent. Record them in an external evidence manifest.
- Commit message format: **RFV**.

**C4. What limitations exist for large repositories, binaries, and Git LFS?**
- Git-side limits (apply to the GitHub target): 2 GiB per commit; 100 MiB per file after migration; 400 MiB per file during GEI migration; 40 GiB per repository (public preview); 255-byte ref names .
- GEI does not migrate LFS objects. They must be pushed separately .
- GitHub Enterprise Cloud LFS per-file limit is 5 GB .
- git-p4 LFS mode is import-only . Configuration keys exist (`git-p4.largeFileSystem`, `git-p4.largeFileExtensions`) .
- p4-fusion LFS support: **RFV**.

**C5. Which Perforce assets cannot be migrated or require transformation?**
- **Cannot migrate (no evidence):** Permissions and protections, shelved changes, jobs, and review data.
- **Partial or transformed:** Labels, integrations, client-spec-based paths, file types (*general knowledge: Perforce file types such as executable bits may not map directly; not verified*).
- **Excluded by tool:** Binary files by default ; `.git` directories in Perforce history .
- **Target-side, recreate manually:** Repository rulesets, branch protections, secrets, and access. A 2025 Medium article states rulesets are not supported by GEI . This is dated and conflicts with nothing I could check, so **verify**. GEI does not migrate user access to repositories .

### D. Delta Migration

**D1. Can changes made after the initial migration be identified and migrated?**
p4-fusion re-run detects the last committed changelist and continues from there . git-p4 supports incremental sync . **Status: C** for linear text history. **RFV** for branch-mode and multi-run correctness. No evidence was found for re-runs in branch mode.

**D2. How are added, modified, deleted, and renamed files accounted for?**
p4-fusion maps add, branch, and import to add; edit and integrate to modify; delete and move/delete to remove; and move/add to add at the new path . A Perforce rename therefore becomes a remove plus an add. Git does not store renames, so rename identity depends on Git's similarity detection (*inference*). **Status: C.** Validate on rename-heavy depots.

**D3. Can subsequent changes preserve original history and contributor information?**
Likely, if the tool carries author and date from each changelist, as it does for initial import. **Status: RFV.** Not verified for delta runs.

**D4. What risks exist around duplicate changes, conflicting updates, and repeated delta migrations?**
- **Duplicates:** The re-run logic skips committed changelists . Behavior after a partial failure is **RFV**.
- **Conflicts:** If developers write to both systems, the next delta will not fast-forward cleanly. This is an inference. A single-writer model is needed.
- **Mirror integrity:** Keep the mirror append-only. Rebuilding it changes SHAs, and tools that index by SHA then break .
- **Silent exclusions:** Binaries are excluded by default in each delta as well .
- **Merge drift:** Non-1:1 integrations can cause later merges to miss files. The mitigation is `--noMerge`, which changes the history shape .

### E. Migration Validation

**E1. How can source and target be compared to establish completeness?**
No official Perforce-to-Git validation procedure was found. p4-fusion reportedly ships `validate-migration.sh`, per a third-party wiki . **Status: RFV.** Proposed checks (*inference*): changelist count vs. `refs/cl` count; sampled file-content hash comparison at selected changelists; branch and tag count reconciliation.

**E2. Can file revisions, branches, history, and contributor information be validated?**
- `refs/cl` provides a traceable ledger from changelist to commit .
- Contributor validation depends on the email map (B2).
- **Status: RFV** for revision-level and branch-level checks.

**E3. How can expected differences from transformation be identified?**
Expected differences include binaries excluded by default, merges that do not reproduce Perforce integrations, labels that did not import, author rewrites, and excluded `.git` directories . **Status: C.** A documented accepted-differences register is required.

**E4. What evidence distinguishes success, accepted difference, and failure?**
GEI provides a migration log and a SUCCEEDED or FAILED state , but only for GEI-based migrations. For a Perforce path, no official standard was found. **Status: RFV.** Proposed evidence pack (*recommendation*): changelist ledger, excluded-asset manifest, author-map exception report, hash-sample results, and branch and tag reconciliation.

### F. Cutover

**F1. What prerequisites must be met before moving development to GHEC EMU?**
- Decide EMU before creating the enterprise. This choice affects how members authenticate .
- Confirm whether the target is github.com or GHE.com. The GitHub Importer is unavailable on GHE.com .
- Complete the IdP email map (B2).
- Check organization rulesets. Commit-author rules can cause failures .
- Plan team and access recreation. Repos are created private by default, and team access is not migrated in repo-level migrations .

**F2. How can final source changes be accounted for during cutover?**
Run a final delta after a Perforce write freeze, then validate it, then open the Git repository. The re-run capability is documented . **The freeze mechanism is not verified** (*Perforce protections are a likely lever; general knowledge*).

**F3. What repository, user-access, and governance checks are required before cutover approval?**
- Repository: size and LFS checks (C4), `git-sizer` review , ref-name length, and branch and tag reconciliation.
- User access: EMU membership for each mapped user. Access must be rebuilt manually .
- Governance: rulesets and branch protections (RFV, see C5).

**F4. What risks, restrictions, and recovery considerations apply before retiring Perforce?**
- Keep the converted mirror and the changelist ledger. A rebuilt mirror changes SHAs .
- git-p4 submit can push Git changes back to Perforce , but LFS-mode repositories cannot . Reverse-sync readiness is **RFV**.
- Keep Perforce read-only for an agreed retention period (*recommendation*).

### G. Overall Feasibility

**G1. What migration approaches or existing solutions are available?**
See C1. Options are git-p4, p4-fusion, the Perforce Git Connector (RFV), GitHub expert services for large repositories , and GEI (unsupported pending confirmation).

**G2. Which capabilities are feasible, conditionally feasible, unsupported, or require validation?**

| Capability | Classification | Basis |
|---|---|---|
| Text source history at changelist granularity | C |  |
| Changelist-to-commit traceability | C |  |
| Incremental delta from last changelist | C (linear); RFV (branch mode) |  |
| Simple branch mapping | C |  |
| Integrations as merge commits | RFV / Partial |  |
| Labels as tags | RFV |  |
| Binaries | C (flag; size limits apply) |  |
| Git LFS objects | RFV |  |
| Commit author attribution | C (IdP email required) |  |
| Mannequin attribution | N/A |  |
| Permissions and protections migration | U (no evidence of support) |  |
| GEI-native Perforce import | U (pending GitHub confirmation) |  |
| Shelves, jobs, and reviews | RFV | No evidence gathered |
| Bidirectional parallel running | RFV (high risk; not recommended) |  |

**G3. What Perforce-specific gaps must GitLift address?**
Changelist identity; stream and branch policy; integration semantics; labels; binary and LFS strategy; IdP-based author mapping; unmapped and deleted user policy; shelves and reviews; permissions inventory; file-type mapping; `.git` directory handling; Perforce server load control; and a freeze-based cutover model.

**G4. What dependencies and risks could affect migration completeness?**
- Perforce server capacity and admin access .
- IdP primary-email data quality (B2).
- Converter maintenance status. One secondary source mentions a mid-2024 last release, but the wording is ambiguous about which tool it refers to . **Verify.**
- Helix Core C++ API and OpenSSL version constraints for p4-fusion .
- GitHub target limits (C4) and ruleset conflicts (F1).
- The GitHub documentation conflict on Perforce (L1 below).
- Source freshness: several sources are dated (2015, 2017, 2025).

**G5. What is the recommended migration approach and proposed scope for GitLift?**
See Section 7.

---

## 4. Metadata Preservation and Transformation Assessment

| Perforce metadata | Target representation | Preservation | Source |
|---|---|---|---|
| Changelist | Commit plus `refs/cl/<CL>` | Preserved (text) |  |
| Changelist description | Commit message | Likely; format RFV |  |
| Submitter | Commit author | Conditional on IdP email |  |
| Depot path | Repo or branch | Conditional on layout |  |
| Stream | Branch or consolidated branch | Conditional |  |
| Branch integration | Merge commit | Partial |  |
| Label | Annotated tag | RFV / partial |  |
| File revision | Git blob in commit | Partial |  |
| Binary file | Blob or LFS pointer | Excluded by default |  |
| Permissions and protections | None documented | Not preserved | No evidence |
| Shelves, jobs, reviews | None documented | Not preserved (evidence gap) | No evidence |

---

## 5. Supported, Unsupported, and Uncertain Capabilities

**Supported (GitHub-documented, applies to Git-side target):**
- GitHub Git-side size and ref limits .
- Commit attribution by primary IdP email on EMU .

**Unsupported or not evidenced:**
- GEI-native Perforce import (pending GitHub confirmation) .
- Non-Git VCS through GitHub Importer .
- Permission migration .

**Conditionally feasible:**
- Linear text history through open-source converters .
- Simple branch layouts .

**Requires Further Validation (missing evidence in brackets):**
- Labels [label-placement and import-success tests for the chosen tool].
- Integrations [merge-fidelity test on real branch graphs].
- LFS and large binaries [converter LFS support; LFS push at scale].
- Unmapped and deleted users [policy and tool behavior].
- Shelves, jobs, and reviews [inventory and mapping rules].
- Validation procedure [official or tested method].
- Cutover freeze [Perforce protections test].
- Git LFS push tooling for the target.
- Perforce Git Connector suitability [primary Perforce documentation].

---

## 6. Migration Risks and Limitations Register

| ID | Limitation | Impact | Evidence | Next action |
|---|---|---|---|---|
| L1 | GitHub documentation conflict on Perforce support | No confirmed GitHub-supported path; risk of building on an unsupported assumption |  vs.  | Obtain written confirmation from GitHub |
| L2 | GitHub Importer does not support non-Git VCS | Cannot be used directly |  | Exclude from design |
| L3 | GitHub Importer unavailable on GHE.com | Blocks that tool if the target is GHE.com |  | Confirm EMU hosting |
| L4 | Binaries excluded by default | Silent content loss |  | Set explicit policy; reconcile counts |
| L5 | `.git` directories in Perforce history not handled | Content omitted |  | Scan depots |
| L6 | Integrations not 1:1 to merges | Merge history and later merge correctness at risk |  | Merge-policy decision; fidelity test |
| L7 | Label import constraints | Missing or misplaced tags |  | Label inventory and import spike |
| L8 | Branch detection is difficult and simple-layout only | Wrong branch partitioning |  | Branch mapping specification |
| L9 | Server load and performance | Perforce server degradation |  | Throttled load test in validation spike |
| L10 | Git-side size and ref limits | Migration failure for large commits, files, or refs |  | Repo scan with git-sizer |
| L11 | LFS objects not migrated; LFS import-only in git-p4 | Binary-heavy depots cannot be bidirectional |  | LFS design spike |
| L12 | Per-file LFS limit 5 GB | Oversized binaries rejected |  | Size inventory |
| L13 | EMU attribution depends on primary email; noreply cannot be reattributed | Loss of commit attribution |  | IdP email audit before conversion |
| L14 | Mannequin reclaim needs an existing org member; GEI only | No attribution path for non-members |  | PO decision on unmapped users |
| L15 | Organization rulesets can block commits | Push or migration failure |  | Review rulesets before import |
| L16 | No user access migration | Manual access rebuild |  | Permission mapping spike |
| L17 | Ruleset support claim (2025 source) | Possible rework if rulesets are needed |  | Verify current status |
| L18 | Converter maintenance and dependency risk | Build breakage; security exposure |  | Verify maintenance; pin versions |
| L19 | Benchmark is self-reported | Overestimated performance |  | Measure on own data |

---

## 7. Recommended Migration Approach

**Decision for the Product Owner:** Proceed with a **time-boxed validation spike**. Do not commit to full-fidelity Perforce migration development.

**Option comparison:**

| Option | Assessment |
|---|---|
| 1. GEI-native Perforce source | Not feasible on current evidence. Revisit only if GitHub confirms support. |
| 2. Converter (p4-fusion) → bare Git mirror → author remap → Git push to EMU repo | **Recommended candidate** for text history. Push method is an inference, since GEI does not accept this source. |
| 3. git-p4 | Fallback for label and LFS-based import. Slower; import-only in LFS mode. |
| 4. Perforce Git Connector | Unverified. Evaluate in the validation spike. |
| 5. GitHub expert services | Ask GitHub whether this is available for Perforce. |
| 6. Freeze-based cutover | **Recommended** cutover model. Avoid dual-writes. |

**Proposed phased scope (for PO decision, not implementation):**
- **Phase 0 (follow-up validation spike):** Resolve L1; test the RFV items on a representative depot. Out of scope for this spike.
- **Phase 1 (MVP):** Single depot path or stream; linear text history; changelist traceability; IdP author map; delta re-run with freeze; evidence pack. Exclude binaries, LFS, labels, shelves, and permissions.
- **Phase 2:** Branches and merge policy; labels.
- **Phase 3:** Binaries and LFS; permissions inventory and recreation.

---

## 8. GitLift Gaps and Proposed Backlog

| # | Candidate story | Type | Depends on |
|---|---|---|---|
| 1 | Obtain GitHub's written position on Perforce source support (resolves L1) | Research | None |
| 2 | Validation spike: converter on a representative depot (text only), with CL count, hash-sample, and author checks | Research | 1 |
| 3 | Perforce-to-IdP identity mapping with an exception report | Story | IdP data access |
| 4 | Changelist-to-commit ledger and evidence pack | Story | 2 |
| 5 | Unsupported-asset inventory (shelves, jobs, reviews, protections, client specs) | Research | Perforce admin access |
| 6 | Binary and LFS strategy spike | Research | 2 |
| 7 | Branch mapping and merge-policy specification | Research | 2 |
| 8 | Label import spike | Research | 2 |
| 9 | Delta sync and freeze-based cutover runbook | Story | 2, 4 |
| 10 | Perforce server load and throttling assessment | Research | Server access |
| 11 | Converter governance: version pinning, maintenance review, licensing | Story | 2 |
| 12 | Target readiness checks: rulesets, sizes, team and access plan | Story | 1 |

**GitLift capability gaps:** A Perforce source adapter; identity mapping; changelist ledger; asset-exclusion reporting; validation reporting; freeze and cutover checks.

---

## 9. Open Decisions for the Product Owner

1. **Target hosting:** Is the EMU enterprise on github.com or GHE.com? (Affects tool availability, L3.)
2. **Vendor confirmation:** Will GitHub confirm Perforce source support in writing? (L1.)
3. **Unmapped users:** Keep original identity unattributed, or remap to a designated identity? (B4, L14.)
4. **Binaries:** Exclude, or migrate through LFS? (C4, L4, L11.)
5. **Merge policy:** Linear history, or merge commits from Perforce integrations? (L6.)
6. **Cutover:** Accept a write-freeze window? Length? (F2.)
7. **Retention:** How long to keep Perforce read-only and the converted mirror? (F4.)
