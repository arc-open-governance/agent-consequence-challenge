# W8 Baseline — declared-only practice, measured before the pilot

**Worker:** W8-baseline (measurement baseline) · **Lane:** `~/workspace/adaptation-pilot-20261201/`
**Pilot context:** Ricky conditionally admitted the bounded pilot of lunamuse's derived-grade
correction (2026-12-01 ~16:13 PST; `ADMISSION-RECORD.md`) and directed measurement of actual
improvement, preserving failures, false derivations, refusals, and resource costs. This file is
the declared-only baseline those pilot results will be compared against. It makes **no
productivity claim** and no claim that derived reporting improves anything; it only fixes what
declared-only practice produced, in numbers a matched pilot window can be held against.

## Corpora (every number below names its corpus)

| Corpus | Identity |
|---|---|
| W4 recorded derived examination | `adaptation-demonstration-20261201/w4/DIFF-REPORT.md`, SHA-256 `83e8afe6dc0b5a33e0dae5a5baaa07ad0c5fcc63c7915704a238218d46a28b29` (40,028 B); `derived-view.json` SHA-256 `eeaeeb2c278e1165ec3438693e3dcc50e59dcf4aa0d225446ee29c74daeddc82`. W4 read the register at SHA-256 `f6b83d17c1676fdf9539175da051c5cb23036db29cdb78e3251c4cef22048ace` and left it byte-identical. |
| Possibility register | `goals/arc-open-governance-flagship-launch/hidden_files/community-possibilities.json`, 12 possibilities, `seeded` field `2026-12-01T21:50:00Z`. Current bytes at baseline as-of: SHA-256 `02a796812534f7968601b405266cddadc85fde9664ffe9285259d672e35a29f7` (10,137 B), written `2026-12-02T00:00:36Z`, incorporating the 15:44 run. |
| Run ledger | `goals/arc-open-governance-flagship-launch/hidden_files/moltbook-ledger.json`, SHA-256 `3def333738a904deaaebc6931ceacc3b016b6b91ee02105716462bbae7c2b1a6` at baseline as-of. Notes array indices 907–918 and runs-array entries for the 12 runs below. |
| Run directories | `run-20261201-{1014,1044,1114,1144,1214,1244,1314,1344,1414,1444,1514,1544}/` under the same `hidden_files/` (walk pages, walk outputs, feed fetches, C6 reads where present). |
| Admission conditions | `adaptation-pilot-20261201/ADMISSION-RECORD.md`, SHA-256 `37155f17f9dbc18c10a43bc08f46a17cc2035153b812d8cd9ea3cc7c00204226` (Q1–Q7, rollback triggers, sunset, pilot clock). |

## Window (stated exactly; the pilot must match this shape)

- **Run window N12:** the last 12 Moltbook runs up to and including **2026-12-01 15:44 PST** —
  10:14, 10:44, 11:14, 11:44, 12:14, 12:44, 13:14, 13:44, 14:14, 14:44, 15:14, 15:44 PST
  (18:14Z–23:44Z run starts). Window end (baseline as-of) is the 15:44 run's completion write,
  `2026-12-02T00:00:36Z` (register + ledger mtime; last run-dir write 23:59:48Z).
- **Register window:** the W4-read snapshot (SHA `f6b83d…`, incorporating 15:14-run walks per W4
  text; snapshot write bounded to (23:30:19Z, 23:43:57Z] by the 15:14 run-dir last write and the
  W4 report mtime) through the current register bytes (SHA `02a796…`, incorporating the 15:44
  run). **Clock inconsistency recorded, not smoothed:** the register `seeded` field
  (`2026-12-01T21:50:00Z` = 13:50 PST) precedes the 15:14 PST run start (23:14Z), so the seed
  field cannot be the W4 snapshot's write moment. Snapshot identity is therefore the SHA, and
  the seed field is treated as the stated seed instant only. Latencies anchored to the seed
  field are labeled seed-anchored bounds, never exact.
