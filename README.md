# Suto (সুতো)

**A loom in your browser.** Write a few short rules, watch a Jamdani-style pattern appear, and click any thread to see the rule that made it.

*Suto* means "thread" in Bangla.

[![Suto demo: dragging dials, changing colours, tracing a thread and making a chart](media/suto-demo.gif)](media/suto-demo.mp4)

*The clip above has no sound. [Open the full video](media/suto-demo.mp4) for sound and better quality (45 seconds).*

## Why I made it

Jamdani is Bangladesh's famous handwoven cloth. Its patterns are added by hand, thread by thread, so trying a new idea is slow. Suto lets you explore ideas on screen first: change one number and the whole cloth redraws.

The patterns come from plain geometry, not an image generator. That means every thread has a reason, and you can ask what it is.

## What you can do

- **Try ideas:** drag a dial to change petal size, spacing and more.
- **Find a palette:** switch between ten cloth colours in one click.
- **Change the layout:** start from Butidar (scattered), Tercha (diagonal), Jhalar (net) or Anchal (a sari's end piece).
- **Trace a thread:** click it to see which line drew it and which line placed it.
- **Watch it weave:** press **Weave it** to build the cloth row by row.
- **Export:** save a numbered chart, a row-by-row thread list, a halftone picture or your rules.

| Dots | Cloth | Chart |
|---|---|---|
| ![Halftone dot view](media/dots.png) | ![Woven cloth view](media/cloth.png) | ![Numbered chart view](media/chart.png) |

## Run it

There is nothing to install or build.

1. Click **Code → Download ZIP** on this page and unzip it, or clone it:
   ```bash
   git clone https://github.com/Hasibur-sun/Suto-.git
   ```
2. Open `index.html` in a modern browser.

The lettering loads from Google Fonts. Without internet the app still works, in plainer fonts.

## How to use it

1. **Pick a layout** to start from.
2. **Drag the dials** and choose a cloth colour.
3. **Edit the rules** in the box. The cloth updates as you type, and mistakes are explained by line number.
4. **Click a thread** to find the rule behind it. The arrow keys move one thread at a time.
5. **Switch views** between Dots, Cloth and Chart.
6. **Save** the chart, thread list, picture or rules. **Open rules** loads a saved rules file again.

Undo with `Ctrl+Z` and redo with `Ctrl+Y` (`Cmd` on a Mac). Your last design is remembered in your browser.

## Write your first pattern

Paste this into the rules box:

```text
cloth 81 81
ground rust
dial size 4 2..7

motif flower
  diamond size/2 0 -size
  turn
  thread gold
  diamond 1

rail 2
inside 5 3 3
scatter flower every 20 by 20 drop 10
```

- `cloth` sets the threads across and rows down.
- `dial` makes a slider: its name, starting value and range.
- `motif` starts a shape. The indented lines draw it around the centre point, `0 0`.
- `turn` copies the petal four times round.
- `scatter` spreads the flower over the cloth.

## The rule language

Across is `x`, down is `y`. Any number can be a dial name or a sum such as `gap/2`, written without spaces. Anything after `#` is a comment.

### Set up

| Rule | What it does |
|---|---|
| `cloth 121 129` | Size in threads, from 11 to 241 across and 11 to 401 down |
| `ground ink` | Cloth colour: ink, rust, sky, denim, madder, indigo, black, leaf, turmeric, muslin |
| `thread gold` | Thread colour: white, gold, red, blue, green, pink, black |
| `dial gap 24 16..36` | A slider called `gap` |

### Draw a motif

| Rule | What it does |
|---|---|
| `diamond 5` | Filled diamond. Add `x y` to move it |
| `ring 6` | Diamond outline |
| `triangle up 7 0 -3` | Triangle pointing up, down, left or right, with its tip at `x y` |
| `line -6 -3 6 3` | Line between two points |
| `step 5 2 2 -5 -5` | Staircase: count, across, down, then the start point |
| `dot 0 0` | One thread |
| `mirror` / `mirror y` | Copy to the other side, or downwards |
| `turn` | Copy a quarter turn, four times round |
| `repeat 3 5 0` | Three in total, moving `x y` each time |
| `cut diamond 2` | Remove threads. Works with any shape |
| `use bud 0 8` | Add another motif at `x y` |

### Place it on the cloth

| Rule | What it does |
|---|---|
| `scatter bud every 24 by 24 drop 12` | Spread over the field, shifting every other column |
| `diagonal bud every 12 40` | March along slanting lines, 40 apart |
| `net 30 by 30` | Diamond mesh |
| `border bud every 12 inset 9` | Down both edges, mirrored |
| `band bud at 60 every 16` | Across one row |
| `rail 2` | Line down both edges |
| `bar 60 2` | Stripe across, starting at row 60 and 2 rows high |
| `inside 20 4 4` | Keep what follows clear of the sides, top and bottom |
| `wipe 58 20` | Clear 20 rows, starting at row 58 |

## How it works

Everything is in one file, `index.html`, in plain JavaScript with no libraries. Your rules are read line by line into a grid. Each grid cell remembers its colour, the line that drew it and the line that placed it, which is how a click can explain any thread. The same grid is then drawn as dots, cloth or a chart.

## Good to know

- This is an early prototype.
- The motifs are original geometric sketches, **not** records of traditional Jamdani designs.
- No weaver has checked the charts yet.
- Real Jamdani uses far finer thread and many more threads than this grid.

## Help wanted

If you weave, study textiles or know Jamdani well, I would love your corrections. Please [open an issue](https://github.com/Hasibur-sun/Suto-/issues) with what looks wrong, or share a rules file you made.
