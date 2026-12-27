# CBB — Sunday, Dec 27, 2026

**No plays today.** The Odds API has no D1 games tipping today. The holiday break runs through today, and the slate restarts Monday.

**Best bet: none today. There's no slate.** Best-bet record: **17-16-2** ([ledger](best_bets.md)).

*Every pick is still a paper trade. The "agrees" bucket we play is 89-86-7 overall (avg CLV +0.13, 23.6% beat the close), so the record doesn't support real money yet. **Ratings are about 74 hours old.** The Torvik CSV was last uploaded 8:29 AM ET Dec 24. Monday has a real slate, so please upload a fresh CSV before Monday's 10:45 AM picks run. The picks run [finished cleanly](https://github.com/zcathey/MLB-totals/actions/runs/52132493822).*

---

## Yesterday (Dec 26)

There were no games, no logged picks and no best bet, so there's nothing to grade. The ledger has no pending rows.

**Running record (Torvik log), unchanged**

| Bucket | W-L-P | Avg CLV | Beat close |
|---|---|---|---|
| All | 360-325-12 | +0.27 | 32.8% |
| Agrees | 89-86-7 | +0.13 | 23.6% |
| Against | 150-154-3 | +0.23 | 29.9% |
| Flat | 121-85-2 | +0.45 | 45.2% |

Side logs, for comparison: Hardwood 416-404-16 (+0.13 CLV), Torvik ×1.2 53-55-4 (+0.01).

---

## Today's card

No games. The feed has 16 events, and the 11 shown on the slate all tip Monday (Dec 28) or later, so nothing was logged.

**Monday preview (not logged yet, and the ratings are stale).** These are Torvik's 3+ point edges on Monday's lines as of this morning. Every one has an unmoved line (open = current), so none is "agrees" yet:

| Game | Market | Torvik | Edge |
|---|---|---|---|
| Louisiana Monroe at Oklahoma | OKLA −25.5 | −19.0 | 6.5 (ULM) |
| Jackson St. at Mississippi | MISS −34.5 | −28.4 | 6.1 (JKST) |
| West Florida at Tarleton St. | TARL −7.5 | −11.9 | 4.4 (TARL) |
| Gardner Webb at Kentucky | UK −30.5 | −26.5 | 4.0 (GWEB) |

Three of the four are 25+ point road dogs, which has been the model's weak spot. Hardwood agrees on Oklahoma (−18.8) and Kentucky (−25.7) but not on Ole Miss (−34.0) or Tarleton St. (−8.4). West Florida at Tarleton St. is the only shorter spread. Monday's 10:45 AM picks run will re-check all of these with Monday-morning lines and, ideally, fresh ratings.

---

## Logged but passing

None.

---

## Notes

- **Data:** The picks run [succeeded](https://github.com/zcathey/MLB-totals/actions/runs/52132493822). Lines status is ok (16 events).
- **Unmatched team: `Miss Valley St Delta Devils`** (at Texas Tech, Monday). Suggested alias for `ALIASES` in `generate_cbb.py`: `'miss valley st': 'Mississippi Valley St.'`. The matcher uses prefix matching, so this also covers the mascot. I didn't edit the script. Until it's added, that game won't get a projection.
- **Duplicate picks runs:** Two `picks` runs fired today, 33 seconds apart (15:46:27 and 15:47:00 UTC). This task dispatched the first one. The same thing happened Dec 26 (15:46 and 15:47), which corrects yesterday's note that only one fired. Something else is also dispatching `picks` at 10:45, probably another scheduled task. Turning that one off would save about 3 Odds API credits a day.
- **Odds API credits: 48 left** (64 at yesterday's picks run). With four runs a day, the key is using roughly 15-20 credits a day, so it could run dry around **Dec 29-30**, just as conference play starts. Topping up the key, or dropping the duplicate run, would keep closing lines and CLV intact.
- **Ratings:** The Torvik CSV is about 74 hours old (status `cached`). Upload a fresh one before Monday's picks run.
- **Neutral sites:** No changes to `neutral.json`.
- **Totals (tracking only):** Nothing tips today. On Monday's board, Charleston Southern at Old Dominion shows the largest gap (Torvik 4.7 under 144.5), which isn't unusual.
