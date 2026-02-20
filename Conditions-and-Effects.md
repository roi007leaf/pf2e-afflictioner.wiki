# Conditions and Effects

Each stage of an affliction can apply various effects to the afflicted token. PF2e Afflictioner applies and removes these effects automatically as stages change.

---

## Types of Stage Effects

### Conditions

Conditions are standard PF2e status conditions such as Sickened, Enfeebled, Clumsy, or Frightened. Each stage may specify:

- **Condition name** — e.g., `sickened`, `enfeebled`, `blinded`
- **Value** — For valued conditions (Sickened 1, Enfeebled 2, etc.). Valueless conditions (blinded, prone, etc.) have no value.

Conditions are applied to the actor using the PF2e system's condition API. When the stage changes, old conditions are removed and new ones are applied.

#### Condition Stacking

PF2e Afflictioner follows the official **condition stacking rules**:

- Multiple sources of the same condition can exist on an actor (e.g., Sickened from the affliction + Sickened from a different source).
- The **highest value** from all sources is the effective condition value.
- Removing one source does not remove the condition if another source is still active.

The module tracks which conditions were applied by each specific affliction, so it only removes its own conditions when a stage changes — not conditions applied by other effects.

#### Valueless Conditions

The following conditions do not have numeric values and are applied as simple on/off states:

- blinded, broken, concealed, confused, controlled, dazzled, deafened, doomed, fatigued, fleeing, friendly, grabbed, helpful, hidden, hostile, immobilized, indifferent, invisible, paralyzed, petrified, prone, quickened, restrained, sickened (if no value listed), slowed, stunned (if no value listed), unconscious, undetected, unfriendly, unnoticed, wounded

---

### Persistent Damage

Some stages deal **persistent damage** each round. This is expressed as a damage formula and damage type, e.g., `2d6 poison` or `1d4 fire`.

The module creates a PF2e **persistent damage effect** on the actor. This effect:

- Triggers automatically on the actor's turn in combat.
- Can be removed via the standard PF2e "flat check to end persistent damage" mechanic.
- Is removed when the stage changes or the affliction is cured.

---

### Weakness

Some stages grant a **weakness** to a damage type, e.g., Weakness 5 to fire. The module applies a PF2e weakness effect to the actor.

Weakness effects are removed when the stage changes or the affliction is cured.

---

### Manual Handling Required

Some stage effects are complex enough that they cannot be applied automatically (e.g., a specific ability score reduction, a unique effect not representable as a standard condition). These stages are flagged as `requiresManualHandling = true`.

When such a stage is reached, the module posts a reminder in chat telling the GM to manually apply the effect. The GM is responsible for tracking it.

---

## Effect Application Timing

Effects are applied and removed **immediately** when the stage changes:

1. All effects from the **previous stage** are removed from the actor.
2. All effects from the **new stage** are applied to the actor.

This happens synchronously as part of save consequence processing.

---

## Effect Cleanup on Cure

When an affliction is cured (stage drops to 0) or removed:

- All conditions, persistent damage effects, and weakness effects applied by this affliction are removed.
- Only this affliction's effects are removed — effects from other sources are preserved.

---

## Viewing Current Stage Effects

In the [Affliction Manager](Affliction-Manager), the current stage's effects are summarized in each affliction's row. The full stage data (including future stages) can be viewed by opening the [Affliction Editor](Affliction-Editor) for that affliction.

---

## Custom Effects via Affliction Editor

If an affliction's stage effects are parsed incorrectly, or you want to add homebrew effects, use the [Affliction Editor](Affliction-Editor) to manually define each stage's conditions, damage, and weakness values.
