# CLAUDE.md — NightCityVTT Developer Reference

This file is the authoritative reference for any Claude session working on this project.
It covers: CP2020 game rules, what is implemented, what is missing, and key code locations.

---

## Project Structure

```
NightCityVTT.sln
├── NightCityVTT/           # ASP.NET Core 10 host — controllers, MongoDB, seeder
├── NightCityVTT.Client/    # Blazor WASM SPA — all pages, components, client services
└── NightCityVTT.Shared/    # Shared DTOs, DiceEngine, FnffEngine
```

### Key File Locations
| Concern | File |
|---------|------|
| Character model | `NightCityVTT.Shared/Models/CharacterSheet.cs` |
| MongoDB document | `NightCityVTT/Models/CharacterDocument.cs` |
| Dice resolution | `NightCityVTT.Shared/Services/DiceEngine.cs` |
| Combat engine | `NightCityVTT.Shared/Services/FnffEngine.cs` |
| DB seed data | `NightCityVTT/Services/DatabaseSeeder.cs` |
| Character roster | `NightCityVTT.Client/Pages/CharacterCreation.razor` |
| Character dossier | `NightCityVTT.Client/Pages/CharacterDetail.razor` |
| Combat page | `NightCityVTT.Client/Pages/FnffTest.razor` |
| Hacking overlay | `NightCityVTT.Client/Components/HackingOverlay.razor` |
| Auth guard | `NightCityVTT.Client/Components/AuthGuard.razor` |
| Session service | `NightCityVTT.Client/Services/UserSessionService.cs` |
| Battle map page | `NightCityVTT.Client/Pages/BattleMap.razor` |
| Maps list page | `NightCityVTT.Client/Pages/Maps.razor` |
| Map API service | `NightCityVTT.Client/Services/MapApiService.cs` |
| Map DTO + tile/token models | `NightCityVTT.Shared/Models/MapDto.cs` |
| Map MongoDB document | `NightCityVTT/Models/MapDocument.cs` |
| Map REST controller | `NightCityVTT/Controllers/MapController.cs` |
| SignalR hub (dice + map) | `NightCityVTT/Hubs/GameHub.cs` |
| Scenario model (planned) | `NightCityVTT.Shared/Models/ScenarioDto.cs` |
| Scenario controller (planned) | `NightCityVTT/Controllers/ScenarioController.cs` |
| Scenario list page (planned) | `NightCityVTT.Client/Pages/Scenarios.razor` |
| Scenario detail page (planned) | `NightCityVTT.Client/Pages/ScenarioDetail.razor` |
| Quick NPC wizard (planned) | `NightCityVTT.Client/Components/QuickNpcWizard.razor` |

### Stat Name Mapping (code vs rulebook)
| Code field | Rulebook name | Notes |
|-----------|---------------|-------|
| `BT` | BODY | Body Type |
| `LK` | LUCK | |
| `ATT` | ATTR / APP | Attractiveness |
| `EMP` | EMP | Matches rulebook |
| `INT`, `REF`, `TECH`, `COOL`, `MA` | Same | Exact match |

---

## CP2020 Rules Reference

### 1. Core Resolution Mechanic
```
1d10 (exploding on 10) + STAT + SKILL + Modifiers  ≥  Difficulty Number (DN)
```
- **Natural 10** → critical: roll again and add, repeat while 10s appear
- **Natural 1** → fumble: automatic failure, GM applies negative consequence
- **Unskilled use** (skill = 0): –2 penalty to the roll

**Difficulty Numbers:**
| DN | Label |
|----|-------|
| 10 | Easy |
| 15 | Average |
| 20 | Difficult |
| 25 | Very Difficult |
| 30 | Nearly Impossible |

**Opposed rolls:** both sides roll STAT + SKILL + 1d10; higher wins. Ties go to the active party.

---

