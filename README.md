# Reggie's Wild West Adventure

A pixel-art treasure-hunt adventure starring Reggie Redbird as a daring explorer, racing across the Illinois State University campus — dodging hazards, finding clues, and outrunning a giant boulder in search of the greatest treasure of all.

**The treasure? Our donors.** Made for Birds Give Back Day FY27, the game celebrates the generosity of the Redbird community: every gift is a treasure that makes Illinois State stronger.

**Play:** https://YOUR-USERNAME.github.io/reggie-wild-west/

## The run
Five levels, ordered like the real campus map:

1. **The Quad** – Cook Hall and the Old Main Bell checkpoint
2. **Milner Library** – find the hidden clues
3. **Bone Student Center** – stock up on supplies
4. **Redbird Adventure Center** – ropes course out west
5. **Hancock Stadium** – outrun the giant boulder, then the rodeo finale

At the end, enter a 5-letter word to save your score to the leaderboard.

## Controls
| Action | Keyboard | Touch |
|---|---|---|
| Jump (hold for higher) | Space / ↑ / W | Tap or ▲ JUMP |
| Duck / fast fall | ↓ / S | ▼ DUCK |
| Mute | M | 🔊 button |

## Tech
- One self-contained `index.html`: canvas, JavaScript, and synthesized audio
- No build step, no server, no dependencies (except the Press Start 2P font from Google Fonts)
- Scores are saved in the player's browser (`localStorage`)
- Optional shared leaderboard: set `SCORE_ENDPOINT` in `index.html` to a Google Apps Script web app URL

## Embedding
```html
<iframe src="https://YOUR-USERNAME.github.io/reggie-wild-west/"
        title="Reggie's Wild West Adventure – browser game"
        style="width:100%; aspect-ratio:16/9; border:0;"
        allow="autoplay; fullscreen" allowfullscreen></iframe>
```

---
Created by a Graduate Assistant for **Birds Give Back Day FY27** at Illinois State University.

© Illinois State University. All rights reserved. Reggie Redbird, the Redbird logo, and all Illinois State University names and marks are property of Illinois State University. This code and artwork may not be copied or reused without permission from Illinois State University.
