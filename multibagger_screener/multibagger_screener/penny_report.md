# Penny / nano-cap screen — 2026-12-04 14:04

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 168 names that survived the hard tradability gates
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
| 1 | **KESORAMIND** | PRICE+MCAP | 79 | 100% | CONFIRMED | 95 | Rs1.40 Cr | Rs378 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 2 | **MODIS** | MCAP | 78 | 100% | CONFIRMED | 86 | Rs1.71 Cr | Rs893 Cr | Hyper-growth + Momentum | — |
| 3 | **SYNCOMF** | PRICE | 76 | 100% | EXTENDED | 99 | Rs28.05 Cr | Rs2256 Cr | Deleveraging | — |
| 4 | **TIRUPATIFL** | PRICE | 72 | 90% | CONFIRMED | 97 | Rs3.12 Cr | — | Momentum | — |
| 5 | **BALAJITELE** | PRICE | 71 | 100% | WATCH | 71 | Rs1.25 Cr | Rs1197 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 6 | **KAMDHENU** | PRICE | 71 | 100% | CONFIRMED | 95 | Rs2.66 Cr | Rs1058 Cr | Hyper-growth + Momentum | — |
| 7 | **SUBEXLTD** | PRICE | 71 | 100% | CONFIRMED | 98 | Rs11.07 Cr | Rs1174 Cr | Momentum | — |
| 8 | **MOLDTECH** | PRICE+MCAP | 70 | 100% | WATCH | 88 | Rs0.82 Cr | Rs487 Cr | Hyper-growth + Deleveraging | — |
| 9 | **NIVABUPA** | PRICE | 69 | 90% | ANTICIPATION | 60 | Rs4.00 Cr | — | — | — |
| 10 | **CONFIPET** | PRICE | 69 | 100% | BROKEN | 86 | Rs14.03 Cr | Rs2261 Cr | Hyper-growth | — |
| 11 | **MANALIPETC** | PRICE | 69 | 100% | BROKEN | 76 | Rs4.51 Cr | Rs1263 Cr | Hyper-growth | — |
| 12 | **ORIENTBELL** | MCAP | 69 | 100% | WATCH | 81 | Rs0.76 Cr | Rs537 Cr | Deleveraging | — |
| 13 | **PNBGILTS** | PRICE | 68 | 90% | BROKEN | 64 | Rs4.21 Cr | — | Turnaround (margin-confirmed) | — |
| 14 | **AARTISURF** | MCAP | 67 | 100% | CONFIRMED | 90 | Rs0.75 Cr | Rs456 Cr | Hyper-growth + Momentum | 1 |
| 15 | **HITECH** | PRICE | 66 | 100% | BROKEN | 51 | Rs4.34 Cr | Rs1688 Cr | Hyper-growth | — |
| 16 | **ANDHRSUGAR** | PRICE | 66 | 100% | BROKEN | 77 | Rs1.68 Cr | Rs1084 Cr | Deleveraging | — |
| 17 | **TPLPLASTEH** | PRICE+MCAP | 66 | 100% | WATCH | 83 | Rs0.96 Cr | Rs610 Cr | Hyper-growth | — |
| 18 | **JAGRAN** | PRICE | 64 | 100% | ANTICIPATION | 58 | Rs1.52 Cr | Rs1385 Cr | Deleveraging | — |
| 19 | **UNITEDPOLY** | PRICE | 64 | 100% | CONFIRMED | 94 | Rs1.06 Cr | Rs1227 Cr | Momentum | — |
| 20 | **MOL** | PRICE | 64 | 100% | WATCH | 72 | Rs1.73 Cr | Rs1329 Cr | — | — |

## Vetoed (50) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SHALPAINTS | promoter pledge 70.5% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| VIKRAN | share capital up 7779% in 3 years — serial issuance dilutes every rupee of future earnings |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| REGAAL | share capital up 420% in 3 years — serial issuance dilutes every rupee of future earnings |
| EXCELSOFT | share capital up 5650% in 3 years — serial issuance dilutes every rupee of future earnings |
| GKENERGY | share capital up 4000% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
