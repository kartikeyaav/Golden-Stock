# Penny / nano-cap screen — 2026-12-01 23:53

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 170 names that survived the hard tradability gates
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
| 1 | **KESORAMIND** | PRICE+MCAP | 80 | 100% | CONFIRMED | 96 | Rs1.48 Cr | Rs378 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 2 | **MODIS** | MCAP | 75 | 100% | YOUNG | 91 | Rs2.07 Cr | Rs893 Cr | Hyper-growth | — |
| 3 | **SYNCOMF** | PRICE | 73 | 100% | CONFIRMED | 96 | Rs19.58 Cr | Rs2256 Cr | Deleveraging + Momentum | — |
| 4 | **KAMDHENU** | PRICE | 72 | 100% | CONFIRMED | 93 | Rs2.80 Cr | Rs1058 Cr | Hyper-growth + Momentum | — |
| 5 | **CONFIPET** | PRICE | 71 | 100% | BROKEN | 92 | Rs14.03 Cr | Rs2261 Cr | Hyper-growth | — |
| 6 | **TIRUPATIFL** | PRICE | 71 | 90% | CONFIRMED | 99 | Rs4.21 Cr | — | Momentum | — |
| 7 | **MANALIPETC** | PRICE | 71 | 100% | WATCH | 82 | Rs5.25 Cr | Rs1263 Cr | Hyper-growth | — |
| 8 | **ARFIN** | PRICE | 71 | 100% | CONFIRMED | 88 | Rs13.96 Cr | Rs1557 Cr | Hyper-growth + Momentum | — |
| 9 | **NIVABUPA** | PRICE | 71 | 90% | ANTICIPATION | 62 | Rs5.09 Cr | — | — | — |
| 10 | **SUBEXLTD** | PRICE | 71 | 100% | CONFIRMED | 98 | Rs7.88 Cr | Rs1174 Cr | Momentum | — |
| 11 | **MOLDTECH** | PRICE+MCAP | 70 | 100% | WATCH | 89 | Rs0.84 Cr | Rs512 Cr | Hyper-growth + Deleveraging | — |
| 12 | **HITECH** | PRICE | 69 | 100% | WATCH | 51 | Rs4.57 Cr | Rs1688 Cr | Hyper-growth | — |
| 13 | **PNBGILTS** | PRICE | 69 | 90% | BROKEN | 74 | Rs4.23 Cr | — | Turnaround (margin-confirmed) | — |
| 14 | **ORIENTBELL** | MCAP | 69 | 100% | WATCH | 80 | Rs0.76 Cr | Rs537 Cr | Deleveraging | — |
| 15 | **AARTISURF** | MCAP | 67 | 100% | CONFIRMED | 90 | Rs0.76 Cr | Rs456 Cr | Hyper-growth + Momentum | 1 |
| 16 | **UNITEDPOLY** | PRICE | 66 | 100% | CONFIRMED | 95 | Rs1.17 Cr | Rs1227 Cr | Momentum | — |
| 17 | **EMKAY** | MCAP | 66 | 100% | WATCH | 76 | Rs1.16 Cr | Rs725 Cr | Hyper-growth | — |
| 18 | **JAGRAN** | PRICE | 64 | 100% | ANTICIPATION | 63 | Rs1.42 Cr | Rs1385 Cr | Deleveraging | — |
| 19 | **PARACABLES** | PRICE | 64 | 100% | BROKEN | 82 | Rs13.86 Cr | Rs1991 Cr | — | 1 |
| 20 | **JTLIND** | PRICE | 63 | 100% | BROKEN | 77 | Rs13.34 Cr | Rs2801 Cr | Hyper-growth | — |

## Vetoed (51) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SHALPAINTS | promoter pledge 70.5% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| VIKRAN | share capital up 7779% in 3 years — serial issuance dilutes every rupee of future earnings |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| REGAAL | share capital up 420% in 3 years — serial issuance dilutes every rupee of future earnings |
| NITCO | promoter pledge 53.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 251% in 3 years — serial issuance di |
| ADVANCE | share capital up 1025% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
