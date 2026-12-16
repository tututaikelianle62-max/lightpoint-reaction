# LIGHTPOINT REACTION — 60-Second Booth Challenge

A reaction game built for an expo booth: lights flare up on a 6×4 grid, and you tap them
before their shrinking ring closes. One big START button, a 60-second run, an S/A/B/C/D rank,
and a local top-5 leaderboard that turns strangers into rivals on the same machine.

**One self-contained HTML file. No build step, no server, no network, no assets.**
It runs offline on any laptop, tablet, or phone at the booth — even on bad venue Wi-Fi.

![Title screen](screenshot-title.png)
![Gameplay](screenshot-gameplay.png)

## How to play

Open `index.html` in any modern browser and press **START**.

| Light | Points | Notes |
|---|---|---|
| Cyan | 100 | The standard light |
| Violet | 150 | Smaller, fades faster |
| Gold | 300 | Rare, gone in about a second |
| Red ✕ | −150 and −3s | A decoy — never tap it. Letting it fade is correct play |

- **Speed bonus:** the earlier you tap, the more you earn — up to +50% of the light's value.
- **Combo multiplier:** every 8 consecutive hits raises the multiplier, up to ×5.
  A miss, an expired light, or a red decoy breaks the combo.
- **5 levels**, one every 12 seconds: lights spawn faster, more appear at once, and they fade sooner.
- **Ranks:** S ≥ 20,000 · A ≥ 14,000 · B ≥ 9,000 · C ≥ 4,500 · D below that.
- After the run, save your name to the booth leaderboard (stored locally in the browser).

## Controls

- **Mouse / touch:** tap the lit points.
- **Keyboard:** arrow keys or WASD move the cursor ring, SPACE taps, P pauses.
- The game auto-pauses if the tab loses focus, so a player who walks away mid-run
  does not ruin the next person's turn.

## Tech

- Canvas 2D rendering with device-pixel-ratio scaling: glowing orbs with shrinking
  lifetime rings, particle bursts, shockwave rings, floating score text, screen shake
  and a red flash on decoy hits.
- WebAudio synthesized sound effects — hit pitch rises with your combo — zero audio files.
- Responsive layout: 16:9 stage on desktop, taller 4:5 stage on portrait phones,
  pointer events with `touch-action: none`.
- Built-in self-test: open `index.html?autotest=1` to run 17 assertions covering scoring,
  the speed bonus, combo multiplier and cap, the red-decoy penalty, expiry rules,
  pause freeze, difficulty progression, ranks, restart, and the leaderboard.

## Demo

`demo.mp4` (56 seconds) shows the title screen, a full run, the S-rank results screen,
saving to the leaderboard, and starting a rematch, with burned-in English captions.
