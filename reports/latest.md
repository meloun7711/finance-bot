# FNCBOT Decisions — 2026-11-25

_Model output, not advice. Data through 2026-11-25; 243 names. Paper/research signals for review — not auto-executed._

## News tilt (reliability-weighted consensus, news weight 0.30)
Net direction per theme = each outlet's call (up/down × strength) weighted by how reliable that outlet has been on that theme.

| Theme | Net tilt | Applied (×0.30) |
|-------|---------:|----------------:|
| tech | -0.06 | -0.018 |
| ai | -0.04 | -0.012 |
| energy | +0.00 | +0.000 |
| semis | +0.00 | +0.000 |
| materials | +0.00 | +0.000 |
| financials | +0.00 | +0.000 |

**Headlines (outlet → calls):**
- Oil rises as OPEC+ holds December output steady amid Iran-war tanker disruptions in the Middle East — _energy_ (reuters.com (via ctvnews.ca/staradvertiser.com))
- TSMC November revenue surges 63.5% YoY to a record for the month on AI chip demand; full-year 2026 USD revenue growth guided near 44% — _semis, ai_ (pr.tsmc.com (TSMC official monthly revenue report))
- Critical-minerals export controls keep expanding: EU commits to propose restricting permanent-magnet scrap exports by Q2 2027; Global Trade Alert counts 49 critical-mineral export measures announced in 2026 — _materials_ (globaltradealert.org)
- Fed hikes to 4.00%-4.25% on Dec 9, signals more hikes ahead as inflation runs near 3.8%, despite Trump pressure — _financials_ (aljazeera.com)
- Markets in correction: Nasdaq roughly 16% below its October peak as AI-concentration fears weigh on sentiment; S&P 500 fell 1.3% on Dec 15 — _ai, tech_ (finance.yahoo.com)

**Outlet reliability (learned, per theme):**
- ajc.com (overall 0.31): financials 0.20
- aljazeera.com (overall 0.31): defense 0.30, energy 0.24
- apnews.com (overall 0.39): financials 0.30
- cbsnews.com (overall 0.50): defense 0.55, energy 0.50
- cfr.org (overall 0.39): defense 0.30
- cnbc.com (overall 0.80): semis 0.84, ai 0.82, financials 0.82
- cnn.com (overall 0.69): semis 0.76, ai 0.70
- datacenterknowledge.com (overall 0.31): ai 0.30, semis 0.24
- digitimes.com (overall 0.61): semis 0.70
- finance.yahoo.com (overall 0.58): semis 0.60, ai 0.54
- finance.yahoo.com (reuters) (overall 0.74): tech 0.80, ai 0.76, semis 0.70
- fool.com (overall 0.66): materials 0.76
- gcaptain.com (overall 0.31): defense 0.30, energy 0.24
- globalcompetitionreview.com (overall 0.61): tech 0.70
- home.saxo (overall 0.15): tech 0.12, ai 0.11, semis 0.10, energy 0.09
- investinglive.com (overall 0.39): energy 0.30
- khaleejtimes.com (overall 0.50): energy 0.50
- lloydslist.com (overall 0.31): defense 0.30, energy 0.24
- mining.com (overall 0.31): materials 0.20
- news.metal.com (smm) (overall 0.31): materials 0.20
- newsonair.gov.in (overall 0.69): semis 0.76, ai 0.70
- pandaforecast.com / grafa.com / sabq.org (overall 0.36): defense 0.41, energy 0.16
- regfollower.com (overall 0.56): materials 0.62
- spglobal.com (overall 0.50): materials 0.50
- stocktitan.net (overall 0.50): financials 0.50
- thenationalnews.com (overall 0.39): materials 0.30
- zacks.com / foxcarolina.com (overall 0.50): tech 0.50, semis 0.46, ai 0.41

## Top 15 — likely UP (news-adjusted)
| # | Ticker | Decision | Structural | News | Themes |
|---|--------|---------:|-----------:|-----:|--------|
| 1 | **PANW** | +0.63 | +0.63 | +0.00 | tech,cyber |
| 2 | **TGT** | +0.63 | +0.63 | +0.00 | industrial_consumer |
| 3 | **OKTA** | +0.62 | +0.62 | +0.00 | cyber |
| 4 | **SAIC** | +0.62 | +0.62 | +0.00 | defense |
| 5 | **TENB** | +0.61 | +0.61 | +0.00 | cyber |
| 6 | **VRNS** | +0.61 | +0.61 | +0.00 | cyber |
| 7 | **CRWD** | +0.60 | +0.60 | +0.00 | cyber |
| 8 | **MPC** | +0.59 | +0.59 | +0.00 | energy |
| 9 | **S** | +0.58 | +0.58 | +0.00 | cyber |
| 10 | **PSX** | +0.58 | +0.58 | +0.00 | energy |
| 11 | **VLO** | +0.58 | +0.58 | +0.00 | energy |
| 12 | **MRNA** | +0.57 | +0.57 | +0.00 | healthcare |
| 13 | **AMD** | +0.56 | +0.56 | +0.00 | ai,semis |
| 14 | **QLYS** | +0.56 | +0.56 | +0.00 | cyber |
| 15 | **FTNT** | +0.56 | +0.56 | +0.00 | cyber |

## Bottom 8 — likely DOWN
- SOUN -0.81 (ai)
- BBAI -0.81 (ai)
- JOBY -0.80 (space)
- LAES -0.80 (quantum)
- AVAV -0.78 (defense)
- RGTI -0.78 (quantum)
- QBTS -0.77 (quantum)
- INDI -0.77 (semis)

## Dip-in-uptrend (strong long-term, pulling back now)
- **GTLB** — 20d -22.2%, -22.2% off recent high
- **ESTC** — 20d -22.1%, -22.1% off recent high
- **CRWD** — 20d -21.5%, -24.9% off recent high
- **MPC** — 20d -21.2%, -28.4% off recent high
- **SNOW** — 20d -21.2%, -27.5% off recent high
- **VLO** — 20d -16.6%, -29.5% off recent high
- **PSX** — 20d -13.3%, -20.2% off recent high
- **TXN** — 20d -12.4%, -13.6% off recent high
- **NET** — 20d -11.1%, -21.5% off recent high
- **PANW** — 20d -9.7%, -15.2% off recent high
- **COP** — 20d -8.8%, -11.8% off recent high
- **NUE** — 20d -8.6%, -10.6% off recent high
