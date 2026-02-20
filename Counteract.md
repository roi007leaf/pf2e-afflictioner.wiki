# Counteract

Spells and abilities can attempt to neutralize an active affliction. PF2e Afflictioner handles the full counteract workflow, and also supports the special stage-reduction behavior of **Cleanse Affliction** (rank 2).

---

## How Counteracting Works

Counteracting an affliction compares:

1. The **counteract rank** of the spell or ability.
2. The **affliction rank** (determined from the affliction's source level, calculated as `ceil(level / 2)`).
3. The **degree of success** of the counteract check roll.

When counteracting succeeds, the **affliction is fully removed** (cured). The counteract rules do not produce a stage-reduction outcome — that is a separate mechanic handled only by *Cleanse Affliction* at rank 2 (see below).

---

## Rank Comparison Rules

The result determines the maximum affliction rank that can be counteracted:

| Degree of Success | Can Counteract If… |
| --- | --- |
| **Critical Success** | Affliction rank ≤ counteract rank + 3 |
| **Success** | Affliction rank ≤ counteract rank + 1 |
| **Failure** | Affliction rank < counteract rank (strictly lower) |
| **Critical Failure** | Cannot counteract (always fails) |

If the rank check passes, the affliction is **removed entirely**. If it fails, nothing happens.

For example: a rank 3 counteract check on a Critical Success can remove an affliction up to rank 6. On a Success, it can remove up to rank 4.

---

## Initiating a Counteract

### From the Affliction Manager

1. Open the [Affliction Manager](Affliction-Manager) for the afflicted token.
2. Find the affliction to counteract.
3. Click **Counteract Affliction**.
4. A dialog opens with three configurable fields:
   - **Counteract Rank** — the rank of the counteract attempt (pre-filled from the affliction rank as a starting guess; edit to match the actual spell rank).
   - **Counteract DC** — the DC of the check (defaults to the affliction's DC; can be overridden).
   - **Check Type** — the roll to use: any spellcasting entry from the caster's sheet, or a skill (Medicine, Religion, Nature, Arcana, etc.).
5. Click **Create Counteract Prompt**. A chat message with a **"Roll [Check Type] Check"** button appears.
6. The caster's player clicks the roll button.
7. The module compares the result to the DC and the affliction rank, then applies consequences.

### Automatically via Cleanse Affliction

When the spell *Cleanse Affliction* is cast and a chat card appears, the module automatically injects buttons to target afflicted tokens. The behavior depends on spell rank:

- **Rank 2 (base cast):** Each affliction button directly reduces the stage by 1 (no roll required). This reduction can only be applied **once per affliction** (tracked by a `cleansedOnce` flag). Afflictions at Stage 1 cannot be reduced this way.
- **Rank 3:** Targets poisons and diseases only; goes through the full counteract roll flow.
- **Rank 4+:** Targets all affliction types; goes through the full counteract roll flow.

---

## Counteract Check Type

The dialog allows choosing any of the following to roll:

- **Spellcasting entries** — detected from the currently selected caster token (e.g., Arcane Spellcasting, Divine Spellcasting). Uses the entry's statistic check.
- **Skills** — Medicine, Religion, Nature, Arcana, Occultism, and all other standard skills. Uses the caster token's skill modifier.

If no caster token is selected when the button is clicked, the module uses the first controlled token as the caster.

---

## Outcomes

### Counteract Succeeds (rank check passes)

- The affliction is **removed entirely** from the token.
- All stage effects (conditions, damage, weakness) are cleaned up.
- The visual indicator is removed if no other afflictions remain.
- A notification is posted to chat.

### Counteract Fails (rank check fails)

- The affliction is unchanged.
- A failure notification is posted.

---

## Spells That Work With This Feature

The module has specific integration for:

- **Cleanse Affliction** — automatically detected by name from the spell's chat card
- Any other counteract spell routed through the [Affliction Manager](Affliction-Manager)'s **Counteract Affliction** button

The GM can also use the Affliction Manager's Counteract button with any check type to represent other counteract abilities (e.g., class abilities, item uses).

---

## Limitations

- The **Cleanse Affliction** auto-injection on the chat card is triggered only when the spell name matches. Other counteract spells require using the Affliction Manager button.
- The module does not verify whether the spell has the appropriate counteract trait — it's the GM's responsibility to use the correct ability.
- If no token is controlled when clicking the roll button, the module warns the user and does not roll.
