# FNCBOT Decisions — 2026-11-25

_Model output, not advice. Data through 2026-11-25; 243 names. Paper/research signals for review — not auto-executed._

## News tilt (reliability-weighted consensus, news weight 0.30)
Net direction per theme = each outlet's call (up/down × strength) weighted by how reliable that outlet has been on that theme.

| Theme | Net tilt | Applied (×0.30) |
|-------|---------:|----------------:|
| ai | +0.08 | +0.024 |
| semis | +0.08 | +0.024 |
| financials | +0.00 | +0.000 |
| defense | +0.00 | +0.000 |
| quantum | +0.00 | +0.000 |
| cyber | +0.00 | +0.000 |

**Headlines (outlet → calls):**
- Fed raises benchmark rate a quarter point to 4.00%-4.25% in unanimous Dec 9 vote, signals two more hikes likely in 2027 despite Trump pressure to cut — _financials_ (federalreserve.gov)
- Fed, OCC and FDIC finalize overhaul of big-bank capital requirements (effective Jan 2028), modestly easing capital rules for large banks — _financials_ (federalreserve.gov)
- Trump keeps pushing a $1.5 trillion defense budget for 2027; NDAA and funding talks pending, defense contractors seen as direct beneficiaries — _defense_ (247wallst.com)
- Russia agrees to expand holiday pause in Ukraine fighting to include a Christmas ceasefire window, though strikes continued around the announcement and prior truces were poorly observed — _defense_ (aljazeera.com)
- NSA advisory urging faster shift to post-quantum cryptography, plus new fault-tolerant quantum computing research, sparks broad rally in quantum stocks (Quantinuum, IonQ, Rigetti, D-Wave) — _quantum_ (ibtimes.com.au)
- Wave of major cyberattacks hits Japan Airlines (~92k records exposed), Singapore's Changi Airport booking systems, Czech Interior Ministry network, and Germany formally attributes several incidents to Russia-linked actors — _cyber_ (insurancejournal.com)
- Nvidia's H200 AI chip sales to China get both Beijing's and Washington's approval under tight conditions, though actual shipments reportedly remain slow to materialize — _ai, semis_ (finance.yahoo.com)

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
| 9 | **AMD** | +0.59 | +0.56 | +0.08 | ai,semis |
| 10 | **DELL** | +0.59 | +0.56 | +0.08 | ai |
| 11 | **S** | +0.58 | +0.58 | +0.00 | cyber |
| 12 | **PSX** | +0.58 | +0.58 | +0.00 | energy |
| 13 | **VLO** | +0.58 | +0.58 | +0.00 | energy |
| 14 | **MRNA** | +0.57 | +0.57 | +0.00 | healthcare |
| 15 | **QLYS** | +0.56 | +0.56 | +0.00 | cyber |

## Bottom 8 — likely DOWN
- JOBY -0.80 (space)
- LAES -0.80 (quantum)
- AVAV -0.78 (defense)
- RGTI -0.78 (quantum)
- SOUN -0.78 (ai)
- BBAI -0.77 (ai)
- QBTS -0.77 (quantum)
- KTOS -0.76 (defense)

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
