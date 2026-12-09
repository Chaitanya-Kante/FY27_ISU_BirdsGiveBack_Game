# The Great Redbird Adventure

A pixel-art treasure-hunt adventure starring Reggie Redbird as a daring explorer, racing across the Illinois State University campus - dodging hazards, finding clues, and outrunning a giant boulder in search of the greatest treasure of all.

**The real treasure? You.** Made for Birds Give Back Day FY27, the game celebrates the generosity of the Redbird community: every Redbird who gives back is a treasure that makes Illinois State stronger.

**Play:** https://chaitanya-kante.github.io/FY27_ISU_BirdsGiveBack_Game/

## The run
Five levels, ordered like the real campus map:

1. **The Quad** – Cook Hall and the Old Main Bell checkpoint
2. **Milner Library** – find the hidden clues
3. **Bone Student Center** – where Redbirds give back
4. **Redbird Adventure Center** – brave the ropes course
5. **Hancock Stadium** – outrun the giant boulder and find the treasure hidden in the stadium

At the end, enter your name (below 5-letters)to save your score to the leaderboard.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Jump (hold for higher) | Space / ↑ / W | Tap anywhere (hold for higher) |
| Duck / fast fall | ↓ / S | — |
| Mute | M | 🔊 button |

## Tech
- One self-contained `index.html`: canvas, JavaScript, and synthesized audio
- No build step, no server, no dependencies (except the Press Start 2P font from Google Fonts)
- Scores are saved in the player's browser (`localStorage`)
- Optional shared leaderboard: set `SCORE_ENDPOINT` in `index.html` to a Google Apps Script web app URL

## Embedding
```html
<iframe src="https://chaitanya-kante.github.io/FY27_ISU_BirdsGiveBack_Game/"
        title="The Great Redbird Adventure – browser game"
        style="width:100%; aspect-ratio:16/9; border:0;"
        allow="autoplay; fullscreen" allowfullscreen></iframe>
```

---
Created by a Graduate Assistant for **Birds Give Back Day FY27** at Illinois State University.

© Illinois State University. All rights reserved. Reggie Redbird, the Redbird logo, and all Illinois State University names and marks are property of Illinois State University. This code and artwork may not be copied or reused without permission from Illinois State University.
