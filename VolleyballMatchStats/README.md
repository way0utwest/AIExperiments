# Volleyball Match Stats

Open `volleyball-match-stats.html` in a browser (built for iPad). 13 players, each with four sections:

- **Serve** (top left): buttons 0–3 plus A (an ace, recorded as a 4 and included in the average).
- **Serve receive** (top right): 0–3 pass rating.
- **Attack** (bottom left): A (attempt), K (kill), E (error). Total attempts = A + K + E, and hitting % = (K − E) / total attempts.
- **Defense** (bottom right): D (dig), DE (dig error).

Under the four sections is a row of Assist, Net, BHE, BA, BK and BE buttons (counted, exported as `otherTotals`).

Each player has an Undo that removes their most recent entry. Stats persist in the browser until Reset; export to JSON.
