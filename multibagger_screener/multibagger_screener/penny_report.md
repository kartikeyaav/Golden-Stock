# Penny / nano-cap screen — 2026-12-25 12:03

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
| 1 | **MODIS** | MCAP | 78 | 100% | CONFIRMED | 95 | Rs1.85 Cr | Rs850 Cr | Hyper-growth + Momentum | — |
| 2 | **PNBGILTS** | PRICE | 75 | 90% | WATCH | 76 | Rs6.16 Cr | — | Turnaround (margin-confirmed) | — |
| 3 | **ESAFSFB** | PRICE | 75 | 90% | BROKEN | 90 | Rs2.56 Cr | — | Turnaround (margin-confirmed) | — |
| 4 | **SUBEXLTD** | PRICE | 72 | 100% | CONFIRMED | 96 | Rs14.93 Cr | Rs1192 Cr | Momentum | — |
| 5 | **TPLPLASTEH** | PRICE+MCAP | 71 | 100% | CONFIRMED | 88 | Rs1.48 Cr | Rs608 Cr | Hyper-growth + Momentum | — |
| 6 | **CONFIPET** | PRICE | 70 | 100% | WATCH | 85 | Rs5.68 Cr | Rs1903 Cr | Hyper-growth | — |
| 7 | **KESORAMIND** | PRICE+MCAP | 68 | 100% | BROKEN | 86 | Rs0.89 Cr | Rs400 Cr | Turnaround (margin-confirmed) + Deleveraging | — |
| 8 | **NIVABUPA** | PRICE | 67 | 90% | BROKEN | 68 | Rs3.53 Cr | — | — | — |
| 9 | **MANALIPETC** | PRICE | 66 | 100% | BROKEN | 81 | Rs2.41 Cr | Rs1111 Cr | Hyper-growth | — |
| 10 | **MOLDTECH** | PRICE+MCAP | 66 | 100% | WATCH | 75 | Rs0.61 Cr | Rs423 Cr | Hyper-growth + Deleveraging | — |
| 11 | **ORICONENT** | PRICE+MCAP | 66 | 100% | WATCH | 74 | Rs2.77 Cr | Rs894 Cr | Hyper-growth + Deleveraging | — |
| 12 | **MGEL** | PRICE+MCAP | 66 | 100% | CONFIRMED | 91 | Rs0.99 Cr | Rs673 Cr | Hyper-growth + Momentum | 1 |
| 13 | **UNITEDPOLY** | PRICE | 66 | 100% | CONFIRMED | 98 | Rs1.16 Cr | Rs1389 Cr | Momentum | — |
| 14 | **TIRUPATIFL** | PRICE | 65 | 90% | BROKEN | 96 | Rs2.47 Cr | — | — | — |
| 15 | **EMKAY** | MCAP | 65 | 100% | ANTICIPATION | 67 | Rs0.86 Cr | Rs740 Cr | Hyper-growth | — |
| 16 | **KAMDHENU** | PRICE | 65 | 100% | WATCH | 91 | Rs2.64 Cr | Rs1029 Cr | Hyper-growth | — |
| 17 | **BALAJITELE** | PRICE | 64 | 100% | WATCH | 69 | Rs0.71 Cr | Rs1104 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 18 | **AARTISURF** | MCAP | 64 | 100% | WATCH | 89 | Rs0.57 Cr | Rs389 Cr | Hyper-growth | — |
| 19 | **ZIMLAB** | MCAP | 64 | 100% | CONFIRMED | 99 | Rs2.18 Cr | Rs796 Cr | Momentum | 1 |
| 20 | **MUKKA** | PRICE+MCAP | 64 | 100% | WATCH | 78 | Rs0.52 Cr | Rs749 Cr | Hyper-growth | — |

## Vetoed (54) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SALSTEEL | share capital up 71% in 3 years — serial issuance dilutes every rupee of future earnings |
| GKENERGY | share capital up 4000% in 3 years — serial issuance dilutes every rupee of future earnings |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| VIDYAWIRES | share capital up 425% in 3 years — serial issuance dilutes every rupee of future earnings |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| VIKRAN | promoter pledge 26.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 7779% in 3 years — serial issuance d |
| ADVANCE | share capital up 1025% in 3 years — serial issuance dilutes every rupee of future earnings |
| EXCELSOFT | share capital up 5650% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
