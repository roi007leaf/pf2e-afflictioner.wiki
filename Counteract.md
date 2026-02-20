# Counteract

Spells and abilities with the counteract trait can attempt to neutralize an active affliction. PF2e Afflictioner handles the full counteract workflow following official PF2e rules.

---

## How Counteracting Works

Counteracting an affliction compares:

1. The **counteract rank** of the spell or ability (typically half the spell's rank, rounded up).
2. The **affliction rank** (determined from the affliction's source level).
3. The **degree of success** of the counteract check roll.

The interaction of these values determines whether the affliction is cured, reduced, or unaffected.

---

## Counteract Rank vs. Affliction Rank

The affliction's rank is calculated as: `ceil(level / 2)`

For example, a level 6 affliction has rank 3.

| Counteract Roll Result | Counteract ≥ Affliction Rank | Counteract < Affliction Rank |
| --- | --- | --- |
| **Critical Success** | Cured (or advance stage if Stage > 1) | Reduce 1 stage |
| **Success** | Reduce 1 stage | No effect |
| **Failure** | No effect | No effect |
| **Critical Failure** | No effect | No effect |

> The "advance stage" behavior on critical success against a higher-stage affliction represents the official rule where counteract can push an affliction back toward cured through forced stage reduction.

---

## Initiating a Counteract

### From the Affliction Manager

1. Open the [Affliction Manager](Affliction-Manager) for the afflicted token.
2. Find the affliction to counteract.
3. Click **Counteract Affliction**.
4. A dialog opens asking the caster to:
   - Select which **spell entry** they're using (from the caster actor's spell lists).
   - Confirm the **counteract rank** of the spell.
5. A chat message with a **"Roll Counteract Check"** button appears.
6. The caster's player clicks the button.
7. The module compares the result to the affliction rank and applies consequences.

---

## Counteract Check Roll

The counteract check uses the spellcasting ability modifier of the selected spell entry. This is the standard PF2e counteract roll (spellcasting tradition check vs. the affliction's DC).

---

## Outcomes

### Cured

If the affliction is cured:

- It is removed from the token entirely.
- All stage effects are cleaned up.
- A success notification appears in chat.

### Stage Reduced

If the affliction is reduced by one stage:

- Stage effects are updated (old stage removed, new stage applied).
- The affliction remains active but at a lower stage.

### No Effect

If the counteract fails:

- The affliction is unchanged.
- A failure notification appears in chat.

---

## Spells That Counteract Afflictions

Common spells that can counteract afflictions:

- **Cleanse Affliction** — 1-action spell, targets one creature
- **Neutralize Poison** — Targets one creature with a poison affliction
- **Remove Curse** — Targets one creature with a curse affliction
- **Remove Disease** — Targets one creature with a disease affliction
- **Restoration** — Can reduce certain afflictions in some conditions

Any spell or ability with the `counteract` trait and the relevant opposing trait can be used. The GM selects the spell entry when initiating the counteract.

---

## Limitations

- Counteracting requires an active caster actor to be targeted or selected.
- The caster must have at least one spell entry in their sheet.
- The module does not verify whether the spell has the appropriate trait (e.g., a fire spell cannot counteract a cold effect). It's the GM's responsibility to use the correct spell.
