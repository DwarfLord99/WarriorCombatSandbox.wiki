# Combat System

The Combat System handles all gameplay logic related to attacking, hit detection, damage, and animation‑driven combat flow.  
It is built to be modular, data‑driven, and scalable for future abilities, combos, and advanced combat features.

---

## Architecture Breakdown

### Character
- Receives player input  
- Converts input into an `EAbilityInput` enum value  
- Looks up the ability in the `AbilityMap`  
- Calls `CombatComponent->TryUseAbility(AbilityData)`  
- Does not contain combat logic — only routing  

### CombatComponent
Responsible for executing abilities:

- Validates ability usage (rage cost, cooldown, etc.)  
- Plays the ability montage  
- Stores `CurrentAbilityData`  
- Handles hit traces  
- Applies damage  
- Triggers hit reactions  

### AbilityData
Each ability is defined by a `UAbilityData` asset containing:

- Damage amount  
- Rage cost  
- Montage reference  
- Trace radius, length, and socket  
- Optional movement lock settings  
- Optional stagger/poise values  
- Optional cooldown  

This makes abilities fully modular and editable in the editor.

---

## Combat Flow

The combat system follows a clear, modular pipeline:

Input → EAbilityInput → AbilityMap → AbilityData → CombatComponent → Montage → Notify → Trace → Hit → Damage

### 1. Player presses an attack button
The Character receives input and calls:

DoAttack(EAbilityInput::BasicAttack)

### 2. Character retrieves the ability
The Character looks up the ability in the AbilityMap:

Ability = AbilityMap[InputType]

### 3. CombatComponent executes the ability
- Validates rage cost  
- Plays the montage from AbilityData  
- Stores CurrentAbilityData  

### 4. Montage notify fires
A notify placed in the animation triggers the hit trace.

### 5. Trace detects hit
- Uses AbilityData’s trace radius, length, and socket  
- Can be a sphere, capsule, or line trace  

### 6. Damage is applied
If a target is hit:

- CombatComponent calls ApplyDamage()  
- Target’s HealthComponent reduces health  
- Hit reaction montage may play  

---

## Hit Detection

## Hit Detection

Hit detection is animation‑driven:

- Notifies placed in montages define active frames  
- Traces use AbilityData parameters  
- Supports different arcs and ranges per ability  
- Allows heavy attacks to have larger hitboxes  
- Allows skills to have unique trace shapes  

### Trace Parameters (from AbilityData)

- Trace radius  
- Trace length  
- Start socket  
- End socket or forward vector  
- Collision channel  

These allow each ability to define its own hitbox behavior.

---

## Damage Pipeline

1. Trace finds a target  
2. `OnAttackHit()` is called  
3. Damage is applied using AbilityData’s damage value  
4. Target’s HealthComponent processes the damage  
5. Hit reaction montage plays (if any)  

Damage is fully data‑driven and does not require per‑ability C++ code.

---

## Debugging Tools & Tips

### Verify montage notifies
If an attack animation plays but deals no damage:
- The notify may be missing  
- The notify may be placed too early or too late  
- The montage may be using a different slot than expected  

### Log ability usage
Inside TryUseAbility(), log the ability name and damage:

UE_LOG(LogTemp, Warning, TEXT("Using ability: %s, Damage: %f"),
    *Ability->GetName(),
    Ability->DamageAmount);

This confirms the correct AbilityData is being used.

### Visualize traces
Enable debug drawing to confirm:
- Trace direction  
- Trace radius  
- Trace length  
- Whether the trace intersects the dummy  

### Compare basic vs heavy attack
If one attack works and the other doesn’t, the issue is usually:
- Missing notify  
- Wrong trace socket  
- Incorrect trace radius or length  
- Montage slot mismatch  

---

## Future Expansion

The Combat System is designed to support:

- Combo chains  
- Branching combos  
- Input buffering  
- Attack cancel windows  
- Directional attacks  
- Air attacks  
- Dash attacks  
- Poise / stagger system  
- Status effects  
- Enemy combat AI  

The current architecture already supports these features with minimal changes.

---

## Summary

The Combat System is:

- **Modular** — logic lives in CombatComponent  
- **Data‑driven** — AbilityData defines ability behavior  
- **Scalable** — AbilityMap + enum routing supports unlimited abilities  
- **Animation‑driven** — montages + notifies control hit timing  
- **Future‑proof** — ready for combos, UI, and advanced combat features  

This system forms the foundation of the entire gameplay experience.
