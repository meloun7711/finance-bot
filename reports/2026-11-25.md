# FNCBOT Decisions — 2026-11-25

_Model output, not advice. Data through 2026-11-25; 243 names. Paper/research signals for review — not auto-executed._

## News tilt (reliability-weighted consensus, news weight 0.30)
Net direction per theme = each outlet's call (up/down × strength) weighted by how reliable that outlet has been on that theme.

| Theme | Net tilt | Applied (×0.30) |
|-------|---------:|----------------:|
| defense | +0.00 | +0.000 |
| energy | +0.00 | +0.000 |
| semis | +0.00 | +0.000 |
| ai | +0.00 | +0.000 |
| materials | +0.00 | +0.000 |
| financials | +0.00 | +0.000 |

**Headlines (outlet → calls):**
- Iran intensifies Strait of Hormuz tanker attacks even as oil prices slide on a Middle East supply glut; IRGC claims (unverified) several tankers hit by mines/projectiles over consecutive days, keeping a war-risk premium in shipping and crude — _defense, energy_ (bairdmaritime.com)
- US Commerce/BIS tightens AI chip export rules, adding Malaysia, Singapore, Indonesia, Thailand and Brazil to a licensing-required list to stop Chinese firms getting remote/offshore access to advanced Nvidia-class chips, ahead of a Trump-Xi meeting — _semis, ai_ (newkerala.com)
- China's Ministry of Commerce extends its suspension of expanded rare-earth/lithium-battery/graphite export controls from Nov 10 to Jan 10 2027 as part of the US-China trade truce, easing the near-term scarcity premium for Western/non-China critical-minerals producers — _materials_ (spglobal.com)
- Federal Reserve holds its benchmark rate steady on Oct 28 despite elevated (~3.7%) inflation and gives little signal on its next move; markets now price ~85% odds of a hike (not a cut) at the Dec 8-9 meeting — _financials_ (ajc.com)
- US-mediated Russia-Ukraine talks in Abu Dhabi (first direct round in 9 months) and a follow-up Moscow meeting with Putin yield little progress; Kremlin holds firm on Donbas/territorial demands and disputes European participation in the next round — _defense_ (prio.org)
- AI-stock selloff and partial rebound in the Nasdaq/chip complex in mid-November amid doubts about peak AI capex spending and fallout from an Nvidia-related controversy, underscoring elevated volatility in AI-linked equities — _ai_ (axios.com)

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
| 14 | **DELL** | +0.56 | +0.56 | +0.00 | ai |
| 15 | **QLYS** | +0.56 | +0.56 | +0.00 | cyber |

## Bottom 8 — likely DOWN
- SOUN -0.80 (ai)
- JOBY -0.80 (space)
- BBAI -0.80 (ai)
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
