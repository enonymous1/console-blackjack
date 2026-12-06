# Screenshots

Real terminal captures of the game running — not mockups. The
shuffle is random, so the exact cards differ on every run; re-take
these only if the console UI changes.

| File | What it shows | How it was produced |
| --- | --- | --- |
| `gameplay.png` | A hand in progress: dealer's second card hidden (`??`), player on 12, hit/stand prompt | `dotnet run --project src/Blackjack`, menu option `1`, captured at the hit/stand prompt |
| `deck-display.png` | Menu option 2: a shuffled 52-card deck in four rows of thirteen, hearts and diamonds in red | `dotnet run --project src/Blackjack`, menu option `2` |

Captured 2026-12-06 against commit `257fdfa` in a dark terminal
(100-column pty, DejaVu Sans Mono). Suit glyphs and red cards only
render on a real UTF-8 colour terminal; piped output is plain text
by design.
