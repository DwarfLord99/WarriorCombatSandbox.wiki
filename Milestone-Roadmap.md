# Project Roadmap

A structured milestone plan for building a complete modular combat system.

---

## Milestone 1 — Core Combat Loop (Completed)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://www.youtube.com/watch?v=_yFScCF_Vas)

- Basic attack  
- Heavy attack  
- Rage system  
- Hit detection + damage  
- Animation notifies  
- AbilityData integration  
- CombatComponent foundation  

---

## Milestone 2 — Ability Input System (Completed)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://www.youtube.com/watch?v=_yFScCF_Vas)

- EAbilityInput enum  
- AbilityMap  
- DoAttack(InputType)  
- Clean input routing  
- Scalable ability architecture  

---

## Milestone 3 — Ability Expansion (Completed)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://youtu.be/ta-0sR7Ue_E)

- Add Skill1, Skill2, Ultimate  
- Create AbilityData assets  
- Add montages + notifies  
- Add trace settings per ability  
- Add rage/cooldown settings  

---

## Milestone 4 — Ability Bar UI (Completed)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://youtu.be/ta-0sR7Ue_E)

- UI slots for abilities  
- Cooldown display  
- Rage cost indicators
- Error popups (Debug logs)
- Enemy health bars

---

## Milestone 5 — Enemy Combat AI (Completed)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://youtu.be/Dxjrs5s-cc0)

Goal: Implement a complete enemy combat loop including detection, pursuit, combat behavior, reactions, and reset logic.

✔ Detection & Awareness
LOS‑based vision system with tuned peripheral angle

Touch‑based aggro radius for close‑proximity detection

Smooth perception loss with delayed LOS clearing

Blackboard integration for HasLineOfSight and EnemyActor

✔ Pursuit & Movement Behavior
Chase speed vs combat speed transitions

Natural disengage when LOS is lost or distance is too great

Return‑to‑patrol behavior after disengage

No “homing missile” behavior — clean state transitions

✔ Combat Behavior
Ability selection (basic, heavy, cast)

Cast bar integration

Interruptible abilities

Attack execution via Behavior Tree tasks

✔ Hit Reactions & Poise
Light and heavy hit reactions

Stagger/poise system

Interrupt logic tied to poise thresholds

✔ Behavior Tree Integration
Engagement branch (rotate → pursue → attack)

Patrol branch (random patrol → move → wait)

LOS decorator controlling branch selection

UpdateCombatState service managing combat/chase state

✔ Additional Improvements
Vision cone debug visualization

Cleaned up movement logic (no redundant speed setting)

Modular, extensible AI architecture

---

## Milestone 6 — Player Death & Respawn (complete)

[![Gameplay Demo](https://img.youtube.com/vi/_yFScCF_Vas/0.jpg)](https://youtu.be/Y8pnRcZjT0E)

- Simple death animation
- Disable input
- Fade out
- Respawn at checkpoint
- Reset enemy states

---

## Milestone 7 — Level Blockout

- New map
- Room layout
- Enemy placement
- Flow testing

---

## Milestone 8 — Player & Enemy Model Integration

- Replace mannequins
- Retarget animations
- Update animation blueprints

---

## Milestone 9 — Menus & UI

- Main menu
- Pause menu
- Death screen
- HUD polish

---

## Future Features

- Dodge system
- Status effects
- UI Message Pop-ups

---

## Long‑Term Vision

A fully modular, data‑driven combat framework suitable for:

- Action RPGs  
- Character‑action games  
- Souls‑likes  
- Hack‑and‑slash prototypes  
