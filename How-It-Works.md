# Overall Gameplay
# 1. Morale System

Team-shared morale system. All players share a single morale value. Morale affects the entire team's attack speed and movement speed.
 
---
 
## Morale Values
 
| Range | Description |
|-------|-------------|
| 101–150 | Overflow active — buff |
| 80–100 | Normal, no effect |
| 65–89 | Attack speed penalty |
| 20–79 | Movement speed penalty |
| 0–19 | Movement speed penalty (capped) |
 
---
 
## Debuffs
 
### Attack Speed Penalty (morale 65–89)
 
| Morale | Penalty |
|--------|---------|
| 85–89 | -7% |
| 80–84 | -14% |
| 75–79 | -21% |
| 70–74 | -28% |
| 69 and below | -35% (cap) |
 
### Movement Speed Penalty (morale 20–79)
 
| Morale | Penalty |
|--------|---------|
| 75–79 | -3% |
| 70–74 | -6% |
| 65–69 | -9% |
| 60–64 | -12% |
| 55–59 | -15% |
| 50–54 | -18% |
| 45–49 | -21% |
| 40–44 | -24% |
| 35–39 | -27% |
| 34 and below | -30% (cap) |
 
---
 
## Overflow
 
When morale exceeds 100, the excess goes into **overflow**.
 
- Overflow active → entire team gets **+20% attack speed** and **+10% movement speed** (flat, does not stack)
- Overflow decreases by **1 point per minute**
- When overflow runs out, the buff is removed
### Example
- Morale 100, overflow 8 → display shows **108%**, buff active
- 1 player dies → overflow drops to 3, base morale stays at 100, buff still active
- 1 more player dies → overflow depleted (0), base morale drops to 98, buff gone
---
 
## How Morale Changes
 
### Decreases
| Event | Change |
|-------|--------|
| Player dies | -5 (drained from overflow first, remainder from base) |
 
### Increases
| Event | Change |
|-------|--------|
| Player sleeps (per player) | +1 |
| Admin — house rule | +5 / +10 / +15 / +25 |
 
---
 
## Commands (Admin)
 
```
/function morale:add_morale_5
/function morale:add_morale_10
/function morale:add_morale_15
/function morale:add_morale_25
/function morale:status
/function morale:apply_attributes
```
 
`morale:status` displays total morale (base + overflow) with color coding:
 
| Value | Color |
|-------|-------|
| 101+ | Purple |
| 80–100 | Green |
| 30–79 | Yellow |
| 0–29 | Red |
 
---
 
## File Structure
 
```
morale_datapack/
├── pack.mcmeta
└── data/
    ├── minecraft/tags/function/
    │   ├── load.json
    │   └── tick.json
    └── morale/
        ├── advancement/
        │   └── slept.json
        └── function/
            ├── load.mcfunction
            ├── tick.mcfunction
            ├── on_death.mcfunction
            ├── death_drain_overflow.mcfunction
            ├── on_player_sleep.mcfunction
            ├── on_join.mcfunction
            ├── apply_attributes.mcfunction
            ├── overflow_convert.mcfunction
            ├── overflow_tick.mcfunction
            ├── add_morale_5.mcfunction
            ├── add_morale_10.mcfunction
            ├── add_morale_15.mcfunction
            ├── add_morale_25.mcfunction
            └── status.mcfunction
```
 
---
 
## Notes
 
- Death detection works by comparing total `deathCount` scoreboard per tick. If two players die on the same tick, morale only decreases by 5.
- Players joining the server will immediately receive modifiers via the `on_join` advancement, which auto-revokes itself.
- `apply_attributes` is called per event (death, sleep, add morale, overflow tick) — not per tick.