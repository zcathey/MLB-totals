# CBB — Friday, Dec 25, 2026

**No plays today.** It's Christmas Day. The Odds API has no D1 games tipping today or tomorrow.

**Best bet: none today. There's no slate.** Best-bet record: **17-16-2** ([ledger](best_bets.md)).

*Every pick is still a paper trade. The "agrees" bucket we play is 46-57-7 in December (avg CLV +0.09), so the record doesn't support real money yet. Ratings are about 26 hours old (Torvik CSV updated 8:29 AM ET Dec 24), inside the 30-hour window. The picks run finished cleanly.*

---

## Yesterday (Dec 24)

No games, no logged picks and no best bet, so nothing to grade. The ledger has no pending rows.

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

No games. The picks run saw 5 events in The Odds API feed. All of them tip more than 40 hours out, so none are on today's slate and nothing was logged.

---

## Logged but passing

None.

---

## Notes

- **Data:** The picks run [succeeded](https://github.com/zcathey/MLB-totals/actions/runs/51809380149). Lines status is ok (5 events). There are no unmatched team names.
- **Duplicate run again:** a second `picks` run ([51809466997](https://github.com/zcathey/MLB-totals/actions/runs/51809466997)) started 41 seconds after this one. It fetched lines, then failed at the push step on a rebase conflict, so it changed nothing. It still spent 4 Odds API credits.
- **Odds API credits: about 80 left** (84 after this run, 80 after the duplicate). That's down from 104 yesterday, with almost no games on the board. At roughly 20 a day, that's about 4 days, so credits could run out around Dec 29, just as the slate fills back in. Finding and turning off the duplicate `picks` dispatch would save about 4 a run. Topping up the key before conference play would also help.
- **Neutral sites:** No changes to `neutral.json`.
- **Totals (tracking only):** Nothing to track today.