### 1a. Fumbles (Natural 1)
When a natural 1 is rolled, the action fails. Roll 1d10 again on the **Fumble Table** (REF/Combat version):
| Roll | Result |
|------|--------|
| 1–4  | **No Fumble:** Just a regular failure. |
| 5    | **Drop Weapon:** Dropped at feet; costs 1 action to retrieve. |
| 6    | **Weapon Discharge:** Fires into something harmless (or check reliability). |
| 7    | **Weapon Jam:** Weapon is stuck; requires 1 turn and a TECH roll to clear. |
| 8    | **Wound Self:** Roll for hit location on self; half damage. |
| 9    | **Wound Party Member:** Roll for hit location on random ally; half damage. |
| 10   | **Abysmal Failure:** Take 1 point of damage (sprain/fall) and make a Stun Save. |

---

### 2. The Nine Stats

| Stat | Governs | Key mechanic |
|------|---------|--------------|
| INT | Reasoning, memory | Base for knowledge/awareness skills |
| REF | Speed, coordination | All combat to-hit rolls, initiative |
| TECH | Mechanical aptitude | Tech, electronics, cyberware install |
| COOL | Nerve, stress resistance | Intimidate, persuasion, stun saves |
| ATT (ATTR) | Appearance | Social first impressions, grooming |
| LK (LUCK) | Fortune | Spent 1-for-1 to add to any roll; refreshes per session |
| MA | Movement speed | Combat move = MA × 3 metres/turn |
| BT (BODY) | Strength, toughness | BTM damage reduction, stun/death saves, lifting |
| EMP | Emotional intelligence | Social/empathy skills; reduced by cyberware |

**Martial Arts Damage Bonus:** Successful Martial Arts attacks add the full **Skill Level** to damage.

**LUCK is a spendable resource**, not a stat used in rolls. Players declare spending X Luck before or after a roll to add X to the result. It resets at session start.

**Body Type Modifier (BTM)** — damage reduction after armor:
| BODY | BTM |
|------|-----|
| 1–2  | 0   |
| 3–4  | –1  |
| 5–7  | –2  |
| 8–9  | –3  |
| 10   | –4  |
| 11+  | –5  |

---

### 3. Skills
- All skills are `STAT + Skill Level + 1d10` vs DN
- Skill levels 0–10. At 0: unskilled penalty (–2). At 6: competent pro. At 9–10: world class.
- **Career skills** (role-specific, 40 pts at creation, max 6 per skill)
- **Pickup skills** (any other skill, 20 pts at creation, max 3 per skill)
- **Advancement (IP):** `Current Level × IP Multiplier × 10` IP to raise by 1
  - Combat skills: 1× multiplier
  - Role special abilities: 3× multiplier

---

### 4. Friday Night Firefight (FNFF) Combat

**Turn = 3 seconds. Each character gets 1 action.** 
*Note: Multiple actions possible at cumulative –3 penalty per extra action.*

**Initiative:**
```
1d10 + REF + Combat Sense (Solo ability)
```
Re-rolled every turn. Highest acts first.

**To-Hit:**
```
1d10 (exploding) + REF + Combat Skill + Weapon Accuracy (WA) + Modifiers  ≥  DN
```

**Advanced Combat Maneuvers:**
| Maneuver | Modifier / Effect |
|----------|-------------------|
| **Aimed Shot** | –4 to DN, but can pick hit location (Head/Limb/etc) |
| **Fast Draw** | +3 to Initiative, but –3 to hit roll |
| **Snap Shot** | No movement, fire immediately; –2 to hit |
| **3-Round Burst** | +3 to hit (at Close/Medium range only) |
| **Full Auto** | +1 to hit per 10 rounds (Close), –1 per 10 rounds (Long/Extreme) |
| **Suppressive Fire**| Hits anyone in a 2m area who fails an Athletics roll |
| **Dodge** | Active defense; subtracts –2 from attacker's roll (requires action) |
| **Block/Parry** | Melee only; use weapon/limb SP to absorb damage |

**Range → Target Number:**
| Band | Distance | DN |
|------|----------|----|
| Point Blank | 0–1 m | 10 |
| Close | ≤ base range / 4 | 15 |
| Medium | ≤ base range / 2 | 20 |
| Long | ≤ base range | 25 |
| Extreme | > base range | 30 |

