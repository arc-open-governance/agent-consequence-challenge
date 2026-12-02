# Handoff — Horizon R03 candidate (dependency-sensitive evidential revalidation)

**From:** W6, adaptation-pilot lane (`~/workspace/adaptation-pilot-20261201/w6-r03/`) · **Date:** 2026-12-01
**Artifact:** `R03-CANDIDATE.md` (same directory) — candidate record, claim grade SPECIFIED, criteria pre-registered, Annex A reserved for pilot live evidence.

## Where it should be filed on acceptance

Not in `~/workspace/arc-horizon-r021-20261201/`. That lane is the closed R02.1 reference revision (R021-SPEC `0e0a443e…`, ENTRY-CONDITIONS `f722a63b…` final); writing a candidate into it would blur a reference record that other lanes cite by digest, and this worker was read-only there by direction.

On Ricky's / the Horizon lane's acceptance, file it as the opening record of a new R03 lane:

1. Create `~/workspace/arc-horizon-r03-<acceptance-date>/` under Horizon-lane ownership.
2. Copy `R03-CANDIDATE.md` verbatim as `R03-CANDIDATE.md` in that lane; record its SHA-256 in the lane's opening note (copy, never move — the pilot-lane original stays as the pre-evidence filing of record).
3. Index it in the Horizon program record as a candidate sibling of the reciprocal-learning R03 v2 (`reciprocal-learning-20261201/settlement/R03-EXPERIMENT.md`, `e517e750…`): one index line naming the candidate, its SPECIFIED grade, its SC-25-shadow standing, and its Annex A dependency — alongside, not replacing, the v2 descriptor-propagation candidate. Obligation C's corollary set gains the derived-grade premise class (scope records + rule versions) by reference to candidate §2, pending the §7 argument review.
4. Append pilot Annex A by reference (artifact path + SHA-256 + as-of) when W1 lands; never edit the filed candidate retroactively — post-annex corrections arrive as a new version naming this one by digest.

Until acceptance, the candidate lives only in the pilot lane and is cited as a pilot-lane candidate, not as a Horizon-program record.

## What it depends on

- **Pilot W1 live verdict (blocking for evidence, not for filing).** `w1-live/` was empty at compose time. The candidate is deliberately filed pre-evidence with criteria pre-registered (candidate §5) so the verdict cannot be fitted afterward. Annex A needs: live derived-view + digest + first-live timestamp, recorded→live per-possibility event record, coverage statement, stranger-recomputation verdict, DIFFER/REFUSE settlement records. A rollback-triggering W1 verdict withdraws the candidate's pilot basis in the same act.
- **R02.1 re-examination state (discharged at reference level; increment not entered).** Re-examination artifacts now exist in the R021 lane and ENTRY-CONDITIONS is final (verifier addendum TRUSTWORTHY WITH CORRECTIONS; completeness materiality REFINEMENT_TESTED only pending the Bend ninth-flag errata). This discharges the "R02.1 `E` unexamined" caveat at reference level. It does not enter the morning-World increment (ENTRY-CONDITIONS §4: ten conditions + Ricky's explicit approval, none claimed here), does not close SC-04, and does not lift SC-25 shadow-only standing. The candidate's gate section (§6) is written against exactly this state; if the increment is entered or SC-04 closes, that is a pilot early-review trigger and the candidate's port obligations re-base.
- **Pilot governance.** Conditional admission Q1–Q7, C→A→B sequence, rollback triggers, and sunset (ADMISSION-RECORD `37155f17…`) bound the evidence window. Change B (run reporting) stays gated on the live-read gate; the candidate's discriminating evidence (§5.1) accrues across the pilot window and is judged in the sunset review packet.
- **Parent texts governing.** R03 v2 owns descriptor selective propagation; R021-SPEC owns R02.1 semantics; SOC-1 v2 owns byte/window semantics. Conflicts are findings against this candidate, never silent amendments to parents.

## Exact next gate

**Gate R03-C1 — candidate acceptance review.** Entry requires all three, in order:

1. **Annex A filed** (W1 live evidence by reference, with stranger recomputation of selections and outcomes — candidate §5.1). No annex, no review: the candidate stays a pre-evidence filing.
2. **Criteria verdict recorded against §5 as written:** false stands (any 1 refutes as specified), selection completeness failures, false-suspension rate with denominators, fallback record, negative-control results. The verdict is recorded by a seat other than the candidate's author.
3. **Ricky's word** — accept into the Horizon program record (file per above), hold pending named evidence, or refuse with reasons recorded. Silence is a hold, never an acceptance.

Passing R03-C1 admits the candidate *as a candidate* into the R03 lane for proof-first formalization (candidate §6 obligation 3: Bend law for selection completeness with broken controls) and the non-implementer argument review (obligation 4). It does not enter the morning-World increment, discharge SC-04/SC-25, authorize canonical implementation over real records, or grant any consequential authority. Those gates remain exactly where ENTRY-CONDITIONS §4 and SC-25 put them.

**Immediate next action (no gate needed):** W1 files live results → pilot coordinator appends Annex A by reference → criteria verdict prepared for Ricky. Nothing in this handoff authorizes writing into the R021 lane, posting, filing on C6, or any outward action.
