# Weapon Tracing System

## Overview
Weapon‑based melee hit detection using continuous sweep traces.

---

## Implementation Details
- Static Mesh weapon with base/tip sockets  
- AnimNotifyState spans the attack animation  
- Sweep trace between previous and current socket positions  
- Per‑swing hit registry ensures single damage application  

---

## Debugging Notes
### Issue: Socket transforms incorrect  
Cause: Weapon skeletal mesh had no skin weights  
Fix: Switched to static mesh weapon

### Issue: Trace visually intersecting but not hitting  
Cause: Collision channel mismatch  
Fix: Capsule set to block Visibility

### Issue: Multiple hits per swing  
Fix: Added TSet to track hit actors per swing  

---

## Future Work
- Weapon trails  
- Per‑weapon hitboxes  
- Directional hit detection  