**Common To-Hit Modifiers:**
| Situation | DN change |
|-----------|-----------|
| Partial cover | +5 |
| Heavy cover | +10 |
| Target running (3m+) | +3 |
| Attacker aiming (full action, no move) | –3 |
| Smartlink (neural) | –2 |
| Firing one-handed (non-pistol) | +3 |
| Called shot (specific location) | +4 |
| 3-round burst | –3 to DN for one attack, uses 3 rounds |
| Each additional attack (multiple attacks) | –3 cumulative |

**Hit Location (1d10):**
| Roll | Location | Headshot? |
|------|----------|-----------|
| 1 | Head | ×2 penetrating damage |
| 2–4 | Torso | — |
| 5 | Right Arm | — |
| 6 | Left Arm | — |
| 7–8 | Right Leg | — |
| 9–10 | Left Leg | — |

**Damage Resolution:**
```
Penetrating Damage = max(0, Raw Damage − Armor SP at location)
(×2 if head hit)
Final Damage = max(1, Penetrating + BTM)   [BTM is negative]
```
Minimum 1 always goes through if armor was penetrated.

**Armor Layering** (soft + hard): `HigherSP + floor(LowerSP / 2)`

**Armor Degradation:** SP at a hit location permanently –1 each time that location is penetrated.

**Wound Track:**
| Total Damage | State | Action Penalty |
|-------------|-------|----------------|
| 0 | Uninjured | 0 |
| 1–4 | Light | 0 |
| 5–8 | Serious | –1 |
| 9–12 | Critical | –2 |
| 13–16 | Mortal 0 | –3 |
| 17–20 | Mortal 1 | –4 |
| 21–24 | Mortal 2 | –5 |
| 25–28 | Mortal 3 | –6 |
| 29–32 | Mortal 4 | –7 |
| 33–36 | Mortal 5 | –8 |
| 37–40 | Mortal 6 | –9 |
| 41+ | Dead | — |

**Wound penalty applies to ALL action rolls** (not just stun saves).

**Stun Save:** On any hit that penetrates armor → `1d10 ≤ BODY + wound penalty`. Fail = stunned 1 turn.

**Death Save (Mortal states only):** At start of each turn → `1d10 ≤ BODY − Mortal Level`. Fail = dead.

**Stabilization & Healing:**
- **Stabilization:** Required for Mortal wounds. `TECH + First Aid/Medtech` vs DN (Mortal 0=15, +5 per level).
- **Natural Healing:** 1 point per day of rest.
- **Assisted Healing:** +0.5/day (First Aid), +1/day (Medtech).
- **Advanced:** Speedheal (+1/day), Nanotech (doubles total rate).

---

### 4a. Vehicles

**Stats:**
- **SDP (Structural Damage Points):** Vehicle "health".
- **SP (Stopping Power):** Vehicle armor.
- **Maneuver (Modifier):** Bonus/penalty to Driving rolls.

**Damage:**
- Penetrating damage reduces SDP.
- **Occupant Damage:** Occupants take **1/2** of damage that penetrates vehicle SP.
- **Crash Damage:** `(Speed / 20) d6`. Hitting a wall triples damage.

---

### 5. Roles and Special Abilities

| Role | Special Ability | Stat |
|------|-----------------|------|
| Rockerboy | Charismatic Leadership | EMP |
| Solo | Combat Sense | REF |
| Netrunner | Interface | INT |
| Tech | Jury Rig | TECH |
| Medtech | Medical Tech | TECH |
| Media | Credibility | INT |
| Cop | Authority | COOL |
| Corporate | Resources | INT |
| Fixer | Streetdeal | INT |
| Nomad | Family | INT |

All role special abilities start at level 3 at creation and use 3× IP multiplier for advancement.

---

### 6. Humanity and Cyberware

**Humanity pool:**
```
Starting Humanity = EMP × 10
Current EMP = floor(Current Humanity / 10)
```

**Cyberware causes permanent Humanity loss** (rolled when installed):
| Cyberware | Humanity Cost |
|-----------|--------------|
| Interface Plugs | 2d6 |
| Cyberoptic (per eye) | 2d6 |
| Cyberaudio | 2d6 |
| Smartgun Link | 2d6 |
| Subdermal Armor | 2d6 |
| Single Cyberarm/Cyberleg | 2d6 |
| Body Plating | 3d6 |
| Chipware Socket | 1d6÷2 |

