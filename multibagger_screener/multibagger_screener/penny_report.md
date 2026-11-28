# Penny / nano-cap screen — 2026-11-28 14:02

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 173 names that survived the hard tradability gates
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
| 1 | **KESORAMIND** | PRICE+MCAP | 80 | 100% | CONFIRMED | 98 | Rs1.60 Cr | Rs446 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 2 | **DBOL** | MCAP | 78 | 100% | CONFIRMED | 98 | Rs2.82 Cr | Rs936 Cr | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 3 | **MODIS** | MCAP | 75 | 100% | YOUNG | 88 | Rs2.23 Cr | Rs903 Cr | Hyper-growth | — |
| 4 | **SYNCOMF** | PRICE | 73 | 100% | CONFIRMED | 94 | Rs19.58 Cr | Rs2256 Cr | Deleveraging + Momentum | — |
| 5 | **KAMDHENU** | PRICE | 72 | 100% | CONFIRMED | 94 | Rs2.80 Cr | Rs1058 Cr | Hyper-growth + Momentum | — |
| 6 | **MOLDTECH** | PRICE+MCAP | 72 | 100% | WATCH | 90 | Rs1.10 Cr | Rs512 Cr | Hyper-growth + Deleveraging | — |
| 7 | **SEJALLTD** | MCAP | 72 | 100% | CONFIRMED | 81 | Rs3.22 Cr | Rs989 Cr | Hyper-growth + Momentum | — |
| 8 | **CONFIPET** | PRICE | 72 | 100% | BROKEN | 92 | Rs14.03 Cr | Rs2205 Cr | Hyper-growth | — |
| 9 | **TIRUPATIFL** | PRICE | 72 | 90% | CONFIRMED | 99 | Rs4.40 Cr | — | Momentum | — |
| 10 | **MANALIPETC** | PRICE | 71 | 100% | WATCH | 82 | Rs5.39 Cr | Rs1300 Cr | Hyper-growth | — |
| 11 | **PNBGILTS** | PRICE | 71 | 90% | WATCH | 73 | Rs4.23 Cr | — | Turnaround (margin-confirmed) | — |
| 12 | **NIVABUPA** | PRICE | 71 | 90% | ANTICIPATION | 65 | Rs6.47 Cr | — | — | — |
| 13 | **SUBEXLTD** | PRICE+MCAP | 71 | 100% | CONFIRMED | 96 | Rs7.88 Cr | Rs900 Cr | Momentum | — |
| 14 | **HITECH** | PRICE | 69 | 100% | WATCH | 47 | Rs4.57 Cr | Rs1525 Cr | Hyper-growth | — |
| 15 | **EMKAY** | MCAP | 67 | 100% | WATCH | 77 | Rs1.16 Cr | Rs712 Cr | Hyper-growth | — |
| 16 | **AARTISURF** | MCAP | 67 | 100% | CONFIRMED | 91 | Rs0.76 Cr | Rs456 Cr | Hyper-growth + Momentum | 1 |
| 17 | **ARFIN** | PRICE | 67 | 100% | WATCH | 87 | Rs13.96 Cr | Rs1557 Cr | Hyper-growth | — |
| 18 | **UNITEDPOLY** | PRICE | 66 | 100% | CONFIRMED | 95 | Rs1.17 Cr | Rs1222 Cr | Momentum | — |
| 19 | **ORIENTBELL** | MCAP | 66 | 100% | BROKEN | 81 | Rs0.79 Cr | Rs584 Cr | Deleveraging | — |
| 20 | **JAGRAN** | PRICE | 65 | 100% | ANTICIPATION | 72 | Rs1.42 Cr | Rs1407 Cr | Deleveraging | — |

## Vetoed (53) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SHALPAINTS | promoter pledge 70.5% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| VIKRAN | share capital up 7779% in 3 years — serial issuance dilutes every rupee of future earnings |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| REGAAL | share capital up 420% in 3 years — serial issuance dilutes every rupee of future earnings |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| NITCO | promoter pledge 53.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 251% in 3 years — serial issuance di |
| ADVANCE | share capital up 1025% in 3 years — serial issuance dilutes every rupee of future earnings |
| EXCELSOFT | share capital up 5650% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
