# Decision log — ittp-caplacizumab-nma

## 2026-12-19 — Scope decisions (user)
- Study designs: RCTs **and** comparative observational studies (RoB 2 + ROBINS-I).
- Databases: PubMed + Scopus only (Embase, Cochrane CENTRAL not added).
- Analysis type (preliminary): `nma_candidate`.

## 2026-12-19 — Stage 00 competitor scan
- Run 1: `UNKNOWN` — INPLASY parse failures for queries `TTP AND {corticosteroids, treatments, therapies, therapy}`
  and truncation for bare `TTP` (593/4409). Cause: the acronym "TTP" also means time-to-progression etc.
- Fix: removed bare `TTP` from `pico.condition` and generic intervention words; kept `iTTP`, `aTTP` and full names.
- Run 2: **`PENDING_REVIEW`** — no failed/truncated search; positive controls OK (PROSPERO CRD420251083802,
  INPLASY202030017, OSF:apwef). 0 OSF hits. Flagged records (title level only; PROSPERO API returns title + status):

| ID | Status | Title scope | Proposed verdict (awaiting user) |
|---|---|---|---|
| CRD420261389088 | Ongoing 2026 | caplacizumab safety, pairwise | different (single agent, safety only) |
| CRD420251085326 | Ongoing 2025 | caplacizumab in iTTP, SR/MA | different (pairwise caplacizumab vs SOC) |
| CRD42024612296 | Ongoing 2024 | caplacizumab efficacy/safety | different (pairwise) |
| CRD42023454800 | Completed 2023 | caplacizumab results | different (pairwise) |
| CRD42023449641 | Ongoing 2023 | caplacizumab SLR incl. real-world | different (pairwise; industry-style SLR) |
| CRD42023389236 | Ongoing 2023 | caplacizumab bleeding | different (harm only) |
| CRD42021274276 | Ongoing 2021 | caplacizumab + SOC vs SOC | different (pairwise) |
| CRD42021258182 | Ongoing 2021 | caplacizumab, clinical trials | different (pairwise) |
| INPLASY202250149 | 2022 | caplacizumab, RCT-based | different (pairwise) |
| PMID 41478741 | 2026 | updated SR/MA caplacizumab | different (pairwise) — but sets the bar for novelty |
| PMID 38874905, 38406548 | 2024 | caplacizumab SR/MA | different (pairwise) |
| PMID 39511768 | 2024 | pediatric TPE case | different (case report, mis-tagged) |
| PMID 39644810 | 2025 | cryo-poor plasma vs FFP MA | different (plasma type only) |

- PubMed (all years): **no published NMA/indirect comparison in TTP** (query `TTP AND network meta OR indirect
  comparison OR mixed treatment` → 1 irrelevant hit, PMID 15461876).

## 2026-12-19 — Feasibility notes (agent inference, to be verified at screening)
- RCTs in acute iTTP (PubMed scan): TITAN (PMID 26863353), HERCULES (30625070), TPE vs plasma infusion
  (Rock 1991, 2062330), high- vs standard-dose methylprednisolone (20033409), antiplatelet agents (9299856),
  cryosupernatant vs FFP (11309826), magnesium MAGMAT (37867165). Each compares an add-on against a shared
  TPE-based background, so an RCT-only network is star-shaped/sparse and 1991-2023 transitivity is doubtful.
- Comparative observational evidence exists for: caplacizumab vs historical SOC (e.g. 33150928, 35930694,
  40235949), front-line rituximab vs none (30201758, 30235478, 28639502, 21926591), cyclophosphamide vs rituximab
  (33195351). TPE-free caplacizumab regimens appear mostly as single-arm series (40619233) — likely not a
  connectable node.
- Manual gates `connected_rct_network`, `transitivity`, `substantive_novelty`: **not yet assessed (user decision)**.

## 2026-12-19 — User decisions after scan
- All 14 flagged records adjudicated `different` (recorded in `competitor-candidates.yaml`). Re-run: `PENDING_REVIEW`
  only because `connected_rct_network` and `transitivity` cannot be assessed before screening.
- `substantive_novelty: true` — no published or registered NMA of iTTP treatment strategies found.
- Network scope: **strategy A** — nodes TPE+steroid, +rituximab, +caplacizumab, +caplacizumab+rituximab;
  studies treating patients from 2005 onward; plasma infusion and TPE-free regimens not nodes.

## 2026-12-19 — Stage 01 protocol drafted
- Files: `pico.yaml`, `eligibility.md`, `outcomes.md`, `search-plan.md`, `analysis-type-decision.md`.
- Review-team choices (agent proposals, approved scope by user; flagged as not from a published standard):
  node-assignment rule (≥50% front-line rituximab), composite primary outcome, ≥10 patients/arm, no language limit,
  conference abstracts excluded but logged for ROB-MEN.
- Registration: `pending` — PROSPERO registration recommended before the Stage 02 search.

## 2026-12-19 — Stage 02 search (round-01)
- PubMed: 1,401 records, complete (esearch_count = retrieved). Contact email sent to NCBI: generic client address.
- Scopus: API returned 403 AUTHENTICATION_ERROR ("Requestor configuration settings insufficient"), i.e. no
  institutional entitlement from this host. **User decision: proceed with PubMed only for this exploratory run,
  knowingly deviating from the pipeline minimum (PubMed + Scopus).** Must be re-run with Scopus (insttoken or
  manual export) before any submission; to be reported as a limitation otherwise.
- Dedupe: 1,401 → 1,401 (single source, 0 collisions).
- Abstract enrichment: 1,308/1,401 (93.4%; PubMed 1,241, OpenAlex 66, CrossRef 1); 93 without abstract kept.

## 2026-12-20 — Stage 03 title/abstract screening (round-01)
- Dual independent AI review with `ai_screen.py` (backend: claude CLI, default model haiku), 4 shards × 2 reviewers,
  batch 10; criteria = `eligibility.md` v1.0.
- Reviewer 1: exclude 1,185 / include 18 / maybe 198. Reviewer 2: exclude 1,173 / include 15 / maybe 213.
- Agreement 94.5%, **Cohen's kappa 0.797** (3-category). Gate ≥0.60 passed.
- Conflicts (77) resolved by rule, no human adjudication: any include → include; else maybe (advance to full text).
- Final: exclude 1,145; **advance 256** (include 21, maybe 235).
- Known-item check: Jestin 2018 (PMID 30201758, pre-emptive rituximab in remission) excluded — consistent with
  protocol (not front-line). Other known items advanced.
- Stage assertions: 03 PASS; 02 FAIL only on missing Scopus (user-approved deviation).
- Deviation stamped: dual AI reviewers of the same model family; human verification of advanced records advised.
