# Penny / nano-cap screen — 2026-12-19 10:37

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 174 names that survived the hard tradability gates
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
| 1 | **ESAFSFB** | PRICE | 79 | 90% | WATCH | 92 | Rs4.01 Cr | — | Turnaround (margin-confirmed) | — |
| 2 | **AMANTA** | MCAP | 77 | 90% | CONFIRMED | 96 | Rs2.77 Cr | — | Momentum | — |
| 3 | **MODIS** | MCAP | 76 | 100% | CONFIRMED | 90 | Rs1.85 Cr | Rs850 Cr | Hyper-growth + Momentum | — |
| 4 | **PNBGILTS** | PRICE | 74 | 90% | WATCH | 72 | Rs5.76 Cr | — | Turnaround (margin-confirmed) | — |
| 5 | **SUBEXLTD** | PRICE | 74 | 100% | CONFIRMED | 99 | Rs13.33 Cr | Rs1192 Cr | Momentum | — |
| 6 | **KESORAMIND** | PRICE+MCAP | 72 | 100% | WATCH | 84 | Rs1.17 Cr | Rs400 Cr | Turnaround (margin-confirmed) + Deleveraging | — |
| 7 | **EMKAY** | MCAP | 70 | 100% | CONFIRMED | 65 | Rs0.98 Cr | Rs740 Cr | Hyper-growth + Momentum | — |
| 8 | **CONFIPET** | PRICE | 70 | 100% | WATCH | 86 | Rs7.63 Cr | Rs1903 Cr | Hyper-growth | — |
| 9 | **TIRUPATIFL** | PRICE | 70 | 90% | WATCH | 98 | Rs3.05 Cr | — | — | — |
| 10 | **NIVABUPA** | PRICE | 69 | 90% | ANTICIPATION | 60 | Rs3.66 Cr | — | — | — |
| 11 | **KAMDHENU** | PRICE | 68 | 100% | CONFIRMED | 92 | Rs2.64 Cr | Rs1074 Cr | Hyper-growth + Momentum | — |
| 12 | **ORICONENT** | PRICE+MCAP | 68 | 100% | ANTICIPATION | 72 | Rs3.61 Cr | Rs894 Cr | Hyper-growth + Deleveraging | — |
| 13 | **ARIES** | MCAP | 67 | 100% | CONFIRMED | 94 | Rs0.65 Cr | Rs667 Cr | Momentum | — |
| 14 | **BALAJITELE** | PRICE | 67 | 100% | WATCH | 70 | Rs1.13 Cr | Rs1104 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 15 | **MOLDTECH** | PRICE+MCAP | 67 | 100% | WATCH | 75 | Rs0.68 Cr | Rs423 Cr | Hyper-growth + Deleveraging | — |
| 16 | **MANALIPETC** | PRICE | 66 | 100% | BROKEN | 77 | Rs2.49 Cr | Rs1111 Cr | Hyper-growth | — |
| 17 | **MGEL** | PRICE+MCAP | 66 | 100% | CONFIRMED | 91 | Rs0.99 Cr | Rs684 Cr | Hyper-growth + Momentum | 1 |
| 18 | **TPLPLASTEH** | PRICE+MCAP | 66 | 100% | WATCH | 82 | Rs1.43 Cr | Rs608 Cr | Hyper-growth | — |
| 19 | **HITECH** | PRICE | 66 | 100% | BROKEN | 54 | Rs4.25 Cr | Rs1607 Cr | Hyper-growth | — |
| 20 | **UNITEDPOLY** | PRICE | 64 | 100% | CONFIRMED | 98 | Rs1.02 Cr | Rs1389 Cr | Momentum | — |

## Vetoed (57) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SALSTEEL | share capital up 71% in 3 years — serial issuance dilutes every rupee of future earnings |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| VIDYAWIRES | share capital up 425% in 3 years — serial issuance dilutes every rupee of future earnings |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| REGAAL | share capital up 420% in 3 years — serial issuance dilutes every rupee of future earnings |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| GKENERGY | share capital up 4000% in 3 years — serial issuance dilutes every rupee of future earnings |
| VIKRAN | promoter pledge 26.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 7779% in 3 years — serial issuance d |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
