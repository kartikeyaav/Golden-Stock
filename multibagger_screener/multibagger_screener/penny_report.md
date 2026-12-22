# Penny / nano-cap screen — 2026-12-22 12:34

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
| 1 | **MODIS** | MCAP | 78 | 100% | CONFIRMED | 93 | Rs1.85 Cr | Rs850 Cr | Hyper-growth + Momentum | — |
| 2 | **ESAFSFB** | PRICE | 74 | 90% | BROKEN | 88 | Rs2.85 Cr | — | Turnaround (margin-confirmed) | — |
| 3 | **PNBGILTS** | PRICE | 74 | 90% | WATCH | 72 | Rs6.12 Cr | — | Turnaround (margin-confirmed) | — |
| 4 | **SUBEXLTD** | PRICE | 73 | 100% | CONFIRMED | 97 | Rs14.93 Cr | Rs1192 Cr | Momentum | — |
| 5 | **TPLPLASTEH** | PRICE+MCAP | 70 | 100% | CONFIRMED | 85 | Rs1.43 Cr | Rs608 Cr | Hyper-growth + Momentum | — |
| 6 | **CONFIPET** | PRICE | 70 | 100% | WATCH | 87 | Rs5.68 Cr | Rs1903 Cr | Hyper-growth | — |
| 7 | **KESORAMIND** | PRICE+MCAP | 69 | 100% | BROKEN | 87 | Rs0.95 Cr | Rs400 Cr | Turnaround (margin-confirmed) + Deleveraging | — |
| 8 | **ORICONENT** | PRICE+MCAP | 68 | 100% | ANTICIPATION | 75 | Rs3.14 Cr | Rs894 Cr | Hyper-growth + Deleveraging | — |
| 9 | **MGEL** | PRICE+MCAP | 67 | 100% | CONFIRMED | 92 | Rs1.04 Cr | Rs684 Cr | Hyper-growth + Momentum | 1 |
| 10 | **NIVABUPA** | PRICE | 66 | 90% | BROKEN | 66 | Rs3.67 Cr | — | — | — |
| 11 | **EMKAY** | MCAP | 66 | 100% | ANTICIPATION | 64 | Rs0.88 Cr | Rs740 Cr | Hyper-growth | — |
| 12 | **MOLDTECH** | PRICE+MCAP | 66 | 100% | WATCH | 76 | Rs0.63 Cr | Rs423 Cr | Hyper-growth + Deleveraging | — |
| 13 | **TIRUPATIFL** | PRICE | 66 | 90% | BROKEN | 96 | Rs3.02 Cr | — | — | — |
| 14 | **MANALIPETC** | PRICE | 66 | 100% | BROKEN | 78 | Rs2.44 Cr | Rs1111 Cr | Hyper-growth | — |
| 15 | **UNITEDPOLY** | PRICE | 66 | 100% | CONFIRMED | 99 | Rs1.02 Cr | Rs1389 Cr | Momentum | — |
| 16 | **BALAJITELE** | PRICE | 65 | 100% | WATCH | 68 | Rs1.13 Cr | Rs1104 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 17 | **KAMDHENU** | PRICE | 64 | 100% | WATCH | 91 | Rs2.76 Cr | Rs1029 Cr | Hyper-growth | — |
| 18 | **TNPETRO** | PRICE+MCAP | 64 | 100% | WATCH | 76 | Rs2.14 Cr | Rs887 Cr | — | — |
| 19 | **JAGRAN** | PRICE | 64 | 100% | ANTICIPATION | 68 | Rs2.31 Cr | Rs1403 Cr | Deleveraging | — |
| 20 | **ARIES** | MCAP | 63 | 100% | WATCH | 95 | Rs0.65 Cr | Rs667 Cr | — | — |

## Vetoed (56) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| SBC | promoter pledge 41.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| UGROCAP | promoter holding only 2.88% and institutions hold just 9.1% — nobody with size is accountable for this company; share capital up 66% in 3 years — seri |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| TEMBO | promoter pledge 40.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 73% in 3 years — serial issuance dil |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| DBREALTY | promoter pledge 32.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SALSTEEL | share capital up 71% in 3 years — serial issuance dilutes every rupee of future earnings |
| VIDYAWIRES | share capital up 425% in 3 years — serial issuance dilutes every rupee of future earnings |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SOLARWORLD | share capital up 13338% in 3 years — serial issuance dilutes every rupee of future earnings |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| VIKRAN | promoter pledge 26.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 7779% in 3 years — serial issuance d |
| REGAAL | share capital up 420% in 3 years — serial issuance dilutes every rupee of future earnings |
| GKENERGY | share capital up 4000% in 3 years — serial issuance dilutes every rupee of future earnings |
| ADVANCE | share capital up 1025% in 3 years — serial issuance dilutes every rupee of future earnings |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
