# Worked example — DealRadar (fictional)

A fully synthetic product, used to show what the gates produce. No real product or data.

> **DealRadar** — an internal tool that scrapes startup funding rounds from many sources, scores them, and lists them. A collector pulls 12 sources; a parser extracts company / amount / round / date; a scorer ranks by importance; a web dashboard shows a table with "watch / pass" buttons per row; auto-refreshes 4×/day. The user is an investment analyst who opens it to avoid missing good deals.

Below is a single representative round. A real run loops across personas until convergence.

## R1 — power regular · desktop · routine · "don't miss anything"

### G1 SEED spec
- **Who:** 2nd-year analyst, opens DealRadar first thing every morning.
- **Intent:** "When overnight rounds pile up, I want to quickly filter the ones that fit our thesis and mark them, so I can build the team's candidate pool without missing a good deal."

### G2 First-person walk (action order)
| Step | Expectation | Reality | Basis |
|---|---|---|---|
| Morning entry | New-since-yesterday is separated from what I already saw | Just a score-sorted table | [inferred] no delta/new marker in spec |
| Scan top 10 | I see *why* the score is high and which source it came from | 4 columns: company/amount/round/date | [inferred] no score breakdown or source link |
| Click "watch" | It flows into CRM / Slack / a memo | Button toggles, nothing after | [inferred] no post-action workflow specified |
| Same company again | Grouped as "already seen" | Parsing variants → several rows | [inferred] 12 sources, parser only; no dedupe |
| Hand to a partner | Share the watch list | Stays on my screen only | [inferred] no team view / export |
| Afternoon revisit | Things I passed that the score has since raised | Re-scroll the whole list | [inferred] no change/re-surface signal |

### G3 Three findings
- **Intent gap:** the builder sees a *pipeline* (12 sources → parse → score → table → watch/pass) completed; the user lives a *loop of building a no-miss, team-agreed candidate pool.*
- **Tacit assumptions:**
  - The score matches our investment thesis → violated: the top scan fills with off-thesis deals.
  - Duplicates across 12 sources merge themselves → violated: same company, multiple rows.
  - Watch/pass is a private memo → violated: team sharing breaks.
  - 4×/day refresh is enough → violated: competitive deadlines and same-day news arrive late on pull alone.
- **Missing screens/features (per step):** new/changed view; score+source detail; post-watch action/destination; entity dedupe; team watch list; score-change alert.

### G4 Gap table
| Gap | Type | Layer | Severity | Basis |
|---|---|---|---|---|
| No new/changed separation | hidden-state | frontend | S2 | [inferred] re-scan cost |
| No score/source rationale | broken-trust | data·frontend | S2 | [inferred] decision trust |
| Dead-end after "watch" | dead-end | wiring | S1 | [inferred] workflow severed |
| No entity dedupe | noise | data | S2 | [inferred] 12-source overlap |

**Self-checks:** passed — framed in user vocabulary, anchored to this product's intent, walked failure/empty/revisit, axes still open.

## What later rounds add (sketch)

- **R2 first-timer · skeptical** → "what even is this score" → onboarding / score explainability absent.
- **R3 returning-after-failure** → "I misclicked pass and the deal vanished" → no undo / no "passed" recovery.
- **R4 skeptical · data dive** → "is this amount a parser error" → no source link / no per-deal permalink to verify.

Each persona surfaces gaps the previous lens could not. The loop continues until two different consecutive lenses yield zero new gaps.

## The keystone

The builder's whole frame was "collect and rank everything." The user's intent is "make sure I actually *act* on the good ones in time." You can have perfect collection coverage and still make the user miss a deal, because the gap isn't collection — it's the back half (surfacing, trust, re-surfacing, decision) between "collected" and "attended." A pure-coverage view never sees that. The first-person walk does.
