# Ability System

## Overview
A data‑driven ability architecture using Unreal Data Assets.

---

## Ability Data Fields
- Damage  
- Rage cost / generation  
- Cooldown  
- Animation montage  
- Tags / metadata  

---

## Execution Flow
1. Player input triggers CombatComponent  
2. CombatComponent reads AbilityData  
3. Animation montage plays  
4. NotifyState triggers weapon tracing  
5. Damage applied via IDamageable interface  

---

## Benefits
- Easy tuning  
- Supports multiple classes  
- Clean separation of data and logic  

---

## Future Additions
- Ability tooltips  
- Ability categories  
- Talent/passive interactions  
