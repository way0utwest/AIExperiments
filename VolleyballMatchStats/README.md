# Volleyball Match Stats

Open `volleyball-match-stats.html` in a browser (built for iPad). 12 players, each with four sections:

- **Serve** (top left): tap "Server", then 0–4 to record the serve value.
- **Serve receive** (top right): 0–3 pass rating.
- **Attack** (bottom left): A (attempt), K (kill), E (error). Hitting % = (K − E) / A.
- **Defense** (bottom right): D (dig), DE (dig error).

Under the four sections is a row of Assist, Net, BHE, BA, BK and BE buttons (counted, exported as `otherTotals`).

Each player has an Undo that removes their most recent entry. Stats persist in the browser until Reset; export to JSON.
