# FNCBOT Decisions — 2026-11-25

_Model output, not advice. Data through 2026-11-25; 243 names. Paper/research signals for review — not auto-executed._

## News tilt (reliability-weighted consensus, news weight 0.30)
Net direction per theme = each outlet's call (up/down × strength) weighted by how reliable that outlet has been on that theme.

| Theme | Net tilt | Applied (×0.30) |
|-------|---------:|----------------:|
| ai | +0.28 | +0.084 |
| semis | +0.28 | +0.084 |
| defense | +0.00 | +0.000 |
| energy | +0.00 | +0.000 |
| materials | +0.00 | +0.000 |
| financials | +0.00 | +0.000 |

**Headlines (outlet → calls):**
- Oil rises more than 1%, Brent tops $92/bbl, as attacks resume in the Strait of Hormuz, reviving the shipping/war-risk premium even amid a backdrop of oversupply fears — _defense, energy_ (bnnbloomberg.ca)
- OPEC+'s Nov 29 ministerial meeting ends with no 2027 production-quota decision (punted to June 2027) amid Iraq/Kazakhstan capacity disputes; Q1 2027 quotas reportedly held unchanged, with analysts flagging a brewing supply surplus — _energy_ (ogj.com)
- Russia and Ukraine trade massive drone barrages killing at least 4, even as US-mediated peace talks continue; no breakthrough, next Abu Dhabi round not expected before next week — _defense_ (pbs.org)
- Nvidia rallies and AI/tech stocks lead a Wall Street rebound to start December after Trump reportedly floated (via Semafor, no direct talks confirmed) the idea of a US government stake in Nvidia — _ai, semis_ (bloomberg.com)
- Nvidia expands export-control and chip-tracking programs (Fleet Intelligence, covering 100,000+ datacenter GPUs) as CEO Jensen Huang heads to Congress this week to testify on China chip supply issues; separately, reports of AI chip rental rates falling up to 40% in two weeks raise demand-softness concerns — _semis, ai_ (cnbc.com)
- China's extension of its rare-earth/lithium/graphite export-control suspension (through Jan 10, 2027, under the US-China trade truce) remains in force, continuing to ease the near-term scarcity premium for non-China critical-minerals producers even as core medium/heavy rare-earth controls stay in place — _materials_ (spglobal.com)
- Traders now see the Fed as all but certain to deliver a rate hike (not a cut) at the Dec 8-9 FOMC meeting, following its Oct 28 hold despite elevated inflation — _financials_ (que.com)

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
| 1 | **AMD** | +0.65 | +0.56 | +0.28 | ai,semis |
| 2 | **DELL** | +0.65 | +0.56 | +0.28 | ai |
| 3 | **PANW** | +0.63 | +0.63 | +0.00 | tech,cyber |
| 4 | **TGT** | +0.63 | +0.63 | +0.00 | industrial_consumer |
| 5 | **OKTA** | +0.62 | +0.62 | +0.00 | cyber |
| 6 | **SAIC** | +0.62 | +0.62 | +0.00 | defense |
| 7 | **MU** | +0.61 | +0.53 | +0.28 | semis |
| 8 | **TENB** | +0.61 | +0.61 | +0.00 | cyber |
| 9 | **TWLO** | +0.61 | +0.52 | +0.28 | ai |
| 10 | **VRNS** | +0.61 | +0.61 | +0.00 | cyber |
| 11 | **MRVL** | +0.61 | +0.52 | +0.28 | semis |
| 12 | **CRWD** | +0.60 | +0.60 | +0.00 | cyber |
| 13 | **MPC** | +0.59 | +0.59 | +0.00 | energy |
| 14 | **AEHR** | +0.59 | +0.50 | +0.28 | semis |
| 15 | **S** | +0.58 | +0.58 | +0.00 | cyber |

## Bottom 8 — likely DOWN
- JOBY -0.80 (space)
- LAES -0.80 (quantum)
- AVAV -0.78 (defense)
- RGTI -0.78 (quantum)
- QBTS -0.77 (quantum)
- KTOS -0.76 (defense)
- ACHR -0.75 (space)
- QUBT -0.73 (quantum)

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
