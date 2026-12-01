# Night Lanes

A top-down traffic-dodging driving game that runs in a single HTML file. No build step, no dependencies, no server.

## Run it

Open `night-lanes.html` in any modern browser. You can also host it as-is on any static site.

The title font (Bungee) loads from Google Fonts. Offline, the game still works and falls back to a system font.

## How to play

Drive up a four-lane highway and avoid the other vehicles. You score points for distance, and the road gets faster the longer you last. A crash ends the run.

Watch for **orange blinkers**. A car that flashes its blinker is about to change lanes.

### Controls

| Input | Action |
| --- | --- |
| Steering slider (under the road) | Drag to steer continuously |
| Hold ← → or A D | Fine sideways steering |
| Tap left or right side of the road | Jump one lane |
| Space or Enter | Start or retry from an end screen |
| Esc or the ← Back button | Leave the game and return home |

## Modes

- **Free drive:** Endless. Difficulty ramps up with distance. Your best score is saved.
- **Levels:** Five levels, each with a score goal, a progress bar, and its own roadside color. Each level starts faster and busier than the last. Clearing a level unlocks the next.

## Traffic

- Five vehicle types: sedans, vans, trucks, buses, and motorbikes. Bigger ones are slower; bikes are fastest.
- Traffic arrives in rows of one or two vehicles, so there is always an open path. Neighboring rows are generated so that open lanes line up and you never need more than a one-lane shift.
- Cars sometimes change lanes after signalling. A lane change only happens if it keeps the road passable and can finish before the car reaches you.

## Garage and settings

**Garage**
- Car style: sedan, coupe, van, or pickup (cosmetic only; the hitbox is the same for all)
- Color: eight swatches or any custom color
- Optional racing stripe

**Settings**
- Difficulty: Easy, Normal, Hard
- Road style: Night, Dusk, Desert, Neon (Free drive; levels keep their own roadside color)
- Volume and engine sound on/off
- Keyboard steering speed

Choices, your Free drive best score, and unlocked levels are saved in the browser's local storage. If storage is blocked, the game still works but won't remember anything.

## Sound

All audio is generated in the browser with the Web Audio API: an engine hum that follows your speed, blinker ticks, a crash, a start beep, and a level-complete jingle. Browsers only allow audio after you interact with the page, so sound starts when you press a start button. Use the Sound button in the top bar to mute.

## Tweaking the game

Everything lives in the `<script>` at the bottom of `night-lanes.html`. Useful values to change:

| Name | What it controls |
| --- | --- |
| `LV` | Level goals, start/end speeds, difficulty, roadside color |
| `TYPES` | Vehicle sizes, how common each is, and speed ranges |
| `DF` | Speed and gap multipliers for Easy, Normal, Hard |
| `THEMES` | Road style colors |
| `gapPx()` | Minimum distance between rows of traffic |
| `curSpeed()` | How road speed grows in Free drive |

## Notes

- Built with plain HTML, CSS, JavaScript, and a `<canvas>`.
- Supports light and dark page themes and touch input.
- Uses `CanvasRenderingContext2D.roundRect`, so use a reasonably recent browser.
