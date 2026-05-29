# Ability System

The Ability System is fully data‑driven and built around an enum‑based routing architecture.  
It allows new abilities to be added, modified, or swapped without changing C++ code.

---

## Core Concepts

### EAbilityInput (Enum)
Defines all ability slots used by the Character and UI:

- BasicAttack  
- HeavyAttack  
- Skill1  
- Skill2  
- Ultimate  
- Utility  

This enum is the foundation of the ability routing system.

---

## AbilityMap

The Character stores:

TMap<EAbilityInput, UAbilityData*> AbilityMap;

This map assigns abilities to input slots.  
Examples:

- BasicAttack → BasicAttackData  
- HeavyAttack → HeavyAttackData  
- Skill1 → Fireball  
- Skill2 → Dash  

This allows abilities to be swapped in the editor without modifying code.

---

## Input Routing

Each input function calls:

DoAttack(EAbilityInput::BasicAttack);

DoAttack() then:

1. Looks up the ability in AbilityMap  
2. Validates the ability  
3. Passes it to CombatComponent for execution  

This keeps the Character clean and scalable.

---

## AbilityData

Each ability is defined by a UAbilityData asset containing:

- Damage  
- Rage cost  
- Montage  
- Trace radius  
- Trace length  
- Trace socket  
- Movement lock settings  
- Optional cooldown  
- Optional stagger/poise  

This makes abilities fully modular and editable in the editor.

---

## Ability Execution Flow

The ability pipeline follows this sequence:

Input → Enum → AbilityMap → AbilityData → CombatComponent → Montage → Notify → Trace → Damage

Each step is modular and can be extended without rewriting the system.

---

## Adding a New Ability

1. Create a new UAbilityData asset  
2. Assign montage, damage, rage cost, and trace settings  
3. Add it to the Character’s AbilityMap  
4. Bind input to call DoAttack(EAbilityInput::SkillX)  
5. Add notifies to the montage  

No C++ changes required.

---

## Benefits

- Scales to any number of abilities  
- Clean separation of input, data, and execution  
- Easy to add or modify abilities  
- Perfect foundation for an ability bar UI  
- Matches AAA combat architecture  
