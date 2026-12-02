# 🧪 Flopworks

**A floppy 2D ragdoll physics sandbox where you can rewind the chaos.** Spawn gummy test buddies, fling them, blow them up, then hold **⏪ Flopback** to rewind the last 6 seconds and try again.

▶️ **Play it:** https://aura67man.github.io/Flopworks/

One HTML file. No installs, no accounts, works offline, and plays on PC and mobile.

## What's in the box

| Category | Items |
|---|---|
| Buddies | **Flop** (standard), **Chonk** (heavy and tough), **Pip** (tiny and light) |
| Props | Crate, Ball, Plank, Barrel, Test Dummy |
| Hazards | Bomb (3 s fuse, chain reactions), Spike Strip (sticky), Buzzsaw |
| Machines | Thruster, Trampoline, Fan |

**Tools:** Grab/fling · Pin/freeze · Rope · Boom · Erase · ⏪ Flopback

**Signature mechanic: Flopback.** Hold it to scrub time backwards through the last 6 seconds, then let go to play on from that moment. It also brings back deleted objects, exploded bombs and even a "Clear all".

Hit buddies hard enough and they get dazed, then KO'd (X eyes). A big enough blast, saw or yank pops a limb off. Damage is cartoony: coloured goo, sparks and dizzy stars.

## Controls

| Action | PC | Mobile |
|---|---|---|
| Use current tool (Grab: drag and flick to fling) | Left click / drag | One finger |
| Pan camera | Right or middle drag, arrow keys | Two-finger drag |
| Zoom | Mouse wheel, `+` / `-` | Pinch |
| Reset view | `0` | – |
| Tools: Grab, Pin, Rope, Boom, Erase | `1` `2` `3` `4` `5` | Bottom toolbar |
| Spawn menu | `E` | ➕ Spawn button |
| Flopback (rewind) | Hold `R` | Hold ⏪ |
| Pause (drag to pose while paused) | `Space` | ❚❚ button |
| Slow-mo | `S` | 🐢 button |
| Undo last spawn | `Z` or `Ctrl+Z` | ↶ button |
| Clear all | `C` | 🧹 button |
| Help | `H` | ? button |
| Close / cancel rope | `Esc` | – |

**Tips:** Tap a Thruster, Fan or Buzzsaw with Grab to toggle it (Fans cycle up, right, left, off). Pin nails a buddy's limb in place, or freezes a prop in mid-air. With Rope, tap two things, or tap empty space to tie to thin air.

## Tech

- `index.html` holds everything: HTML, CSS and JS inline. No libraries, no CDNs, no image files.
- Custom Verlet physics: distance and hinge-angle constraints with joint limits, 6 substeps per frame, capsule collisions with sweep-and-prune, friction, and body sleeping so resting ragdolls never jitter.
- All art is drawn in Canvas 2D.
- Pointer Events handle mouse and touch in one code path.
- Capped at 64 objects and warns you when the lab's full.

## Run locally

Download `index.html` and open it in a browser. That's it.

---

An original game, inspired by the ragdoll sandbox genre. Not affiliated with any other sandbox game or its creators.
