# CBB — Wednesday, Dec 30, 2026

**No plays today.** The Odds API key is out of credits, so there are no lines to compare the model against.

**Best bet: none today.** There's no market line to bet against. Best-bet record: **17-18-2** ([ledger](best_bets.md)).

*⚠️ **Odds API is down: `lines.status` is "error 401" with 0 credits left.** This morning's open run and today's picks run ([run](https://github.com/zcathey/MLB-totals/actions/runs/52784104336), which finished "success") both came back with 0 events. No games are on the slate, and no picks were logged. Last night's 6:15 PM late run had no lines either. Ratings are fresh (uploaded 9:13 AM ET today), so the model side is fine. Every pick is still a paper trade.*

---

## Yesterday (Dec 29)

**Best bet: Bethune-Cookman +23.5 at Cincinnati, L.** Cincinnati won 94-59, by 35. That's another 20+ road dog that got run over. Best-bet record is now **17-18-2**.

**Logged picks: 11-12 (1 ungraded).** CLV was 0.0 on every pick because the late run had no lines. The "close" is just the 10:45 AM snapshot, so yesterday's CLV tells us nothing.

**The plays ("agrees"): 3-3**

| Pick | Final (away-home) | Margin | Result |
|---|---|---|---|
| **Bethune-Cookman +23.5** | 59-94 | −35 | L |
| UTRGV +22.5 | 67-84 | −17 | W |
| Samford +25.5 | 64-82 | −18 | W |
| TAMU-CC +34.5 | 58-95 | −37 | L |
| East Texas A&M +36 (lean) | 66-97 | −31 | W |
| Morgan St. +39 (lean) | 56-109 | −53 | L |

- The two smallest-edge plays (UTRGV, Samford) covered comfortably. The best bet and the biggest edge (TAMU-CC, 9.0) both lost by 35+.
- **Market against: 4-6, 1 ungraded.** LIU +41.5, FDU +27.5, Seattle +28 and Lamar +19.5 won. New Orleans +38 at Kansas isn't graded (see Notes).
- **Flat: 4-3.** Radford, Omaha, Oral Roberts and Alcorn St. covered. New Hampshire lost by 56 as a 36.5-point dog.
- Side logs: Hardwood went 11-15. Torvik ×1.2 went 3-7 (Kansas −38 is ungraded).

**Running record (Torvik log)**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 372-341-12 | +0.26 | 31.5% |
| Agrees | 92-91-7 | +0.12 | 22.6% |
| Against | 155-162-3 | +0.22 | 28.6% |
| Flat | 125-88-2 | +0.44 | 43.7% |

"Agrees" is 49-62-7 in December. The bucket we actually play is below break-even this month, so this is still not a real-money record. Side logs: Hardwood 429-421-16 (+0.12 CLV), Torvik ×1.2 57-64-4 (+0.00). The CLV and beat-close numbers will keep sliding toward zero for as long as there are no closing lines.

---

## Today's card

No plays today. Today's runs got no odds data, so `data.json` has 0 games and the model had nothing to project against. I skipped the injury and neutral-site research because there's nothing to vet.

---

## Logged but passing

None. Nothing was logged today.

---

## Notes

- **Odds API key: out of credits (HTTP 401, 0 remaining).** Yesterday's write-up warned this would happen. Effects:
  - No lines, picks, openers or closers until the key is topped up or replaced (`ODDS_API_KEY` repo secret, shared with the MLB page).
  - Picks are only logged by a picks-mode run on game day. If you top up the key before tonight's tips, a manual dispatch with `mode=picks` will log today's slate. Otherwise today is a blank day in the log.
  - CLV for Dec 29 evening games is 0 by construction. The Dec 29 closing lines in `closers.json` are the 10:45 AM snapshot, and the ledger's "Close" column for the best bet (CIN −22.5) is that snapshot too.
- **Ungraded: New Orleans +38 at Kansas (Dec 29, market-against pass).** Hardwood has no rating for New Orleans, so the game isn't in the ESPN D1 games file the grader reads first. The fallback, The Odds API scores feed, is down. I couldn't find the final with a web search either. It should grade on its own once the key works, or it can be filled in by hand.
- **Duplicate picks run again.** A second `picks` run fired at 10:47 AM ET, 56 seconds after this task's run (run 52784270771). With 0 credits it costs nothing today, but it will burn about 4-7 credits a day once the key is topped up. Some other scheduled task is still dispatching at 10:45.
- **Unmatched teams:** none today, because there were no games to match.
- **Neutral sites:** no changes to `neutral.json`.
- **Totals:** nothing to track without market totals.