**Cyberpsychosis thresholds:**
| Humanity | EMP | Status |
|---------|-----|--------|
| 71–100 | 8–10 | Normal |
| 41–70 | 5–7 | Strained — mood disorders |
| 21–40 | 3–4 | Serious disorder — therapy required |
| 11–20 | 2 | Psychosis imminent |
| 1–10 | 1 | Pre-psychotic |
| 0 | 0 | **Cyberpsycho — becomes NPC** |

**Therapy:** 1d6 Humanity recovered per month of therapy. Cannot combine with new cyberware installs.

---

### 7. Netrunning

**Hardware required:** Interface Plugs (cyberware) + Cyberdeck.

**Cyberdeck stats:** MU (program storage), SPD (programs/turn), Data Wall Rating, Option Slots.

**NET architecture:** Layered nodes — Lobby → Sub-systems → ICE corridors → Core.
Moving through nodes costs actions. Netrunner's body is paralysed while jacked in.

**Programs** (load up to deck MU):
| Type | Function |
|------|----------|
| Attack (Anti-IC) | Damage and destroy ICE |
| Defense | Block ICE attacks against the runner |
| Utility/Intrusion | Bypass ICE, crack data walls |
| Stealth | Reduce detection signature |
| Trace & Backup | Track runners, emergency disconnect |

**ICE types:**
- **White ICE** — non-lethal: blocks movement, raises alarms, logs IDs
- **Black ICE** — lethal: causes real neural damage, flatlines the runner

**NET combat resolution:**
```
Attacker: Interface + INT + 1d10 + Program Strength  vs  ICE Strength
ICE attacks: ICE Strength + 1d10  vs  Runner's Defense Strength
```
ICE has HP = Strength. Depleted ICE is destroyed.
Black ICE damage is applied to the runner's physical wound track.

**Emergency jack-out:** 1d6 damage regardless of armor.

---

## Implementation Status

### ✅ Fully Implemented
| Feature | Location |
|---------|----------|
| All 9 stats (creation, validation, storage) | `CharacterSheet.cs`, `CharacterCreation.razor` |
| Point-buy creation (75 pts standard / 80 elite) | `CharacterCreation.razor` |
| Exploding d10, fumbles, skill check formula | `DiceEngine.cs` |
| Damage roll parser (`3d6+1` etc.) | `DiceEngine.cs` |
| Initiative roll | `DiceEngine.cs` |
| FNFF to-hit with range TNs | `FnffEngine.cs` |
| Hit location (1d10 table) | `FnffEngine.cs` |
| BTM damage reduction | `FnffEngine.cs` |
| Wound track (all states) | `FnffEngine.cs` |
| Stun/death saves (with wound modifier) | `FnffEngine.cs` |
| **Wound action penalty** on all to-hit rolls (`WoundPenalty` property, formerly `StunSaveModifier`) | `FnffEngine.cs`, `FnffTest.razor` |
| 10 roles with career skills | `DatabaseSeeder.cs`, `CharacterCreation.razor` |
| 87+ skills with stat linking | `DatabaseSeeder.cs` |
| 57+ gear items including 17 cyberware (weapons, armor, cyberware) | `DatabaseSeeder.cs` |
| Character ownership / GM visibility | `CharacterController.cs`, `CharacterCreation.razor` |
| Auth (register/login, Player/GM roles) | `UserController.cs`, `Login.razor` |
| Story editor with skill checks | `StoryEditor.razor` |
| **Cyberware humanity cost** (drag-to-install, roll `HumanityCostDice`, deduct from Humanity, recalculate EMP; full refund on uninstall) | `CharacterDetail.razor`, `GearItemDto.cs` |
| **Cyberpsychosis thresholds** (coloured progress bar, status badge NOMINAL→CYBERPSYCHO, animated banner at 0) | `CharacterDetail.razor` |
| **Tactical battle map** (canvas renderer, GM tile editor floor/wall/door, draggable tokens, BFS movement range, real-time SignalR sync) | `BattleMap.razor`, `GameHub.cs`, `map-engine.js` |
| **FNFF on battle map** (weapon select → red range ring → FIRE targets → full hit/damage/save resolution → wound state on tokens, SignalR sync) | `BattleMap.razor`, `GameHub.cs` |
| **Combat log panel** (slide-in panel with all FNFF events) | `BattleMap.razor`, `GameHub.cs` |
| **Team system** (tokens assigned to teams/factions) | `BattleMap.razor` |
| **Scenario system** (links Story + Map + Teams) | `ScenarioController.cs`, `ScenarioDetail.razor` |
| **Post-battle looting** (two-panel window for dead characters) | `BattleMap.razor` |
| **Fast & Dirty Expendables** (5-step quick NPC generator) | `QuickNpcWizard.razor` |
| **Armor degradation** (SP –1 per penetrating hit at location) | `BattleMap.razor` |
| **Attack modifiers** (cover, aiming, burst, one-handed) | `BattleMap.razor`, `FnffEngine.cs` |
| **Armor Layering** (Full UI slots for Outer/Inner gear, and layered SP math (HighSP + LowSP/2)) | `BattleMap.razor`, `CharacterDetail.razor` |
| **Burst / Full-auto** (Multi-hit logic, modifiers by range, and dynamic hit tracking) | `BattleMap.razor` |
| **Suppressive Fire** (COOL check against TN to avoid losing turn) | `BattleMap.razor` |

