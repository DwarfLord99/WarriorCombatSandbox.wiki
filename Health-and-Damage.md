# Health & Damage System

## Overview
Universal damage system using IDamageable interface and HealthComponent.

---

## HealthComponent Responsibilities
- Tracks current/max HP  
- ApplyDamage()  
- Heal()  
- Broadcasts OnHealthChanged  
- Broadcasts OnDeath  

---

## Damage Flow
1. Weapon trace hits actor  
2. CombatComponent calls ApplyDamage()  
3. Actor receives TakeDamage event  
4. HealthComponent reduces HP  
5. Death event fires if HP reaches zero  

---

## Future Work
- Damage types  
- Resistances  
- Armor system  
