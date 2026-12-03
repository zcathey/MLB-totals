# CBB — Thursday, Dec 3, 2026

**Card (paper trades): Coppin St. +31**

**Best bet: Coppin St. +31.5 at VCU** (FanDuel −110; 7:00 PM ET). It's the only play on the card by default. Both models have it (Torvik VCU −23.8, Hardwood −19.0), the line has ticked half a point Coppin's way, and I found no injury news for either side. Confidence is low: a 30-point road dog is the profile that has hurt the best-bet ledger most. Best-bet record: 9-6-1 ([ledger](best_bets.md)).

Every pick is a paper trade until about mid-December, when Torvik's preseason priors wash out.

Data: a picks run was already going when this task started. It finished at 10:46 AM ET ([success](https://github.com/zcathey/MLB-totals/actions/runs/47142418651)), so I didn't start another. Lines OK (468 Odds API credits left, 10 used since yesterday). Ratings are from Zach's upload this morning (8:17 AM ET). One unmatched team name (see Notes).

---

## Yesterday (Dec 2)

**Card: 3-2.** California +1 (won 78-74 outright), UMass Lowell +19 and Monmouth +25 covered. Loyola MD +23 (lost by 44) and Central Arkansas +32 (lost by 39) didn't. The card's CLV was flat: 0 of 5 beat the close, average −0.1.

**Best bet: California +1.5 — W** (Cal won 78-74, Utah closed −1). The ledger is now **9-6-1**.

All 18 logged picks went **9-8-1**, avg CLV **+0.11**; 5 of 18 beat the close.

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| Agrees | 3-2-1 | −0.08 | 0/6 |
| Against | 4-6 | +0.20 | 4/10 |
| Flat | 2-0 | +0.25 | 1/2 |

Jackson St. +26 (passed over the Memphis injury news) pushed in an 83-57 loss. Both flat passes (American, Eastern Illinois) covered. Hardwood's own log went 19-14-1.

### Season to date

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| Agrees | 50-37-1 | +0.18 | 30% |
| Against | 95-99-1 | +0.32 | 35% |
| Flat | 98-58-1 | +0.62 | 56% |
| **All** | **243-194-3** | **+0.40** | **41%** |

Agrees still beats the close least often of the three buckets. Flat leads on every measure.

---

## Today's card

It's a small Thursday slate: 24 games, mostly Big Sky and Big West openers.

| Play | Best price | Tip (ET) | Torvik / HW / Mkt (home) |
|---|---|---|---|
| **Coppin St. +31** | +31.5 FanDuel −110 | 7:00 PM | −23.8 / −19.0 / −31 |

**Coppin St. +31 (best bet, low confidence).**
- **For:** both models, with a 7.2-point Torvik edge and a 12.0-point Hardwood edge. The line opened VCU −31.5 and is now −31, a small move with no news behind it. Neither the [AP preview](https://sports.yahoo.com/mens-college-basketball/articles/coppin-state-faces-vcu-7-092233106.html) nor [VCU's latest coverage](https://wisevoter.com/world/us/va/richmond/2026/12/01/vcu-brandon-jennings-maui-invitational-rhythm) mentions an injury. Across the whole season log, 30+ point road dogs are 45-38 with +0.72 avg CLV, and the "agrees + both models" ones are 9-5.
- **Against:** Coppin is 2-7 and 0-6 on the road (a seven-game road skid). VCU is 5-2 and just won two close games in Maui. Coppin makes only 4.6 threes a game, so there's little to bring it back if it falls behind. A half-point move is weak confirmation. Big road dogs are 5-4-1 as best bets, against 4-2 for smaller spreads.
- **Venue:** Siegel Center, VCU's home floor. Not neutral.

---

## Logged but passing

**Market against:**
- **Western Illinois +37 at Indiana** (best +37.5 FanDuel −110; 6 PM): both models (Torvik −29.5, Hardwood −26.9), the biggest Torvik edge on the slate (7.5). The line moved toward Indiana (−36.5 → −37). WIU leading scorer Daivion Traylor has missed three games, and his status for tonight is unknown ([Inside the Hall](https://www.insidethehall.com/2026/12/02/game-10-iu-basketball-vs-western-illinois-preview/)). Indiana is 9-0. Pass.
- **UC Santa Barbara −9.5 at Cal St. Bakersfield** (best −8.5 DraftKings −111; 9:30 PM): Torvik only (−12.8). Hardwood (−10.5) is with the market, and the line has come down a point (10.5 → 9.5). UCSB is 7-0. No injuries listed ([Bang the Book](https://bangthebook.com/uc-santa-barbara-gauchos-vs-cal-state-bakersfield-roadrunners-prediction-2026-12-03/)).

**Flat (no line move):**
- **Cal Baptist +12.5 at UC San Diego** (BetRivers −110; 10:30 PM): Torvik only (−9.4, 3.1 edge). Hardwood (−10.5) is within 2. UCSD is 4-0 at home. No injury news ([Bang the Book](https://bangthebook.com/california-baptist-lancers-vs-uc-san-diego-tritons-prediction-2026-12-03/)).

**Hardwood-only edges (not picks):** Missouri St. +10, Wright St. −4, Northern Illinois +2 and Northern Arizona −1 (6+ each). Torvik is within 1.5 of the market on all four, and most lines moved against Hardwood's side.

---

## Notes

- **Unmatched team:** "N Colorado Bears" (Idaho at Northern Colorado, 8 PM) isn't projected. Suggested alias for `ALIASES` in `generate_cbb.py`: `'n colorado': 'Northern Colorado'`.
- **Neutral sites:** all four picked games are on the home team's floor. No changes to `neutral.json`.
- **Totals (tracking only):** Utah Valley at Long Beach St. is the one notable gap. Both models are over 143 (Torvik 150.1, Hardwood 152.9), with no tempo flag. Northern Illinois at Green Bay is similar but smaller on Torvik (+5.8).
- No tempo-outlier flags on today's slate.