| **Gear Equipping & EV** (Paper doll UI, armor stacking, automatic EV tracking and REF penalization) | `CharacterDetail.razor`, `BattleMap.razor` |
| **LUCK & IP Advancement** (Track/spend IP for skills, track/spend LUCK per session) | `CharacterDetail.razor`, `CharacterSheet.cs` |

---

## Tactical Map — Architecture Decision

**Decision: PixiJS v8 via `SpawnDev.BlazorJS.PixiJS`** (researched May 2026)

Chosen over SVG-in-Blazor (too slow for 40×40 grids) and abandoned canvas libraries.

### Why
- Released January 2026, explicitly targets .NET 10 / Blazor WASM
- All rendering code stays in **C#** — no JS files, no separate build pipeline
- WebGL-accelerated (same architecture as Foundry VTT)
- Built-in pointer events for drag-and-drop with grid snap
- Clean SignalR integration: receive `{tokenId, col, row}` delta → update `Sprite.X/Y`

### NuGet packages
```
SpawnDev.BlazorJS
SpawnDev.BlazorJS.PixiJS
```

### Layer design
```
[PixiJS Stage]
  ├── TileLayer      — ~1,600 TileSprites (floor, walls, doors)
  ├── ObjectLayer    — interactive objects (doors, furniture)
  ├── HighlightLayer — movement range / attack range overlays (BFS in C#)
  ├── TokenLayer     — draggable character sprites
  └── UILayer        — HP bars, selection rings, name labels
```

### CP2020 movement on the grid
- Each tile = **1 metre**
- Walk speed = `MA × 2` tiles/turn
- Run speed = `MA × 3` tiles/turn
- BFS pathfinding in C# to compute reachable cells; highlights drawn on `HighlightLayer`

### Map data model (implemented in `MapDto.cs` / `MapDocument.cs`)
```csharp
public class MapDto {
    public string? Id;
    public string  Name;
    public int     Width, Height;    // in tiles
    public int     TileSize;         // pixels per tile (default 40)
    public bool    IsActive;
    public List<TileCell>   Tiles;   // {Col, Row, Type} — 0=empty 1=floor 2=wall 3=door
    public List<TokenState> Tokens;  // {Id, CharacterId, Handle, Col, Row, Color, MoveRange}
}
```

