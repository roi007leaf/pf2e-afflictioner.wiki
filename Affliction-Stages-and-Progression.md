# Affliction Stages and Progression

Afflictions in PF2e are multi-stage effects that get better or worse based on saving throw results. This page explains how stages work, how they advance and regress, and the special rules for virulent and multiple-exposure afflictions.

---

## Stage Structure

Each affliction has one or more **stages**, numbered starting from 1. Each stage defines:

- **Effects** — Conditions, persistent damage, or weakness applied while at this stage
- **Duration** — How long the token remains at this stage before another save is required

### Stage 0: Cured

Stage 0 is not a real stage — it means the affliction has been fully removed. When a token regresses below Stage 1, the affliction is cured and removed from tracking.

### Final Stage

Some afflictions have a final stage that can cause death or a permanent condition. This is defined in the stage data. If the final stage has an `isDead` flag, reaching it applies a special "dying" or "dead" marker.

---

## Stage Progression

After each save, the stage changes based on the **degree of success**:

| Result | Effect |
| --- | --- |
| **Critical Success** | Regress 2 stages (or 1 stage if virulent — see below) |
| **Success** | Regress 1 stage |
| **Failure** | Advance 1 stage |
| **Critical Failure** | Advance 2 stages |

Stage regression below Stage 1 cures the affliction. Stage advancement beyond the final stage stays at the final stage.

---

## Virulent Trait

Afflictions with the **virulent** trait are harder to cure. The stage regression rules are modified:

| Result | Normal | Virulent |
| --- | --- | --- |
| **Critical Success** | −2 stages | −1 stage |
| **Success** | −1 stage | No change (but counts as 1 success) |

For virulent afflictions, a token must **succeed twice in a row** (or critically succeed once) to reduce by 1 stage. The module tracks consecutive success streaks internally. If a failure occurs, the streak resets.

---

## Onset

Some afflictions have an **onset** period before they become active. During onset:

- The affliction is tracked but effects are not yet applied.
- No saves are prompted.
- The onset timer counts down in combat rounds or world-time seconds.
- Once onset expires, the affliction moves to Stage 1 and effects are applied.

Onset is displayed in the [Affliction Manager](Affliction-Manager) as "In Onset" with the remaining time.

---

## Maximum Duration

Some afflictions have a **maximum duration** after which they automatically expire regardless of stage. This is tracked as elapsed time (in seconds) or elapsed combat rounds.

When the max duration is reached:

- The affliction is removed from the token.
- All stage effects are cleaned up.
- A chat notification is posted.

---

## Stage Effects Applied Automatically

When a token's stage changes, the module:

1. **Removes** all effects from the previous stage (conditions, damage effects, weakness effects).
2. **Applies** all effects for the new stage.

This includes:

- **Conditions** — Applied as PF2e conditions on the actor (e.g., Sickened 1, Enfeebled 2).
- **Persistent Damage** — Applied as a persistent damage effect.
- **Weakness** — Applied as a weakness effect on the actor.

See [Conditions & Effects](Conditions-and-Effects) for details on how each effect type is handled.

---

## Multiple Exposure

When a token is exposed to the same affliction a second time while already afflicted, the rules differ by affliction type:

### Poisons

For poisons, re-exposure still triggers an **initial saving throw** against the same DC:

- **Success or Critical Success:** No additional effect.
- **Failure:** The existing poison stage advances by 1.
- **Critical Failure:** The existing poison stage advances by 2.

The new exposure does not create a separate affliction entry — instead it modifies the existing one.

### Diseases and Curses

For diseases and curses, re-exposure behavior depends entirely on whether the affliction has a `multipleExposure` definition (parsed from the item's description text):

- **No `multipleExposure` defined:** Re-exposure has no effect. A notification is shown informing the GM.
- **`multipleExposure` defined:** The current stage is immediately advanced by `stageIncrease` (a value parsed from the description, e.g., "advance 1 stage"). If the affliction also defines a `minStage`, re-exposure only applies if the current stage is at or above that minimum.

The module parses patterns like "each time you're exposed, increase stage by 1" or "multiple exposures advance the stage by 2" from the description text to populate the `multipleExposure` definition.

---

## Manual Stage Control

The GM can manually advance or regress any stage at any time using the [Affliction Manager](Affliction-Manager)'s **Progress Stage** and **Regress Stage** buttons. This bypasses save results and is useful for:

- Narrative overrides.
- Correcting mistakes.
- Testing and debugging.

---

## Stage Duration Timing

The timing of saves depends on the module settings:

### In Combat

By default, saves are prompted on the **afflicted token's turn** in the initiative order. With **Use Application Initiative** enabled, saves trigger on the initiative value at which the affliction was originally applied.

### Out of Combat

Saves out of combat are only prompted if **Auto-Prompt Saves (Out of Combat)** is enabled. World time is used to determine when a save is due based on the stage's duration unit (rounds, minutes, hours, days).
