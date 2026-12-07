# Mekanisa Square Traffic Light — LabVIEW

A simulated traffic light controller for Mekanisa Square, Addis Ababa, built in LabVIEW.
Group project for the Virtual Instrumentation course, Department of Electromechanical Engineering,
Addis Ababa Science and Technology University (AASTU).

![Front panel](images/front_panel.png)

## Overview

The VI drives **15 virtual lamps** in **five vertical signal heads**, one for each movement through the junction.
The movements are served in **three groups** in a fixed **10-phase, 50-second cycle**.
Green and yellow times can be changed from the front panel.

| Head | Movement | Lane | Lamps |
|---|---|---|---|
| 1 | German → Abo | straight | Red, Yellow, Green |
| 3 | German → Kore | turn | Red 3, Yellow 3, Green 3 |
| 2 | Abo → German | straight | Red 2, Yellow 2, Green 2 |
| 5 | Abo → Kore | turn | Red 5, Yellow 5, Green 5 |
| 4 | Kore → Abo | — | Red 4, Yellow 4, Green 4 |

## Signal sequence

In each of the German and Abo groups, the straight movement gets its green first, the turning movement joins it for the next phase, and then both turn yellow together.

| Phase | Default time | Lit |
|---|---|---|
| 1 | 7 s (G) | German → Abo green |
| 2 | 7 s (G) | German → Abo + German → Kore green |
| 3 | 3 s (Y) | German → Abo + German → Kore yellow |
| 4 | 3 s (Y) | Abo → German yellow (getting ready) |
| 5 | 7 s (G) | Abo → German green |
| 6 | 7 s (G) | Abo → German + Abo → Kore green |
| 7 | 3 s (Y) | Abo → German + Abo → Kore yellow |
| 8 | 3 s (Y) | Kore → Abo yellow (getting ready) |
| 9 | 7 s (G) | Kore → Abo green |
| 10 | 3 s (Y) | Kore → Abo yellow, German → Abo yellow (next cycle) |

Cycle length = 5G + 5Y = 50 s with the defaults (G = 7 s, Y = 3 s).
All lamps not listed in a phase are red.

**Safety:** the three groups (German, Abo, Kore) never have a green light at the same time, and every green is followed by a yellow before red.

## How it works

![Block diagram](images/block_diagram.png)

- **While Loop + Wait (ms) = 1000** — the loop counter `i` counts seconds. The STOP button ends the loop.
- **Formula Node** — inputs `n` (= `i`), `G` (Green Time) and `Y` (Yellow Time). It computes:
  - `cyc = 5G + 5Y` (cycle length)
  - `t = n mod cyc` (time in cycle)
  - `ph` (phase 1–10) by comparing `t` with the phase boundaries
  - a colour code (red / yellow / green) for each of the five movements
  - `m`, all 15 lamp states packed into one number (bits 0–3 red, 4–7 yellow, 8–11 green for heads 1–4; bits 12–14 red / yellow / green for head 5)
- **Number To Boolean Array → Array To Cluster (size 15) → Unbundle** — splits `m` into 15 Boolean signals wired to the lamp indicators.
- **Indicators:** Cycle Length (s), Time in Cycle (s), Phase.

## Files

| File | Description |
|---|---|
| `Mekanisa_Square_Traffic_Light_v3.vi` | Main VI (front panel + block diagram) |
| `Mekanisa_background.png` | Junction drawing used as the front panel background (already embedded in the VI) |
| `images/` | Screenshots of the front panel and block diagram |

## How to run

1. Open `Mekanisa_Square_Traffic_Light_v3.vi` in **LabVIEW 2022 Q3** (64-bit) or newer.
2. Set **Green Time (s)** and **Yellow Time (s)** on the right panel (defaults 7 and 3).
3. Press **Run** (Ctrl+R). Press **STOP** to end.

## Group members

- Mikiyas Elias
- Hailegiorgis Tesfaye
- Mohammed Yimer
- Habtemariam Getnet
- Natnael Tedla