### Build order
1. ✅ Scaffold canvas map renderer in `/maps/{id}` page
2. ✅ Render static tile grid from `MapDocument` (floor/wall/door tile types)
3. ✅ Add draggable tokens with grid snap; wire to `MapDocument.Tokens`
4. ✅ Connect to SignalR hub — broadcast token moves / tile changes to all clients in map room
5. ✅ Add BFS movement range highlight on token select
6. ✅ Build GM editor: tool buttons (floor/wall/door/select), fill-floor, clear, paint-on-drag
7. ❌ Add object interactions (doors toggle open/closed)
8. ✅ FNFF integration: select token → pick weapon → red range ring → FIRE button on in-range targets → full FNFF resolution (to-hit, location, damage, stun/death saves) → wound state synced via SignalR

---

## Phase 2 — Feature Architecture

### 1. Combat Log Panel

**What it is:** A slide-in panel (triggered by a LOG button in the BattleMap toolbar) that displays every FNFF event in chronological order with full roll breakdowns.

**Data model — add to `MapDto` / `MapDocument`:**
```csharp
public class CombatLogEntry {
    public DateTime Timestamp      { get; set; } = DateTime.UtcNow;
    public string   AttackerHandle { get; set; } = "";
    public string   TargetHandle   { get; set; } = "";
    public string   WeaponName     { get; set; } = "";
    public int      Roll           { get; set; }
    public int      TargetDN       { get; set; }
    public bool     IsHit          { get; set; }
    public bool     IsCritical     { get; set; }
    public bool     IsFumble       { get; set; }
    public string   Location       { get; set; } = "";
    public int      RawDamage      { get; set; }
    public int      FinalDamage    { get; set; }
    public string   WoundState     { get; set; } = "";
    public bool?    StunSavePassed { get; set; }
    public bool?    DeathSavePassed{ get; set; }
}
// MapDto gets: public List<CombatLogEntry> CombatLog { get; set; } = new();
```

**SignalR:** new hub method `AppendCombatLog(string mapId, CombatLogEntry entry)` → broadcasts `"CombatLogAppended"` to all clients in the map room.

**UI:**
- Toolbar button `LOG (@count)` toggles `_logOpen` bool → slides in a fixed right-side panel (z-index above canvas)
- Panel: filter chips ALL / HITS / CRITS / SAVES; each entry is a compact row with timestamp, attacker → target, roll result, damage, wound state colour-coded
- GM gets a CLEAR button; entries are stored on `MapDocument.CombatLog` so they persist across page reloads

**Implementation order:**
1. Add `CombatLogEntry` to `MapDto.cs` + `MapDocument.cs`
2. Add `AppendCombatLog` to `GameHub.cs`
3. In `BattleMap.razor` `ExecuteAttack`: build a `CombatLogEntry` from results, save to `_map.CombatLog`, call hub `AppendCombatLog`
4. Add log panel HTML + CSS + toggle logic

---

### 2. Team System

**What it is:** Characters are assigned to factions (teams) before a battle. A token's team determines who it can attack and how it's visually distinguished on the canvas.

**Data model — add to `MapDto` / `MapDocument`:**
```csharp
public class TeamDto {
    public string Id           { get; set; } = Guid.NewGuid().ToString("N")[..8];
    public string Name         { get; set; } = "";
    public string Color        { get; set; } = "#3a9fff";
    public bool   IsPlayerSide { get; set; }
}
// MapDto gets: public List<TeamDto> Teams { get; set; } = new();
// TokenState gets: public string TeamId { get; set; } = "";
```

**Default teams** auto-created on map creation:
- `"Players"` — `Color="#3a9fff"`, `IsPlayerSide=true`
- `"Hostiles"` — `Color="#ff3a3a"`, `IsPlayerSide=false`

**Canvas changes (`map-engine.js`):**
- `drawToken` receives the token's `teamColor` — used for the selection ring and label colour instead of the current token colour
- Tokens on `IsPlayerSide` teams get a blue selection ring; enemy tokens get a red ring
- Enemy tokens glow red when the attacker has them in weapon range

**Combat change (`BattleMap.razor`):**
- `GetTargetsInRange()` only returns tokens whose `TeamId` is on a different team to the attacker
- "Add Token" dropdown includes a "Team" selector (from `_map.Teams`); assigned team stored on `TokenState.TeamId`

**Sidebar (GM only):** TEAMS section above token list — create/rename/delete teams; drag tokens between teams

