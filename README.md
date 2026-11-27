# Night Runner

An arcade-style racing game in a single HTML file. Pseudo-3D road, synthwave sunset, curving highway and traffic to dodge. No build step, no dependencies.

## Run it

Open `race-game.html` in any modern browser (Chrome, Edge, Firefox, Safari, desktop or mobile). That's it.

The "Press Start 2P" font loads from Google Fonts. If you're offline, the game falls back to a system monospace font and works the same.

## How to play

Race against the clock. You start with 40 seconds. Keep your speed up, weave through traffic and reach checkpoints to add time. When the timer hits zero, the run ends and your distance becomes your score.

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer left | Left arrow or A | LEFT button |
| Steer right | Right arrow or D | RIGHT button |
| Brake | Down arrow or S | BRAKE button |
| Start / restart | Enter or Space | Tap the screen |
| Mute engine sound | M | n/a |

The car accelerates automatically. Release the brake to speed up again.

### Rules

- **Checkpoints:** every 4,500 distance units adds 12 seconds.
- **Crashes:** hitting a car costs 3 seconds, cuts your speed to a quarter and gives you about 1.6 seconds of invulnerability (the car flickers).
- **Off-road:** driving on the grass caps your speed at about 140.
- **Curves:** bends push your car toward the outside edge. Steer into them.
- **Traffic:** cars get more frequent the further you go.
- **Score:** distance travelled divided by 10. Your high score is saved in the browser (`localStorage`, key `nr-hi`).

## How it works

- Rendered on a 640x400 canvas and scaled up with pixelated filtering for the retro look.
- The road is drawn one pixel row at a time. Each row is projected from distance, which gives the pseudo-3D perspective, striped grass, rumble strips and lane dashes. Curves offset the road centre with depth.
- Cars are vector-drawn on the canvas (gradients, glass, tail lights, wing) and scaled by depth. Traffic has varied colours, heights and spoilers.
- Engine sound and crash effects use the Web Audio API. Audio starts after your first input, as browsers require.
- Mountains and the sun scroll with the road's heading for a simple parallax.

## Tweaking the game

All the tuning lives near the top of the script in `race-game.html`:

| What | Where |
| --- | --- |
| Top speed | `MAXV` (default 420) |
| Starting time | `time=40` in `start()` |
| Checkpoint distance and bonus | `nextCP+=4500`, `time+=12` in `update()` |
| Crash penalty | `time-=3` in the collision check |
| Traffic density | `spawnT` formula in `update()` |
| Road curves | `bendAt()` |
| Car colours | `COLS` |
| Lane positions | `LANES` |

## Files

```
race-game.html   the whole game (HTML, CSS and JavaScript)
README.md        this file
```

## Ideas for next steps

- Nitro boost
- Multiple tracks or day/night themes
- Roadside objects (palms, signs, tunnels)
- Online leaderboard
- Gamepad support
