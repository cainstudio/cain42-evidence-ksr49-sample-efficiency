# KSR-49 — Stochastic regimes: level advantage survives, slope compounding does not

**Status: AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

## Design

Six regimes, hidden Markov transitions (stay p=0.70, else switch uniformly),
24 blocks × 120 missions, 8 salts. CHAIN probes a signature and reuses an archived
table; RESET relearns every block; FIXED never adapts.

## Result

| Arm | Regret, first half | Regret, second half | Known rate (last) | Recovery speed (last) |
|---|---:|---:|---:|---:|
| CHAIN | 8.633 | **7.219** | 0.88 | 8.9 |
| RESET | 12.234 | 11.989 | 0 | 12.2 |
| FIXED | 55.494 | 51.588 | 0 | 75 |

### Paired tests (8 salts)

| Contrast | Mean diff | 95% CI | p | Status |
|---|---:|---|---:|---|
| Second-half regret, CHAIN − RESET | **−4.77** | [−8.61, −0.93] | **0.0218** | CONFIRMED |
| Improvement (first→second half), CHAIN − RESET | +1.17 | [−1.74, +4.08] | 0.374 | NOT SIGNIFICANT |
| Per-salt regret-slope difference | −0.012 | [−0.231, +0.207] | 0.899 | NOT SIGNIFICANT |

## Reading

- The archive gives a **persistent level advantage** under stochastic recurrence:
  CHAIN's second-half regret is 4.77 lower than RESET (p=0.022).
- The **within-run improvement** (the compounding slope) is **not decision-grade**
  under stochastic transitions (p=0.374), unlike the deterministic cycle in
  KSR-46/KSR-48B where the slope difference was significant (p=0.0067).
- So stochastic recurrence weakens #2 from "adaptation speed compounds" to
  "inherited regime memory lowers regret." That is a real but weaker claim.

## Status of criterion #2

| Recurrence type | Result |
|---|---|
| Deterministic cycle (KSR-46, KSR-48B) | adaptation-speed compounding, decision-grade |
| Stochastic HMM (KSR-49) | level advantage, decision-grade; slope not decision-grade |

The deterministic schedule was part of what made the slope compounding measurable.
A stronger stochastic claim needs either more independent blocks/salts or a
transition-learning mechanism (predict the next regime), not just an archive lookup.

## What remains

1. **Open-ended generative space** — synthesize operators/programs and compare at
   equal synthesis depth. Not met.
2. **Sample efficiency at matched compute** — identify the mechanism from fewer
   observations than any fixed policy at the same budget. Not met.
3. **Transition learning** — for stochastic recurrence, learn the transition matrix
   and pre-warm the next regime; test whether that restores a decision-grade slope.

## Artifacts

- `artifacts/ksr49/KSR49_STOCHASTIC.json`
- `artifacts/ksr49/KSR49_PAIRED.json`
- `scripts/ksr49/stochastic_regimes.py`
- `artifacts/ksr46/` (15/15 verifier; deterministic schedule)