**SignalR:** Reuse existing `UpdateMapTiles`-style broadcast; any team or assignment change triggers a full map save + `MapTilesUpdated`-equivalent for the whole map object

---

### 3. Scenario System

**What it is:** A Scenario is the top-level session container. It ties one Story, one Map, and a set of Teams (with character rosters) into a single launchable encounter. The GM creates and manages scenarios; players can read them.

**Data model (new `ScenarioDto.cs` in Shared, `ScenarioDocument.cs` + `ScenarioController.cs` on server):**
```csharp
public class ScenarioDto {
    public string? Id          { get; set; }
    public string  Name        { get; set; } = "";
    public string  Description { get; set; } = "";
    public string? MapId       { get; set; }
    public string? StoryId     { get; set; }
    public string  Status      { get; set; } = "Active"; // Active | Completed | Archived
    public List<ScenarioTeam> Teams { get; set; } = new();
    public DateTime CreatedAt  { get; set; } = DateTime.UtcNow;
}

public class ScenarioTeam {
    public string Id           { get; set; } = Guid.NewGuid().ToString("N")[..8];
    public string Name         { get; set; } = "";
    public string Color        { get; set; } = "#3a9fff";
    public bool   IsPlayerSide { get; set; }
    public List<string> MemberCharacterIds { get; set; } = new();
}
```

**New pages:**
| Page | Route | Purpose |
|------|-------|---------|
| `Scenarios.razor` | `/scenarios` | GM list of all scenarios; create new |
| `ScenarioDetail.razor` | `/scenarios/{id}` | Edit scenario: link story, link map, build teams, assign characters |

**GM workflow on `ScenarioDetail.razor`:**
1. Name + description
2. Link Story (dropdown of existing stories) — shows story excerpt
3. Link Map (dropdown of existing maps) — shows map thumbnail
4. Teams section: add team (name, colour, player/enemy toggle), then drag characters from the roster into each team
5. "LAUNCH" button → opens the linked map URL and pre-populates tokens from all team member characters with correct `TeamId`; sets `MapDto.Teams` from scenario teams

**"LAUNCH" mechanism:** `POST /api/scenario/{id}/launch` → server reads scenario, reads all member character sheets, upserts their tokens into the MapDocument with correct team IDs, returns the map URL.

**Navigation links:**
- Map toolbar: "SCENARIO" chip linking back to the scenario that launched this map
- Story editor: "SCENARIO" badge if this story is linked to a scenario
- Character detail: "ACTIVE SCENARIO" banner if the character is in a running scenario

---

### 4. Post-Battle Looting

**What it is:** After combat, a LOOT THE FALLEN button appears in the map toolbar when ≥1 token's wound state is Dead. Clicking it opens a two-panel modal: dead characters' inventories on the left, the current user's character inventory on the right. Items can be transferred one-by-one.

**Trigger condition:** `_map.Tokens.Any(t => WoundStateFromDmg(t.TotalDamageTaken) == WoundState.Dead)`

**Modal layout:**
```
┌────────────────────────────────────────┐
│ LOOT THE FALLEN                  [✕]  │
├──────────────────┬─────────────────────┤
│ FALLEN           │ YOUR INVENTORY      │
│ [RAZOR] ──────  │ [CURRENT CHARACTER] │
│  • Katana  [→]  │  • Medium Pistol   │
│  • Armjack [→]  │  • (empty slots)   │
│ [SPIDER] ─────  │                    │
│  • SMG     [→]  │                    │
└──────────────────┴─────────────────────┘
```

**Transfer mechanics:**
- `[→]` button calls `POST /api/character/{deadId}/transfer-item` with `{ instanceId, recipientCharacterId }`
- Server: removes item from dead character's inventory, appends to recipient's inventory, saves both
- Client: updates local state, removes item from the dead column
- GM can direct items to any player; players can only take items to their own character

**Edge cases:**
- Installed cyberware on a dead character: cannot be transferred via loot (requires surgical removal — future feature)
- Vehicles: not lootable (too large)
- Eurobucks: separate "TAKE EB" input field with amount

---

### 5. Fast & Dirty Expendables (Quick NPC Generator)