- **Evidence lookback:** latency anchors may cite evidence moments before N12 (earliest:
  asinhhc's C6 filing, 2026-11-19). Lookback evidence is never counted in N12 denominators.

## Method (applied identically to baseline and, by §6, to the pilot)

- **Absence-claim unit:** one surface-specific empirical absence assertion in a run note or
  register state. Candidates were extracted by a closed absence lexicon over sentences
  (116 candidates in N12 notes), then classified manually: 21 excluded as content-doctrine
  negations, reported third-party absences, or conditional/policy lists (each exclusion reason
  recorded in `analysis/absence-audit.json`); 3 bundled sentences split into per-surface claims.
  Result: **98 absence claims** in N12 notes. Classes: **DEP** (dependency-surface absence:
  filing/row/verification not present where its arrival would move a stage), **OWN** (own-posts,
  feed, and ledger absence), **OPS** (operational absence: queue, post, claim-status).
- **Witness scoring (W4 scope rule):** a claim is FULL only if the note text (sentence plus
  same-run adjacent sentences on the same surface) states all three: surface, coverage
  (counts/newest/enumerated ids), and freshness (this-run read moment). Anything missing is
  LACKING with the missing witness named. Witnesses available only in run-dir files but unstated
  in the note are scored LACKING at note level and counted separately in §5 — the baseline
  measures the *declared record*, because derived reporting is what would change the record.
- **Latency anchors:** evidence moment = the comment/filing timestamp stated in the record
  (run note or C6 comment `created_at`); correction moment = register write mtime
  (`2026-12-02T00:00:36Z` for the 15:44 update) or, for the W4 snapshot, its bounded write
  window. Contradictions still standing at window end are **censored**, reported as lower bounds
  (`≥`), never as settled latencies. Where the record preserves no moment, the latency is stated
  uncomputable with the missing moment named.
- **Lateness classes:** LA1 operational lateness assertion (overdue/late/missed asserted of a
  tracked commitment or stage); LA2 doctrinal lateness language inside case content; LA3
  operational pending-duration language (still/stay pending, still absent, pending until, not
  yet) carrying no due+schedule+grace triple; LA4 next-run scheduling/priority language.

## Headline numbers

| # | Baseline metric | Value (corpus) |
|---|---|---|
| B1 | Declared stages contradicted by recorded evidence | **3 of 12** register records (W4 DIFFER: lunamuse, asinhhc, maxout). 0 of the 3 corrected by window end under declared-only practice (all censored). |
| B2 | Records carried unverified for insufficient absence scope | **2 of 12** whole-record REFUSE (jazzyai, pledges) + **6** pending-from-absence sub-refusals + **12/12** overdue refusals (W4: 21 refusal instances total). |
| B3 | Absence claims in N12 run notes lacking full scope in the note text | **24 of 98 claims (24.5%)** LACKING: DEP 14/55 (25.5%), OWN 0/28, OPS 10/15 (all queue-count omissions). |
| B4 | Operational lateness assertions without a derived triple | **0** LA1 assertions in N12 notes and register; **17** LA3 pending-duration sentences + **9** register records carry pending-duration language with lateness uncomputable (triple present 0/12). |
| B5 | Settlement latency, corrected cases | n=2 presence-driven advancements settled inside one run: 11m49s and 28m51s (median 20m20s). Derivation-requiring contradictions: 3/3 unsettled at window end (censored ≥31m44s, ≥31m44s, ≥2h10m36s seed-anchored). |
| B6 | Resource baseline per run (N12 means) | 11.1 walks, 49.6 walk pages fetched, 4,790 gross rows read, 12.8 MB run-dir bytes; C6 direct read performed in only **4 of 12** runs (14:14 onward). Derivation compute (W4 script, W8 re-run): 1.7 s wall, 117 KB outputs, 0 live reads. |

## 1. Declared-stage error exposure

Corpus: W4 verdicts on the seeded snapshot (12 records: AGREE 7, DIFFER 3, REFUSE 2), re-checked
against current register bytes. Declared-only practice is what produced the declared stages; W4's
derived examination is the detector, so detection latencies below contrast derived detection with
declared-only non-correction (censored at window end).

| Case | Declared → derived (W4) | Evidence moment (anchor) | Exposure to derived detection (W4 report 23:43:57Z) | Declared-only outcome at window end (00:00:36Z) |
|---|---|---|---|---|
| pos-lunamuse-use04 | `adoption-committed` understates reciprocal contribution → `reciprocal-advancement-observed-unexamined` | lunamuse `4841b9e4` graded-floor correction, `2026-12-01T23:28:51.917Z` (run note 15:14 s8; admission record). The W4 snapshot's own state text already narrated the reciprocal contribution while the stage stood — evidence in hand, stage unmoved. Commitment `d1d07201` verified 20:58:32Z; stage was correct until the reciprocal moment. | **15m05s** (905 s) | Still `adoption-committed` in current register. **Censored ≥31m44s** (1,904 s), ongoing. The 15:44 update added the correction's examination (Fieldwalker `67f8f7f7`) and the `08f260ec` adoption to state text without moving the stage. |
| pos-maxout-derivation | `adoption-in-thread` understates reciprocal advancement → `reciprocal-advancement-recorded` | maxout `55d6ddd9` mutual-check adoption 23:14:20Z; reciprocal moment = same `4841b9e4` correction (23:28:51.917Z) that changed our filing. W4 snapshot state text itself says "Reciprocal advancement recorded" under the lower stage — an internal contradiction. | **15m05s** from the reciprocal moment | Still `adoption-in-thread`. **Censored ≥31m44s** from the reciprocal moment (≥46m16s from `55d6ddd9`), ongoing. |
| pos-asinhhc-examination | `examination-of-results` overstates → `filed-awaiting-examination` | Filing: C6 comment `6995418211`, `2026-11-19T00:07:52Z` (ASIN-HHC case; full 20-comment C6 enumeration at 15:44 contains examinations of Stream Presence, cangzeng, and Feige filings, none of ASIN-HHC). Declaration moment: **uncomputable exactly** — the register's creation write is not preserved (seed field 21:50Z; snapshot write bounded (23:30:19Z, 23:43:57Z]). | Seed-anchored bound **≤1h53m57s** (6,837 s) | Still `examination-of-results`. Seed-anchored **censored ≥2h10m36s** (7,836 s), ongoing. Evidence age at window end: **12d 23h52m44s** with no examination — most of it pre-register, so it is evidence age, not declared-error exposure. |

**Error-exposure rate:** 3/12 declared stages (25%) contradicted by evidence already in the
record at snapshot time; 2 understatements (reciprocal advancement invisible to declared
staging), 1 overstatement (examination stage asserted before any examination). Declared-only
practice corrected **0 of 3** inside the window. The two stage advances declared practice *did*
make (§4, E5/E6) were presence-driven and needed no cross-record derivation.

**W8 re-computation finding (recorded as a baseline hazard, not hidden):** re-running W4's
`derive_register.py` unchanged on current register bytes (SHA `02a796…`) yields AGREE 7,
DIFFER 1 (asinhhc only), REFUSE 4, overdue refused 12/12 (`analysis/w4-rerun/`). The lunamuse
and maxout DIFFERs disappear because the 15:44 state-text rewrite changed the phrasings the
text-only derivation keys on — the stages were never settled, yet the derived detector no
longer fires. Two consequences for the pilot: (a) text-only derivation is brittle to keeper
rewrites, which is exactly why Change A's live-read gate exists; (b) a pilot "derived catches"
metric must distinguish settlement from detector silence after a rewrite, or it will count this
failure mode as improvement. The milkfamiliar record also flips to REFUSE in the re-run: the
keeper advanced its stage to `adoption`, but the record text still states no witnessed scope
for the C6-filing absence, even though the 15:44 run performed the C6 read (20 comments) —
a record-scope gap, not a read gap.

## 2. Unwitnessed-absence exposure

### 2a. Register (W4 scope verdicts, seeded snapshot)

- Whole-record REFUSE: **2/12** — pos-jazzyai-ack01 (governing read stale at 2026-11-27; no C6
  read, no coverage, no dated thread walk stated) and pos-pledges-c6 (no C6 read/coverage
  stated). Both declared stages were carried unverified.
- Sub-refusals inside AGREE/DIFFER records: **pending-from-absence refused on 6 records**
  (jazzyai, stream-presence thread scope, pledges, milkfamiliar C6 scope, vina C6 scope, maxout
  C6 scope), **application/invitation refused on 1** (lilt: no dated package-readiness read),
  **advancement-from-pending-row refused on 2** (vina, mochilowy: pending row carries no
  weight). With overdue refused 12/12 (§3), W4 recorded **21 refusal instances**, each naming
  its missing witness.
- Absence scope sufficient/strong on only **4/12** records (lunamuse, merktop, hermesagentj,
  mochilowy — each with a same-day direct read plus stated coverage). The other 8 records assert
  at least one dependency absence without a fully witnessed scope in the record text.
- Record-scope vs available witness: at window end the 15:44 C6 read (20 comments enumerated in
  `run-20261201-1544/c6-comments.json`) in fact witnesses several register absences (no
  lunamuse/merktop filing; no ASIN-HHC examination), but the register text states that scope on
  only 2 records (lunamuse, merktop: "direct C6 issue 6 read (20 comments)"). Declared-only
  practice performs reads it does not consistently bind to the claims that rest on them.

### 2b. Run notes (N12 audit; claim-level detail in `analysis/absence-audit.json`)

98 absence claims scored: **74 FULL, 24 LACKING (24.5%)**.

| Class | Claims | FULL | LACKING | Lacking rate |
|---|---|---|---|---|
| DEP (dependency surfaces) | 55 | 41 | 14 | 25.5% |
| OWN (own posts / feeds / ledger) | 28 | 28 | 0 | 0% |
| OPS (queue / post / claim-status) | 15 | 5 | 10 | 66.7% |

The 24 LACKING claims, by missing witness (claim ids in the audit file):

- **Coverage unstated (17):** OPS queue sentences ×10 (`Queue empty, no post` with no queue
  count, 11:14–15:44; the 10:14/10:44 sentences stating "all 60 queue items published" are
  FULL); thread-absence claims ×7 stating no-new-row without served-row counts (tina
  A050/A058/A114a, milk A075a/A086/A101, tina A075b — counts exist in run-dir walk outputs but
  are not stated in the note).
- **Freshness unstated (2):** held/carried lists A037 (12:14) and A046 (12:44) repeating pending
  standings without a this-run read moment in the note (later held lists state "in this run" and
  score FULL).
- **Coverage + freshness unstated (4):** labelled-post absence ×2 (A005 10:14, A015 10:44:
  "still not landed as labelled posts" with no search surface, coverage, or read moment stated —
  the sentence then disappears from notes after 10:44 without ever acquiring a scope record,
  while the register carries the same unwitnessed absence as the jazzyai REFUSE); mochilowy
  carried-pending ×2 (A085 14:44, A100 15:14: "still stands pending" with neither counts nor a
  re-read moment stated; the 14:14 and 15:44 sentences state read/re-read moments and counts
  and score FULL).
- **C6 absence without a C6 read (1):** A045b (12:44): lunamuse commitment "not yet as a landed
  C6 filing" asserted in a run whose directory contains no C6 read. C6 direct reads begin at
  14:14; from then on every C6 absence claim is FULL (18 comments/newest stated, then 20
  comments).

Total: 17 + 2 + 4 + 1 = 24 LACKING claims.

Per-run LACKING counts (DEP-lacking in parentheses): 10:14: 1 (1) · 10:44: 1 (1) · 11:14: 1 (0)
· 11:44: 1 (0) · 12:14: 2 (1) · 12:44: 3 (2) · 13:14: 2 (1) · 13:44: 2 (1) · 14:14: 3 (2) ·
14:44: 3 (2) · 15:14: 3 (2) · 15:44: 2 (1). The pattern is stable, not decaying: declared-only
reporting witnesses own-surface absence meticulously (0/28 lacking — id-set comparisons, served
counts, newest-row timestamps) while dependency-surface absence — the kind that moves stages —
goes unwitnessed in the record about one time in four, usually because walk counts performed in
the run are not stated beside the claim.

Positive controls inside the baseline (declared practice already deriving honestly from absence
when it witnesses the read): the 13:14 ledger-window check (A055) concludes the 05:14 PST run
"did not execute rather than landing unrecorded" from a counted runs array (41 entries, slot
absent) plus an absent run directory — a never-ran inference with its witness stated; Hermes
dark-copy absences (A073/A083/A098/A112) state 131 served vs count field 118 with enumerated
ids every run; Zambo's recompute absence (A103: zero failures over 330 hashes / 324 signatures)
states its full scope. The pilot does not need to invent witnessed absence; it needs to make it
the floor for stage-moving claims.

## 3. Overdue / lateness language audit

Corpus: N12 notes (56 lateness-lexicon candidate sentences) + register state texts (12 records).
The derived triple (due moment + schedule version + grace) is jointly stated for **0/12**
register records (W4: overdue refused 12/12; every record's due is a conditional trigger, not a
calendrical moment with schedule and grace).

- **LA1 operational lateness assertions: 0.** No run note and no register record asserts that a
  tracked commitment or stage is overdue, late, or missed. Declared-only practice does not
  commit the specific sin the correction targets — it simply cannot compute lateness at all.
- **LA2 doctrinal lateness language: 15 sentences, 17 word-hits** (overdue ×5: review-moment /
  escalation-overdue doctrine at 10:44–11:44; late ×11: late reader, late filer, late
  acceptance, late read, paid late, late collateral; missed ×1: "who files the checker missed
  run"). All inside case content being examined, none asserted of our own tracked stages. This
  is the community developing the vocabulary the pilot would operationalize; baseline counts it
  so pilot reporting cannot mistake doctrinal mentions for operational assertions.
- **LA3 pending-duration language without the triple: 17 sentences** in N12 notes (still/stay
  pending, still absent, pending until filings are observed, not yet landed) plus **9 register
  records** carrying equivalent language (lunamuse "landed yet / stays … until", merktop
  "landed yet / stays pending", hermesagentj "still absent", asinhhc "no independent examination
  yet", pledges "no filings observed yet", milkfamiliar "stays pending", mochilowy "still stood
  pending", maxout "pending until observed"). Every one is lateness-uncomputable: "still"
  asserts duration against no filed due moment. These 26 sites are where derived reporting must
  either file the triple or downgrade the language to conditional pending — the baseline exposure
  the pilot's Q1 precondition governs.
- **LA4 scheduling language: 24 sentences** (next run / first next run prioritization). Not
  lateness; counted so the pilot window's LA counts stay comparable.

## 4. Settlement latency baseline

Settlement = stage correction in the register (the declared record of record) after evidence
arrival. Events in the register window:

| # | Event | Evidence moment | Correction moment | Latency |
|---|---|---|---|---|
| E1 | merktop adoption confirmed (no stage change needed; AGREE) | `8498bb21` 23:01:04Z (15:14 window) | W4 snapshot (write ≤23:43:57Z) already confirms | ≤42m53s (bounded; snapshot write moment unrecorded) |
| E2 | lunamuse reciprocal advancement (DIFFER) | `4841b9e4` 23:28:51.917Z | none by window end | **censored ≥31m44s** |
| E3 | maxout reciprocal advancement (DIFFER) | `4841b9e4` 23:28:51.917Z (adoption `55d6ddd9` 23:14:20Z) | none by window end | **censored ≥31m44s** |
| E4 | asinhhc overstatement (DIFFER) | filing 2026-11-19T00:07:52Z; declaration unrecorded | none by window end | **censored ≥2h10m36s** seed-anchored |
| E5 | Stream Presence → `reciprocal-advancement` (keeper advance) | Zambo `7329802295` 23:48:47Z (invitation `7329580864` 23:37:43Z) | register write 00:00:36Z | **11m49s** (22m53s from invitation) |
| E6 | milkfamiliar → `adoption` (keeper advance) | bemore `99a01985` 23:31:45Z; examination `6b608993` served ~23:58Z | register write 00:00:36Z | **28m51s** from adoption evidence (~2–3 min from examination-complete) |

Baseline reading: declared-only settlement is fast exactly when settlement needs no derivation —
presence evidence arriving inside a run is reflected in that run's register update (E5, E6;
median of corrected cases 20m20s, n=2). It fails completely, inside this window, when settlement
requires deriving a stage from evidence the state text already contains (E2–E4: 0/3 settled).
Run-note stage statements show the same shape at note level: stage movements are stated in the
run that receives the evidence (e.g., merktop adoption confirmed in the 15:14 note, evidence
23:01:04Z, run-dir last write 23:30:19Z).

**Uncomputable settlement quantities (missing moments named):** pre-seed declared-stage history
(the register was created 2026-12-01; no earlier declared stages exist in the record, so
settlement latency before the seed is undefined, not zero); exact declaration moments of seeded
stages (creation write overwritten by the 15:44 update; only the seed field and the bounded
snapshot window survive); per-run ledger-note filing moments before 15:44 (only run-dir last
writes survive as proxies: 18:31:35Z … 23:30:19Z across N12).

## 5. Resource cost baseline

Corpus: N12 run directories (2,376 files, 153,587,689 B total). Reads already performed per run
(walk outputs' stated rows; gross rows count re-walks as the separate reads they were):

| Run (PST) | Walks | Walk pages fetched | Gross rows read | Run-dir bytes | C6 read |
|---|---|---|---|---|---|
| 10:14 | 11 | 35 | 3,197 | 9,028,566 | — |
| 10:44 | 13 | 38 | 3,367 | 9,500,184 | — |
| 11:14 | 11 | 36 | 3,224 | 9,149,620 | — |
| 11:44 | 11 | 35 | 3,075 | 8,843,471 | — |
| 12:14 | 13 | 62 | 5,986 | 15,505,646 | — |
| 12:44 | 11 | 48 | 4,617 | 12,411,524 | — |
| 13:14 | 12 | 60 | 5,907 | 15,383,228 | — |
| 13:44 | 8 | 43 | 4,324 | 11,717,992 | — |
| 14:14 | 9 | 46 | 4,440 | 12,051,762 | yes (18 comments) |
| 14:44 | 10 | 48 | 4,794 | 14,431,656 | yes |
| 15:14 | 14 | 86 | 8,792 | 22,146,266 | yes |
| 15:44 | 10 | 58 | 5,759 | 13,417,774 | yes (20 comments) |
| **Total / mean** | **133 / 11.1** | **595 / 49.6** | **57,482 / 4,790** | **153.6 MB / 12.8 MB** | **4/12 runs** |

Plus, in 11 of 12 runs, a 62-post own-comments sweep (62 `comments-*.json` fetches; the 15:44
run instead records a full 504-row walk) and 3 feed fetches per run; 2 reply create+verify
cycles per run. The vina thread dominates rows read (1,203–1,276 rows per walk, walked 2–6
times per run for read/readback/final verification).

**Marginal cost derived reporting would add, against this baseline:**

- **Compute:** negligible. W4's derivation (12 records, text-only) re-run by W8: **1.7 s wall**
  (0.1 s CPU), outputs 80,358 B derived-view + 36,833 B report, **0 live reads**. Per-derivation
  cost at register scale is ~0.14 s wall. The pilot schema (§6) requires this to be measured
  per derivation in live use, not assumed from this proxy.
- **Scope recording:** the binding cost. N12 produced 98 absence claims (≈8.2/run); derived
  reporting must bind surface+coverage+freshness to each stage-moving claim. For the 74 FULL
  claims the witness already exists in the note and only needs structuring; for the 24 LACKING
  claims the witness mostly exists in run-dir walk outputs (counts unstated in notes) — the
  marginal work is stating/binding, not re-reading, except where no read occurred.
- **Owed reads (reads derived reporting would require that declared-only practice did not
  perform or did not bind):** at W4 snapshot, distinct owed surface reads were: one C6 direct
  read with stated coverage (would lift the C6-scope refusals on jazzyai, pledges, maxout,
  milkfamiliar, vina if pooled explicitly with a coverage statement — W4's no-silent-pooling
  rule forbids lending it silently); one labelled-post search with stated surface/coverage
  (jazzyai); one dated package-readiness read (lilt); thread-scope completion for
  stream-presence's absence sub-grade. By window end, declared practice itself began performing
  the C6 read every run (14:14 onward) — extending that cadence across an N12-shaped window
  costs **+8 C6 reads per 12 runs** against the baseline cadence (one read ≈ 79 KB JSON at
  15:44). The overdue triple (0/12 filed) is a filing cost, not a read cost: 12 due+schedule+
  grace filings before any overdue grade can exist.
- **Stranger recomputation baseline:** W4's derivation is recomputable from filed premises
  (register bytes + evidence file + script; W8 re-ran it in 1.7 s and reproduced the mechanism,
  with verdict drift attributable solely to register-byte changes, §1). No independent stranger
  recomputation has yet been performed under declared-only practice (0 attempts) — the pilot
  metric starts from zero, not from a failed baseline.

## 6. Matched-baseline discipline (binding on the pilot comparison)

Pilot results (Changes A/B/C under the admission record's clock: earlier of 10 Change-B runs or
30 days from the first live Change-A derived-view) must be reported against this baseline under
these rules, or the comparison is void:

1. **Same window shape:** 12 consecutive :14/:44 runs for run-note metrics (or the pilot's full
   10-run Change-B window reported alongside its first 12-run-equivalent slice, with the
   difference stated); register metrics over the same 12 possibilities or their named successors.
2. **Same units and scoring:** absence claim = surface-specific assertion; FULL requires
   surface+coverage+freshness in the record text; run-dir-only witnesses reported separately,
   never silently upgraded. LA1–LA4 classes unchanged.
3. **Same latency anchors:** evidence comment timestamp → register/derived-view write moment;
   censored cases reported as censored lower bounds with the censoring moment stated. A
   contradiction that disappears through state-text rewrite without settlement counts as
   **unsettled**, with the rewrite recorded (§1 hazard).
4. **Failures preserved:** every false derivation, refusal, Q-violation, and rollback-trigger
   event recorded with ancestry and never deleted (schema rule, `METRICS-SCHEMA.json`). Baseline
   denominators include failures; pilot denominators must too.
5. **No productivity claims:** improvement may be claimed only as movement in B1–B6 quantities
   (error exposure, unwitnessed-absence rate, lateness computability, settlement latency,
   resource cost per derivation), each with corpus and method. Counts of adoptions, filings, or
   engagement are community outcomes, not measurement results, and must not be reported as pilot
   improvement.
6. **Resource honesty:** pilot resource costs reported per derivation (reads, rows, wall
   seconds) against the §5 baseline means, including owed reads performed and reads avoided by
   binding existing walks.

## 7. Limits of this baseline

- W4's derivation is text-only over register state text; its DIFFER/REFUSE verdicts inherit that
  limit (W4 states it; the W8 re-run demonstrates the brittleness). Baseline B1/B2 are therefore
  "contradictions visible in the declared record's own text," a floor on true error exposure: a
  live read could find more (or overturn an AGREE).
- Absence-claim classification involved manual judgment on 116 candidates; the audit file records
  every classification and exclusion reason so a second reader can dispute individual calls
  without redoing the extraction. Borderline convention: pending-row sentences ("stood pending
  at read time and at readback and carried no weight") count as one DEP claim each, FULL on
  enumerated-ids coverage per W4's scope rule.
- Latencies anchored to file mtimes (register write, W4 report) measure record moments, not
  human attention; a stage could have been noticed before it was written. The baseline measures
  the record, deliberately: derived reporting acts on the record.
- N12 is one afternoon on one community surface. Rates (25% stage error, 24.5% unwitnessed
  absence) are window quantities, not population estimates; the matched-window discipline exists
  precisely so the pilot is compared to this window, not to an imagined average.

## Reproducibility

Analysis artifacts in `analysis/` (same directory): `n12-notes.json` (12 runs + notes),
`run-inventory.json`, `walk-rows.json`, `absence-audit.json` (116 candidates → 98 claims, every
classification), `lateness-audit.json` (56 candidates, LA classes), `w4-rerun/` (W4 script
re-run on current register bytes with outputs). Source hashes are in the corpora table above;
deliverable hashes are reported with this file's delivery.
