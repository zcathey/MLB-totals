# CBB — Friday, Jan 1, 2027

**No plays today.** Torvik logged 2 picks on a 12-game New Year's Day slate, and the line has moved against both.

**Best bet: none today.** There's no play where the model and the market agree. Best-bet record: **17-20-2** ([ledger](best_bets.md)).

*The Odds API is back: `lines.status` is "ok" with 488 credits left, and today's picks run ([run 53160912817](https://github.com/zcathey/MLB-totals/actions/runs/53160912817)) succeeded and logged both picks. ⚠️ **The ratings are about 50 hours old.** The CSV was uploaded 9:13 AM ET Dec 30 (`ratings.updated`), so a fresh Torvik upload would help before tomorrow's bigger Saturday slate. **Update 1:40 PM ET:** Zach uploaded fresh ratings (through Dec 31 games). I re-projected today's slate with them, and nothing changes: the same two picks, with edges within 0.1 point, and no new plays. Every pick is still a paper trade.*

---

## Yesterday (Dec 31)

**Best bet: Cornell +32.5 at Gonzaga, L.** Gonzaga won **112-66**, by 46, so it missed the cover by 13.5. There's no closing line because the API was down. Best-bet record is now **17-20-2**. Best bets of 20+ points are now 10-11-1, and the last three (Bethune-Cookman, New Haven, Cornell) all lost by 35 or more. That's the weak spot the rules already warn about, and it keeps showing up.

**Logged picks: none.** The Odds API was out of credits on Dec 31, so nothing entered the log. For reference, the unlogged passes from yesterday's write-up, using ESPN finals:

| Game | Pass/lean | Final | Would've |
|---|---|---|---|
| Marquette +1.5 at Creighton | market against | CREI 91-81 | L (pass helped) |
| UL Monroe +15.5 at ODU | market against | ODU 68-61 | W (pass cost) |
| James Madison −3.5 | near miss | JMU 96-93 | L by 0.5 |
| UCSB −8.5 at Cal Baptist | Hardwood only | UCSB 64-57 | L |

**Late grade:** New Orleans +38 at Kansas (Dec 29, market against) is now graded **W** from the Odds API scores feed. That moved "against" to 156-162-3.

**Running record (Torvik log)**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 373-341-12 | +0.26 | 31.5% |
| Agrees | 92-91-7 | +0.12 | 22.6% |
| Against | 156-162-3 | +0.22 | 28.6% |
| Flat | 125-88-2 | +0.44 | 43.7% |

In December, "agrees" went 49-62-7, "against" 65-72-2 and "flat" 31-31-1. The bucket we actually play ran below break-even for the month, and its CLV is the weakest of the three. Side logs: Hardwood 429-421-16 (+0.12 CLV), where picks both models share are 203-172-7 (+0.32). Torvik ×1.2 is 57-65-4 (+0.00).

---

## Today's card

No plays. Both Torvik picks have the market moving against them:

| Pick | Best line | Tip (ET) | Torvik / HW edge | Move |
|---|---|---|---|---|
| Canisius +13.5 at Marist | +13.5 (DraftKings −113) | 2:00 PM | 4.2 / 1.8 | MAR −12.5 → −13.5 |
| Belmont +2 vs UIC | +2 (Pinnacle −118) | 5:00 PM | 3.9 / 4.4 | +1 → +2 |

---

## Logged but passing

- **Belmont +2 vs Illinois Chicago.** Both models have Belmont a small favorite (Torvik −1.9, Hardwood −2.4), but the market opened Belmont +1 and drifted to +2. It's logged as "against" in both the Torvik and Hardwood logs. It's an MVC game at Belmont, not a neutral site. I found no current injury news for either team. That means none found, not confirmed healthy. The move is only a point, so this is close to "flat". But under the rules it's a pass, and the Torvik ×1.2 shadow model also shows only 3.7.
- **Canisius +13.5 at Marist.** It's a Torvik-only edge (Hardwood has Marist −11.7, much closer to the market), and the line moved a point toward Marist. Canisius is Torvik #359 of 365, so the model is projecting near the bottom of the ratings. I found no current injury news. Pass.
- **Near misses:** UNC Asheville at USC Upstate (Torvik 2.2, line moved half a point toward Torvik's side), Charleston Southern at Longwood (Torvik 2.6, flat). Neither is a play.
- **Tempo flags:** Iona at Siena (Siena tempo outlier, 78). No edge there anyway.

---

## Notes

- **⚠️ WVU at Kansas tomorrow is being projected as a neutral-site game, and it isn't.** It's at [Allen Fieldhouse](https://www.sportbusy.com/games/ncaam/14526561-west-virginia-mountaineers-at-kansas-jayhawks-2027-01-02/) (1:30 PM ET Jan 2). The flag comes from `neutral.json`: their November tournament meeting (`["Kansas", "West Virginia"]` under 2026-11-20) matches **any** Kansas–WVU game, because `neutral_pairs` in `generate_cbb.py` ignores the date key. As a result, the page shows WVU +8.5 as a 4.7-point Torvik edge (7.3 for Hardwood). With 3 points of home court it's about 1.7, so it's not a pick. **If this isn't fixed before tomorrow's 10:45 picks run, that run will log WVU +8.5 as a pick.** Suggested fix: build `neutral_pairs` as `(date, away, home)` and compare against the game's ET date (and the day before, like the ESPN check). I didn't edit the script or remove the November entry. No past logged pick was affected (I checked both logs). Other November pairings will come up again in conference play, so this matters beyond tomorrow.
- **Duplicate picks run again:** a second `picks` run started at 10:47 AM ET ([run 53161041903](https://github.com/zcathey/MLB-totals/actions/runs/53161041903)), a minute after this task's run. With the key working again, that burns about 4 extra credits a day. Another scheduled task still seems to be dispatching at 10:45.
- **Suggested alias (still open):** ESPN lists New Orleans as **"LSU New Orleans"** (19 games in `games.json` → `unmatched`). Add `'lsu new orleans': 'New Orleans'` to `ALIASES` in `generate_cbb.py` so Hardwood can rate New Orleans and its games can grade from ESPN. The other unmatched ESPN names are non-D1 schools. Today's lines had no unmatched teams.
- **Neutral sites:** none on today's slate. No changes to `neutral.json`.
- **Totals (tracking only):** **Niagara at Sacred Heart** stands out. The market total is 154, Torvik has 160.8 and Hardwood 165.6, so both models are 6.8+ over, with no tempo flag and a 6-point spread. That's a large gap for both models at once, worth watching in the BOTH AGREE tracker, but it isn't a pick.
