# Conservative execution blend: trade less, trust the reference book more

The head's hourly execution layer and joint book react to forecast noise with
small, frequent trades. This change makes the whole stack more conservative
without adding any new signal:

- `execution.js`: no-trade band `BAND` 1.4 -> 3.0 (in units of per-symbol cost),
  so weight changes smaller than three times their trading cost are skipped.
- `joint-book.js`: `REFERENCE` 55 -> 120, weighting the reference book's
  implied returns more heavily against the prefix forecast.
- `index.js`: `OUTER_HEAD_W` 0.3 -> 0.45 (more baseline, less challenger),
  `ANCHOR_W` 0.35 -> 0.5, `ANCHOR_MOM` 0.2 -> 0.08, `PRIM_MOM` 0.06 -> 0.15.
- `challenger.js`: `CHAL_GAMMA` 3.5 -> 4.4 (more risk-averse challenger QP).

Public-sample backtest (tools/backtest.mjs, 32 paths, in-sample):
candidate Sharpe 6.88 vs head 6.70, paired delta +0.180 (SE 0.099, rho 0.991),
delta at 2x costs +0.272, turnover 0.949x head, mean gross 0.561,
deterministic, floors pass, peek ic_hour 0.006.
Positive on both sample halves and on mirrored / time-shifted variants of the
samples (mean delta +0.12 over six transforms). Note the sample delta is below
the check margin (0.335 at head Sharpe 6.70); this is a robustness-first
change, not a claim of passing the hidden-path test.
