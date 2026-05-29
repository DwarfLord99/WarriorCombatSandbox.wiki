# Combat Architecture

## Overview
High‑level breakdown of how combat flows through the system.

---

## Components

### CombatComponent
- Reads AbilityData  
- Executes attacks  
- Manages rage  
- Locks movement during attack animations  
- Coordinates with animation notifies  

### WeaponActor
- Holds weapon mesh  
- Tracks base/tip socket positions  
- Performs sweep traces  
- Stores previous positions for continuous tracing  

### Ability Data
- Defines damage, cooldowns, rage cost, montage  
- Allows rapid iteration and class scalability  

---

## Combat Flow

1. Player input triggers CombatComponent  
2. CombatComponent reads AbilityData  
3. Attack montage plays  
4. AnimNotifyState begins trace window  
5. WeaponActor performs sweep traces  
6. Hit detected → Damage applied via interface  
7. HealthComponent reduces HP  
8. Death event fires if HP reaches zero  

---

## Future Expansion
- Combo system  
- Hitstop  
- Damage types  
- Per‑weapon hitboxes  
- Directional hit detection  
