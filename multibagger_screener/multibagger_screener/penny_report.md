# Penny / nano-cap screen — 2026-12-10 20:44

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 171 names that survived the hard tradability gates
(EQ series only · no GSM/ASM · band >= 10% · liquidity + circuit floors ·
listed >= 1 year). Rejects and their reasons: `penny_excluded.csv`.

Suggested exposure discipline: <= 5% of the book in
this class in total, <= 1% in any one name.

The **arm** column matters: PRICE means only that the share costs under
Rs100 — a Rs40 share of a Rs9,000 Cr bank is not a small company. MCAP is
the one that means genuinely small. Read the MCAP rows first.

## Top 20

| # | Symbol | Arm | Score | Cov | Stage | RS | Turnover | Cap | Archetype | Risk flags |
|--:|--------|-----|------:|----:|-------|---:|---------:|----:|-----------|-----------|
| 1 | **KESORAMIND** | PRICE+MCAP | 80 | 100% | CONFIRMED | 95 | Rs1.46 Cr | Rs378 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 2 | **ESAFSFB** | PRICE | 78 | 90% | WATCH | 94 | Rs4.38 Cr | — | Turnaround (margin-confirmed) | — |
| 3 | **MODIS** | MCAP | 76 | 100% | CONFIRMED | 86 | Rs2.06 Cr | Rs893 Cr | Hyper-growth + Momentum | — |
| 4 | **TIRUPATIFL** | PRICE | 75 | 90% | CONFIRMED | 99 | Rs3.33 Cr | — | Momentum | — |
| 5 | **PNBGILTS** | PRICE | 73 | 90% | WATCH | 67 | Rs4.44 Cr | — | Turnaround (margin-confirmed) | — |
| 6 | **SUBEXLTD** | PRICE | 72 | 100% | CONFIRMED | 99 | Rs11.07 Cr | Rs1174 Cr | Momentum | — |
| 7 | **BALAJITELE** | PRICE | 70 | 100% | WATCH | 69 | Rs1.24 Cr | Rs1197 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 8 | **NIVABUPA** | PRICE | 70 | 90% | ANTICIPATION | 58 | Rs4.00 Cr | — | — | — |
| 9 | **AARTISURF** | MCAP | 69 | 100% | CONFIRMED | 91 | Rs0.72 Cr | Rs454 Cr | Hyper-growth + Momentum | — |
| 10 | **CONFIPET** | PRICE | 68 | 100% | BROKEN | 83 | Rs9.76 Cr | Rs2261 Cr | Hyper-growth | — |
| 11 | **MOLDTECH** | PRICE+MCAP | 68 | 100% | WATCH | 86 | Rs0.71 Cr | Rs487 Cr | Hyper-growth + Deleveraging | — |
| 12 | **KAMDHENU** | PRICE | 68 | 100% | CONFIRMED | 92 | Rs2.64 Cr | Rs1074 Cr | Hyper-growth + Momentum | — |
| 13 | **MANALIPETC** | PRICE | 68 | 100% | BROKEN | 81 | Rs2.95 Cr | Rs1263 Cr | Hyper-growth | — |
| 14 | **TPLPLASTEH** | PRICE+MCAP | 66 | 100% | WATCH | 88 | Rs1.30 Cr | Rs610 Cr | Hyper-growth | — |
| 15 | **UNITEDPOLY** | PRICE | 66 | 100% | CONFIRMED | 94 | Rs1.02 Cr | Rs1227 Cr | Momentum | — |
| 16 | **ASAHISONG** | MCAP | 66 | 100% | WATCH | 92 | Rs0.51 Cr | Rs432 Cr | Deleveraging | — |
| 17 | **JAGRAN** | PRICE | 66 | 100% | ANTICIPATION | 73 | Rs2.09 Cr | Rs1385 Cr | Deleveraging | — |
| 18 | **HITECH** | PRICE | 65 | 100% | BROKEN | 48 | Rs3.92 Cr | Rs1688 Cr | Hyper-growth | — |
| 19 | **ANDHRSUGAR** | PRICE | 63 | 100% | BROKEN | 76 | Rs2.11 Cr | Rs1084 Cr | Deleveraging | — |
| 20 | **SUKHJITS** | MCAP | 62 | 100% | WATCH | 76 | Rs0.54 Cr | Rs537 Cr | — | — |

## Vetoed (53) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| VIDYAWIRES | share capital up 425% in 3 years — serial issuance dilutes every rupee of future earnings |
| SALSTEEL | share capital up 71% in 3 years — serial issuance dilutes every rupee of future earnings |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| VIKRAN | share capital up 7779% in 3 years — serial issuance dilutes every rupee of future earnings |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| GKENERGY | share capital up 4000% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