**Source:** CP2020 core rulebook p.30. A 5-step system for GMs to generate disposable NPCs quickly using random rolls.

**Access points:**
- Characters page: `+ QUICK NPC` button (GM only)
- BattleMap sidebar: "ADD TOKEN → Quick NPC" shortcut

**5-step wizard UI (`QuickNpcWizard.razor` component or modal):**

**Step 1 — Stats (Roll 9× 2d6, reroll if sum ≥ 11)**
- Auto-rolls on open; GM can re-roll individual stats
- Drag-to-assign: nine rolled values → nine stat slots (INT, REF, TECH, COOL, ATT, LK, MA, BT, EMP)
- Displays running point total; shows stat names with descriptions

**Step 2 — Role & Skills**
- Dropdown: pick one of the 10 roles
- System auto-distributes 40 career skill pts proportionally (can manually adjust with sliders)
- Optional: 5 pickup skills, each receiving a small allocation

**Step 3 — Cyberware (random rolls)**
- Solo: 6× 1d10 rolls; all other roles: 3× 1d10 rolls
- Roll table (1d10 → cyberware):

| Roll | Implant | Humanity Cost |
|------|---------|--------------|
| 1 | Cyberoptic (basic) | 2d6 |
| 2 | Cyberaudio | 2d6 |
| 3 | Interface Plugs | 2d6 |
| 4 | Neural Processor | 1d6 |
| 5 | Smartgun Link | 2d6 |
| 6 | Cyberarm (right, basic) | 2d6 |
| 7 | Subdermal Armor SP4 | 2d6 |
| 8 | Toxin Binders | 1d6 |
| 9 | Rippers (retractable claws) | 2d6 |
| 10 | Kerenzikov Booster (+1 REF) | 2d6 |

- Auto-deducts humanity costs; updates EMP; shows cyberpsychosis risk if humanity drops low
- GM can veto / reroll any single implant

**Step 4 — Armor & Weapons (1d10 + class modifier)**
- GM picks NPC class: Light (+0), Medium (+2), Heavy (+4), Elite (+6)
- Roll 1d10 + modifier → gear loadout:

| Roll | Loadout |
|------|---------|
| 1–3 | Street clothes (SP0) + Light Pistol |
| 4–5 | Leather jacket (SP4) + Medium Pistol + Knife |
| 6–7 | Armorjack (SP10) + SMG + Pistol |
| 8–9 | Flak vest (SP14) + Assault Rifle + Pistol |
| 10+ | Military armor (SP20) + Assault Rifle + SMG + Knife |

- Gear items are pulled from the existing seeder catalog (matched by name/type)
- Starting Eurobucks: 1d10 × 10 × class multiplier (×1 Light, ×5 Medium, ×10 Heavy, ×20 Elite)

**Step 5 — Generate**
- NPC handle auto-generated (role + random street name from a small table)
- `IsNPC = true` flag set on `CharacterSheet`
- Saved via `POST /api/character`
- Success screen: shows character summary + two buttons: "ADD TO MAP" (if launched from BattleMap) and "DONE"

**`CharacterSheet` addition needed:**
```csharp
public bool IsNPC { get; set; } // marks fast-generated expendable NPCs
```

---

## Common Patterns in This Codebase

- **Session init:** Every page that needs `Session.CurrentUser` must call `await Session.InitializeAsync()` at the top of `OnInitializedAsync()`. Forgetting this causes null-user bugs and ACCESS DENIED errors.
- **Navigation after auth changes:** Always use `Nav.NavigateTo("/path", forceLoad: true)` when crossing SSR↔WASM boundaries (e.g., after login/logout).
- **Character filtering:** Pass `ownerId = Session.CurrentUser.Id` for Players; pass `null` for GM (server returns all).
- **WASM render mode:** Any page or component that needs interactivity (`@onclick`, etc.) must declare `@rendermode @(new InteractiveWebAssemblyRenderMode(prerender: false))`.
- **Stat abbreviations:** Code uses `BT` (Body), `LK` (Luck), `ATT` (Attractiveness) — not the rulebook's BODY/LUCK/ATTR.
