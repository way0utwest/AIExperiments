# Project Plan: Add a 13th Player

## Finding

`volleyball-match-stats.html` already has 13 slots. `load()` builds `Array.from({length: 13}, ...)` and the comment on `INITIAL_PLAYERS` says "up to 13 names". Only 12 names are listed, so the 13th card shows as "Player 13". This is mostly a data change plus doc cleanup, not a code change.

## Steps

1. **Name: Maddie.** Steve gave Sienna, but Sienna is already on the roster (6th). Per Steve, use Maddie instead. Sienna stays where she is.
2. **Add the name.** Append `'Maddie'` to `INITIAL_PLAYERS` (line ~73-76 of `volleyball-match-stats.html`).
3. **Check the layout.** The grid is 3 columns (2 under 800px, 1 under 520px). 13 cards leaves one orphan card on the last row at 3 columns. Check on iPad portrait and landscape. Optional: leave it as is, or span the last card.
4. **Update the README.** Change "12 players" to "13 players" in `README.md`.
5. **Check `match-summary.html`.** It matches players by name, so it needs no change. Confirm that old 12-player JSON exports still load next to new 13-player ones.

## Risks

- **Saved stats get wiped.** The roster is stored as `ROSTER_SIG`, a JSON string of `INITIAL_PLAYERS`. Changing the list rebuilds the roster and clears stored stats. Do this between matches, after exporting any in-progress set with Export.
- **Renamed players.** Names edited in the browser are lost on the same rebuild. Put final names in `INITIAL_PLAYERS`.
- **Name mismatch in the summary.** Spelling must match across exports, or `match-summary.html` will treat the player as a different person.

## Test

1. Open the page in a fresh browser profile, or clear localStorage. Confirm 13 cards with the new name on the last one.
2. Tap every button type on player 13 (Serve, Receive, Attack, Defense, Extras, Undo). Confirm the stats update.
3. Reload. Confirm player 13's stats persist.
4. Export. Confirm the JSON has 13 entries in `players`.
5. Load that export in `match-summary.html`. Confirm player 13 shows in the Players table and the totals are correct.
6. Press Reset Stats. Confirm player 13 is cleared and the name is kept.

## Effort

About 10 minutes. One line in the HTML, one line in the README, plus testing.

## Open Questions

- Confirm: Maddie is added as the 13th and Sienna stays (not Maddie replacing Sienna).
- Is the orphan card on the last grid row acceptable?
