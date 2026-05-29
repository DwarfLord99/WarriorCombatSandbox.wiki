# 🧭 One‑Page Milestone Sheet  
### Blizzard‑Style Warrior Combat Sandbox (Unreal Engine)

---

## 🎯 Project Goal

Build a Blizzard‑style combat sandbox demonstrating:
- Ability‑based combat
- Rage economy
- Readability, balance, and scalability
- Gameplay systems using Unreal (C++ + Blueprints)

### Definition of Success
A reviewer can play for **10–15 minutes** and clearly understand:
- The warrior’s role  
- Ability decision‑making  
- Combat pacing  
- System extensibility  

---

# PHASE 1 — Core Combat Loop

## Milestone 1: Playable Combat Shell

### Exit Criteria
- Player can:
  - Move, rotate, jump  
  - Use Core Strike  
  - Use Heavy Smash  
- Rage:
  - Generates on hit  
  - Spends on abilities  
  - Visible via UI or debug  
- Enemy:
  - Has health  
  - Takes damage  
  - Dies  
- Basic combat feedback exists

### Stretch Goals
- Data‑driven damage values  
- Hit reactions  
- Temporary combat log  
- Simple VFX  

---

# PHASE 2 — Full Warrior Kit

## Milestone 2: All Active Abilities Online

### Exit Criteria
- Five active abilities implemented:
  - Core Strike  
  - Heavy Smash  
  - Pommel Strike (Interrupt)  
  - Iron Skin (Defensive Cooldown)  
  - Ultimate Slam  
- Each ability includes:
  - Cooldown  
  - Rage cost/generation  
  - Clear feedback  
- Interrupt has success/failure states

### Stretch Goals
- Tooltips  
- Improved cooldown UI  
- Input buffering polish  

---

# PHASE 3 — Passives & Progression

## Milestone 3: Class Identity Locked

### Exit Criteria
- Passive system implemented  
- Passives active:
  - Weapon Mastery  
  - Endurance  
  - Warrior‑Soul  
- Passives apply systemically and can be toggled

### Stretch Goals
- Unlock order UI  
- Passive indicators  
- Description polish  

---

# PHASE 4 — Encounter Proof

## Milestone 4: Dungeon Boss Experience

### Exit Criteria
- One boss encounter with:
  - Telegraphs  
  - Interruptible cast  
  - Damage spike requiring Iron Skin  
  - Conditional logic (phase or behavior change)  
- Encounter rewards:
  - Rage management  
  - Defensive planning  
  - Ultimate timing  

### Stretch Goals
- Difficulty modifiers  
- Additional phase  
- Improved fail messaging  

---

# PHASE 5 — Portfolio Polish

## Milestone 5: Presentation & Tooling

### Exit Criteria
- Debug UI for:
  - Rage  
  - Cooldowns  
  - Buffs/debuffs  
- Stable playable build  
- Clear onboarding  
- 10–15 minute loop  

### Stretch Goals
- Gameplay recording  
- Architecture diagram  
- Short written breakdown  
