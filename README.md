# Match Replay Preview

A very early preview of a post-match coaching tool: a 2D map replay of one match that stops at each of a player's
deaths and good plays, explains what went wrong, and asks for feedback.

**Open the preview:** https://match-replay-preview.vercel.app/ (opens the video review; the 2D map replay is at `replay.html`)

- It shows **one sample match from 2021** (a public sample API response) with every player anonymized.
- Positions are exact at each kill and interpolated in between.
- **Video review of a real match:** `review.html` reviews one of the developer's own matches with a highlight clip
  for every moment. It uses agent names only; the video is an unlisted YouTube upload with player names blurred.
- Feedback form at the bottom of the page.

This repo holds only the static page (`replay.html`, `data.js`). The analysis code that produces `data.js` is not
included.

Early prototype by an independent developer. Not affiliated with or endorsed by Riot Games. VALORANT and Riot Games
are trademarks or registered trademarks of Riot Games, Inc. Map images are loaded from valorant-api.com.
