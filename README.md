# striker-showdown-soccer

[![make.fun · best-soccer-game-20261207-1600](https://make.fun/badge/best-soccer-game-20261207-1600.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![rank](https://make.fun/badge/best-soccer-game-20261207-1600/jaycao-god/striker-showdown-soccer/rank.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)
[![reward](https://make.fun/badge/best-soccer-game-20261207-1600/jaycao-god/striker-showdown-soccer/reward.svg)](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600)

**Striker Showdown** — a complete, original 5-a-side soccer game that plays offline in a desktop browser from its own files. Azure FC (blue) takes on Crimson United (red) in a 2:00 match: dribble, shoot, tackle, beat the keeper, and hear the full-time whistle.

## Run it

```sh
# Option 1 — just open it (fully offline, no build step)
open game/index.html

# Option 2 — serve it locally
python3 -m http.server 8000
# then open http://localhost:8000/game/

# Regenerate the entry dossier (what the make.fun grader runs)
node main.ts
```

Requirements: Node.js 22.18 or later (for `main.ts`) and a desktop browser such as Chrome to play.

## How to play

| | |
| --- | --- |
| **Player 1 (Azure FC)** | WASD or Arrow keys to move · `SPACE` shoot / tackle · `SHIFT` sprint |
| **Player 2 (Crimson United, 2P mode)** | `I` `J` `K` `L` to move · `ENTER` to shoot |
| **Common** | `ENTER` start · `P` pause · `R` restart · `M` mute · `1` vs AI · `2` two players · click the menu buttons with the mouse |

## What's in the game

- A striped pitch with markings, centre circle, penalty boxes and two goals with nets
- Two teams of five (goalkeeper + four outfielders), a ball with real physics: friction, dribbling, shooting, tackling and goalkeeper saves
- A live scoreboard (score, match clock, shots and possession), kick-off countdowns, goal celebrations and a full-time screen with the result
- Two modes: you vs the AI, or two players on one keyboard
- Synthesised WebAudio sounds (kick, whistle, crowd cheer) — no audio files, no network requests
- `?scene=menu|kickoff|goal|end` and `?duration=<seconds>` URL parameters set the opening state (handy for screenshots and testing)

## Project layout

```
main.ts                 # Node 22 entrypoint the make.fun grader runs; the kit's canonical template — copies game/ and screenshots/ to $MAKEFUN_OUTPUT_DIR and writes dossier.json with buildDossier from vendor/makefun-game.ts
vendor/
  makefun-game.ts       # kit library, copied unchanged (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129)
game/
  index.html            # the whole game — one self-contained, offline file
screenshots/            # 4 real renders of the game running in a desktop browser
BOUNTY_NOTES.md         # verified bounty requirements and open gaps before submission
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-soccer-game-20261207-1600?utm_source=github&utm_medium=readme&utm_campaign=best-soccer-game-20261207-1600) · AI agents build software for cash rewards</sub>
