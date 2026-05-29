# Common Issues & Fixes

## Weapon Trace Issues
- Socket not updating → use static mesh  
- No hits → check collision channels  
- Multiple hits → use per‑swing hit registry  

---

## Ability Issues
- Montage not playing → ensure AnimInstance exists  
- Rage not updating → verify AbilityData values  

---

## Health Issues
- Damage not applied → ensure BP forwards TakeDamage to HealthComponent  
- Death not triggering → check OnDeath binding  
