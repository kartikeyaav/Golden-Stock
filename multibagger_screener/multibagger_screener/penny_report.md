# Penny / nano-cap screen — 2026-12-16 16:21

**Research surface. Zero capital. Not backtested.** The main system's
evidence (+1.67R, walk-forward, 13 rejected overlays) says nothing about
this screen. Every name below is journaled to `journal/penny_journal.csv`
so the question 'does this add anything?' gets an out-of-sample answer
instead of an argument.

Universe: 178 names that survived the hard tradability gates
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
| 1 | **ESAFSFB** | PRICE | 79 | 90% | WATCH | 93 | Rs4.87 Cr | — | Turnaround (margin-confirmed) | — |
| 2 | **MAGADSUGAR** | MCAP | 74 | 90% | CONFIRMED | 87 | Rs0.68 Cr | — | Turnaround (margin-confirmed) + Deleveraging + Momentum | — |
| 3 | **PNBGILTS** | PRICE | 73 | 90% | WATCH | 68 | Rs6.04 Cr | — | Turnaround (margin-confirmed) | — |
| 4 | **SCPL** | MCAP | 73 | 90% | EXTENDED | 100 | Rs1.50 Cr | — | — | — |
| 5 | **EMKAY** | MCAP | 70 | 100% | CONFIRMED | 62 | Rs0.91 Cr | Rs740 Cr | Hyper-growth + Momentum | — |
| 6 | **BALAJITELE** | PRICE | 68 | 100% | WATCH | 69 | Rs1.06 Cr | Rs1197 Cr | Turnaround (margin-confirmed) + Hyper-growth + Deleveraging | — |
| 7 | **CONFIPET** | PRICE | 68 | 100% | WATCH | 85 | Rs15.62 Cr | Rs1903 Cr | Hyper-growth | — |
| 8 | **HITECH** | PRICE | 66 | 100% | BROKEN | 51 | Rs5.96 Cr | Rs1607 Cr | Hyper-growth | — |
| 9 | **MANALIPETC** | PRICE | 66 | 100% | WATCH | 74 | Rs1.75 Cr | Rs1111 Cr | Hyper-growth | — |
| 10 | **AMBIKCO** | MCAP | 66 | 90% | ANTICIPATION | 77 | Rs1.52 Cr | — | Deleveraging | — |
| 11 | **JAGRAN** | PRICE | 64 | 100% | ANTICIPATION | 71 | Rs1.23 Cr | Rs1403 Cr | Deleveraging | — |
| 12 | **TPLPLASTEH** | PRICE+MCAP | 63 | 100% | WATCH | 86 | Rs1.10 Cr | Rs608 Cr | Hyper-growth | — |
| 13 | **ANDHRSUGAR** | PRICE | 62 | 100% | BROKEN | 72 | Rs2.42 Cr | Rs1096 Cr | Deleveraging | — |
| 14 | **MOL** | PRICE | 61 | 100% | WATCH | 63 | Rs2.00 Cr | Rs1286 Cr | — | — |
| 15 | **GATEWAY** | PRICE | 60 | 100% | WATCH | 68 | Rs4.43 Cr | Rs2866 Cr | — | — |
| 16 | **JTLIND** | PRICE | 60 | 100% | BROKEN | 72 | Rs16.64 Cr | Rs2620 Cr | Hyper-growth | — |
| 17 | **MAXIND** | MCAP | 60 | 100% | WATCH | 52 | Rs0.76 Cr | Rs841 Cr | Hyper-growth | 1 |
| 18 | **DWARKESH** | PRICE+MCAP | 60 | 100% | WATCH | 81 | Rs2.46 Cr | Rs927 Cr | Deleveraging | — |
| 19 | **GEOJITFSL** | PRICE | 59 | 100% | BROKEN | 78 | Rs2.62 Cr | Rs2135 Cr | Deleveraging | — |
| 20 | **LIBERTSHOE** | MCAP | 59 | 100% | WATCH | 74 | Rs1.10 Cr | Rs412 Cr | — | — |

## Not assessed (73)

Their screener.in page carried no readable financials, so **none of
the survival vetoes could run** — no pledge check, no dilution check,
no shell check. They are ranked below every assessed name and kept
out of the journal, because an unexamined company is not a clean one.
They heal automatically once the page parses (`scripts/heal_fundamentals_cache.py`).

