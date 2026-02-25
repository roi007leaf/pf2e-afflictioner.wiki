# Feat Support

PF2e Afflictioner automatically detects and applies several PF2e feats that interact with afflictions. Feats are detected by slug on the actor — no manual configuration required.

---

## Fast Recovery

**Feat slug:** `fast-recovery`

A Constitution general feat that improves stage regression on successful saves.

| Save Degree | Normal | With Fast Recovery | With Fast Recovery (Virulent) |
| --- | --- | --- | --- |
| Critical Success | −2 stages | −3 stages | −2 stages |
| Success | −1 stage | −2 stages | −1 stage |
| Failure | +1 stage | +1 stage | +1 stage |
| Critical Failure | +2 stages | +2 stages | +2 stages |

The module detects this feat on the afflicted actor and applies the enhanced stage change automatically during save resolution.

---

## Pernicious Poison

**Feat slug:** `pernicious-poison`

An Alchemist class feat. When an afflicted creature rolls a save against one of your poisons and does **not** get a critical success, the creature takes poison damage equal to the poison's level (minimum 1).

The module:
- Detects this feat on the **source actor** (the one who applied the poison).
- When a save is rolled and the result is not a critical success, automatically deals the bonus damage.
- Marks the save button with a skull-and-crossbones icon when this feat will trigger.

---

## Blowgun Poisoner

**Feat slug:** `blowgun-poisoner`

An Alchemist class feat. On a critical hit with a blowgun poison, the target's initial save degree is **downgraded** by one step:

| Original Degree | Downgraded To |
| --- | --- |
| Critical Success | Success |
| Success | Failure |
| Failure | Critical Failure |
| Critical Failure | Critical Failure (no change) |

The module detects this feat on the attacker and applies the degree degradation when processing the initial save for a blowgun-delivered poison.

---

## Toxicologist

**Feat slug:** contains `toxicologist`

An Alchemist research field. When coating a weapon with poison, the module offers a choice to **swap poison damage to acid damage** on all stages.

This is presented as a dialog during the [Weapon Coating](Weapon-Coating) flow. The swap applies to the coating's affliction data before it's stored, so the acid damage is dealt on hit.

---

## Vishkanya Envenom / Enhance Venom

**Action slugs:** `envenom`, `lesser-enhance-venom`, `moderate-enhance-venom`, `greater-enhance-venom`

The module fully supports the Vishkanya ancestry's venom system:

1. **Detection:** When Envenom or an Enhance Venom action is used in chat, the module recognizes it and shows a "Coat Weapon" button.
2. **Tier calculation:** The highest venom tier the actor qualifies for is used automatically:

| Feat | Venom Name | Stage Damage |
| --- | --- | --- |
| Base (Envenom) | Minor Vishkanyan Venom | 1d4 / 1d4 / 1d4 |
| Lesser Enhance Venom | Lesser Vishkanyan Venom | 1d6 / 1d6 / 2d6 |
| Moderate Enhance Venom | Moderate Vishkanyan Venom | 3d6 / 4d6 / 5d6 |
| Greater Enhance Venom | Greater Vishkanyan Venom | 7d6 / 9d6 / 11d6 |

All tiers have 3 stages with 1-round duration each and a 6-round max duration. The DC is set to the actor's class DC.

3. **Virulent:** If the actor has the `vicious-venom` feat, the venom is marked as virulent.
4. **Flow:** After detection, the standard [Weapon Coating](Weapon-Coating) flow applies — weapon selection, optional duration prompt, and coating application.

---

## Debilitating Venom

**Feat slug:** `debilitating-venom`

A Vishkanya feat. When coating a weapon with Vishkanyan Venom, the module prompts for a debilitation choice:

### Hampering
Adds a status penalty to Speed on all stages:
- **Stages 1–2:** –5-foot status penalty to Speed
- **Stage 3:** –10-foot status penalty to Speed

### Stumbling
Adds Off-Guard and speed penalties at higher stages:
- **Stage 1:** No additional effect
- **Stage 2:** Off-Guard condition
- **Stage 3:** Off-Guard condition + –5-foot status penalty to Speed

The chosen debilitation is applied to the coating's affliction data before storage, so effects are delivered automatically when the poison takes hold.
