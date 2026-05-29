# Debug Logbook

A running record of issues encountered and how they were solved.

---

## Entry Example

### Issue: Weapon trace not hitting dummy  
**Cause:** Collision channel mismatch  
**Fix:** Set dummy capsule to block Visibility

### Issue: Socket positions incorrect  
**Cause:** Weapon skeletal mesh had no skin weights  
**Fix:** Switched to static mesh weapon

### Issue: CombatComponent not applying damage  
**Cause:** NotifyState not forwarding hit results  
**Fix:** Added hit forwarding to TickWeaponTrace  
