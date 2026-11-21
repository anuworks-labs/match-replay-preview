# Match Replay Preview

A very early preview of a post-match coaching tool: a 2D map replay of one match that stops at each of a player's
deaths and good plays, explains what went wrong, and asks for feedback.

**Open the preview:** https://anuworks-labs.github.io/match-replay-preview/

- It shows **one sample match from 2021** (a public sample API response) with every player anonymized.
- Positions are exact at each kill and interpolated in between.
- Video-style previews are on the way.
- Feedback form at the bottom of the page.

This repo holds only the static page (`replay.html`, `data.js`). The analysis code that produces `data.js` is not
included.

Early prototype by an independent developer. Not affiliated with or endorsed by Riot Games. VALORANT and Riot Games
are trademarks or registered trademarks of Riot Games, Inc. Map images are loaded from valorant-api.com.