| Symbol | Arm | Stage | RS | What is missing |
|--------|-----|-------|---:|-----------------|
| SYNCOMF | PRICE | EXTENDED | 99 | fundamentals unreadable |
| FILATEX | PRICE | CONFIRMED | 99 | fundamentals unreadable |
| THOMASCOTT | MCAP | CONFIRMED | 86 | fundamentals unreadable |
| IRISDOREME | PRICE+MCAP | CONFIRMED | 97 | fundamentals unreadable |
| ALEMBICLTD | PRICE | CONFIRMED | 83 | fundamentals unreadable |
| HMVL | PRICE+MCAP | CONFIRMED | 92 | fundamentals unreadable |
| MIRZAINT | PRICE+MCAP | WATCH | 80 | fundamentals unreadable |
| DCMSRIND | PRICE+MCAP | CONFIRMED | 96 | fundamentals unreadable |
| RUSHIL | PRICE+MCAP | CONFIRMED | 76 | fundamentals unreadable |
| ARIES | MCAP | CONFIRMED | 95 | fundamentals unreadable |
| UYFINCORP | PRICE+MCAP | CONFIRMED | 98 | fundamentals unreadable |
| ONWARDTEC | MCAP | WATCH | 92 | fundamentals unreadable |
| MOREPENLAB | PRICE | WATCH | 98 | fundamentals unreadable |
| MANINFRA | PRICE | WATCH | 57 | fundamentals unreadable |
| PREMIERPOL | PRICE+MCAP | WATCH | 94 | fundamentals unreadable |
| PROZONER | PRICE+MCAP | WATCH | 89 | fundamentals unreadable |
| JINDWORLD | PRICE | WATCH | 83 | fundamentals unreadable |
| RBZJEWEL | MCAP | WATCH | 82 | fundamentals unreadable |
| ABINFRA | PRICE+MCAP | WATCH | 89 | fundamentals unreadable |
| BANSWRAS | MCAP | ANTICIPATION | 64 | fundamentals unreadable |
| TNPETRO | PRICE | WATCH | 85 | fundamentals unreadable |
| DHARMAJ | MCAP | WATCH | 76 | fundamentals unreadable |
| KAMATHOTEL | MCAP | WATCH | 79 | fundamentals unreadable |
| INDORAMA | PRICE | WATCH | 96 | fundamentals unreadable |
| VISAKAIND | PRICE+MCAP | BROKEN | 79 | fundamentals unreadable |

## Vetoed (29) — capped at 25, momentum cannot outvote these

| Symbol | Reason |
|--------|--------|
| PATELENG | promoter pledge 66.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MCLOUD | promoter pledge 59.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| EASEMYTRIP | promoter pledge 25.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 125% in 3 years — serial issuance di |
| RTNPOWER | promoter pledge 43.1% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| UTKARSHBNK | share capital up 62% in 3 years — serial issuance dilutes every rupee of future earnings |
| BAJAJHIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold; share capital up 93% in 3 years — serial issuance di |
| GRMOVER | share capital up 242% in 3 years — serial issuance dilutes every rupee of future earnings |
| JISLJALEQS | promoter pledge 40.8% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| ASIANTILES | share capital up 133% in 3 years — serial issuance dilutes every rupee of future earnings |
| OMAXE | negative net worth (Rs-925 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| ROTO | share capital up 217% in 3 years — serial issuance dilutes every rupee of future earnings |
| DHANBANK | share capital up 56% in 3 years — serial issuance dilutes every rupee of future earnings |
| JYOTISTRUC | share capital up 64% in 3 years — serial issuance dilutes every rupee of future earnings |
| ONEPOINT | promoter pledge 39.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| SMCGLOBAL | share capital up 100% in 3 years — serial issuance dilutes every rupee of future earnings |
| SCODATUBES | share capital up 5900% in 3 years — serial issuance dilutes every rupee of future earnings |
| ALLCARGO | share capital up 52% in 3 years — serial issuance dilutes every rupee of future earnings |
| UNIECOM | share capital up 83% in 3 years — serial issuance dilutes every rupee of future earnings |
| STEELXIND | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MTNL | negative net worth (Rs-31602 Cr) — accumulated losses have eaten the equity; recovery requires dilution |
| NARMADA | share capital up 180% in 3 years — serial issuance dilutes every rupee of future earnings |
| ZUARI | promoter pledge 27.6% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| GREENPOWER | promoter pledge 100.0% (> 10%) — the lender, not the promoter, decides when this stock gets sold |
| MAMATA | share capital up 733% in 3 years — serial issuance dilutes every rupee of future earnings |
| BLKASHYAP | promoter pledge 94.4% (> 10%) — the lender, not the promoter, decides when this stock gets sold |

---

### What would make this trustworthy
A pre-registered backtest of this screen on the penny universe, run
through `backtest/engine.py` with the same two-lot rules and costs,
compared against the technical-only baseline. Until that exists these
are ideas with a liquidity check, not signals.
