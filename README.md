# Scout Game

A BSA-themed survival/resource management game built around real scouting skills and the Ten Essentials.

---

## Current State (as of April 2026)

### Shop — 13 items across 4 categories

| Category | Items |
|---|---|
| **Food** | Simple Meals, Hearty Meals, Trail Snacks |
| **Water** | Water Filter |
| **First Aid** | Basic Kit, Advanced Kit, Snake Bite Kit |
| **Gear** | Tent, Sleeping Bags, Tarp & Rope, Fire Kit, Map & Compass, Signal Mirror & Whistle |

### BSA Ten Essentials — mechanics scorecard

| # | Essential | In game? | Has a real mechanic? |
|---|---|---|---|
| 1 | Pocketknife | `cut` action | — |
| 2 | First Aid Kit | ✅ | ✅ used in mini-game scenarios |
| 3 | Extra Clothing | cut from shop | — |
| 4 | Rain Gear | cut from shop | — |
| 5 | Water Bottle | partial (filter) | filter is purchase-only, never consumed |
| 6 | Flashlight | cut from shop | — |
| 7 | Trail Food | ✅ | ✅ daily food tick |
| 8 | Matches / Fire Kit | ✅ | partial — used in fire-starting scene |
| 9 | Sun Protection | cut from shop | — |
| 10 | Map & Compass | ✅ | flavor only — nav mini-game doesn't check it |

**~2.5 out of 10 essentials are doing real work.** The open design question is which of the gaps are worth closing with genuine mechanics — only if they change *what the player does* in the moment.

---

## Open Design Questions

- **Compass / navigation**: Should the nav mini-game actually require Map & Compass to be in inventory?
- **Rain Gear**: Weather system that creates a real penalty if you don't have it?
- **Sunscreen**: Sun exposure mechanic with a visible stat?
- **Water consumption**: Make the Water Filter a consumable (not just a purchase) tied to a hydration tick?
- **Flashlight**: Night scenes that are gated or harder without one?

Design constraint: **items must change what the player does, not just sit in the bag.**

---

## Project Structure

```
Scout Game/
├── README.md          ← you are here
└── .claude/           ← Claude Code local settings (not tracked)
```

> Game source files TBD — this repo is being set up for mobile collaboration.
