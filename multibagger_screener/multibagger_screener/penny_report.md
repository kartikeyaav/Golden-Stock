# Penny / nano-cap screen — 2026-12-07 16:49

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 176 names that survived the hard tradability gates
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
| 1 | **KESORAMIND** | PRICE+MCAP | 81 | 100% | CONFIRMED | 95 | Rs1.46 Cr | Rs378 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 2 | **ESAFSFB** | PRICE | 78 | 90% | WATCH | 94 | Rs4.50 Cr | — | Turnaround (margin-confirmed) | — |
| 3 | **SYNCOMF** | PRICE | 76 | 100% | EXTENDED | 99 | Rs33.43 Cr | Rs2256 Cr | Deleveraging | — |
| 4 | **MODIS** | MCAP | 75 | 100% | CONFIRMED | 85 | Rs1.71 Cr | Rs893 Cr | Hyper-growth + Momentum | — |
| 5 | **TIRUPATIFL** | PRICE | 75 | 90% | CONFIRMED | 96 | Rs3.64 Cr | — | Momentum | — |
| 6 | **PNBGILTS** | PRICE | 72 | 90% | WATCH | 65 | Rs4.44 Cr | — | Turnaround (margin-confirmed) | — |
| 7 | **SUBEXLTD** | PRICE | 70 | 100% | CONFIRMED | 97 | Rs9.12 Cr | Rs1174 Cr | Momentum | — |
| 8 | **BALAJITELE** | PRICE | 70 | 100% | WATCH | 73 | Rs1.24 Cr | Rs1197 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 9 | **AARTISURF** | MCAP | 70 | 100% | CONFIRMED | 90 | Rs0.76 Cr | Rs454 Cr | Hyper-growth + Momentum | — |
| 10 | **MOLDTECH** | PRICE+MCAP | 69 | 100% | WATCH | 86 | Rs0.80 Cr | Rs487 Cr | Hyper-growth + Deleveraging | — |
| 11 | **NIVABUPA** | PRICE | 69 | 90% | ANTICIPATION | 59 | Rs4.00 Cr | — | — | — |
| 12 | **CONFIPET** | PRICE | 69 | 100% | BROKEN | 84 | Rs13.96 Cr | Rs2261 Cr | Hyper-growth | — |
| 13 | **ORIENTBELL** | MCAP | 68 | 100% | WATCH | 81 | Rs0.76 Cr | Rs537 Cr | Deleveraging | — |
| 14 | **ANDHRSUGAR** | PRICE | 68 | 100% | WATCH | 80 | Rs1.69 Cr | Rs1084 Cr | Deleveraging | — |
| 15 | **MANALIPETC** | PRICE | 68 | 100% | BROKEN | 78 | Rs4.40 Cr | Rs1263 Cr | Hyper-growth | — |
| 16 | **KAMDHENU** | PRICE | 68 | 100% | CONFIRMED | 93 | Rs2.66 Cr | Rs1074 Cr | Hyper-growth + Momentum | — |
| 17 | **TPLPLASTEH** | PRICE+MCAP | 65 | 100% | WATCH | 82 | Rs0.96 Cr | Rs610 Cr | Hyper-growth | — |
| 18 | **HITECH** | PRICE | 65 | 100% | BROKEN | 43 | Rs4.25 Cr | Rs1688 Cr | Hyper-growth | — |
| 19 | **ORICONENT** | PRICE+MCAP | 64 | 100% | WATCH | 72 | Rs2.74 Cr | Rs877 Cr | Hyper-growth + Deleveraging | — |
| 20 | **JAGRAN** | PRICE | 64 | 100% | ANTICIPATION | 55 | Rs1.72 Cr | Rs1385 Cr | Deleveraging | — |

## Vetoed (54) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SHALPAINTS | promoter pledge 70.5% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SALSTEEL | share capital up 71% in 3 years — serial issuance dilutes every rupee of future earnings |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| VIKRAN | share capital up 7779% in 3 years — serial issuance dilutes every rupee of future earnings |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| EXCELSOFT | share capital up 5650% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
