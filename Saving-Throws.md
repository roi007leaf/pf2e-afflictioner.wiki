# Saving Throws

PF2e Afflictioner automates the timing, prompting, and resolution of affliction saving throws. This page covers how saves work from start to finish.

---

## Save Types

Each affliction specifies a save type, typically one of:

- **Fortitude** — Most poisons and diseases
- **Will** — Most curses
- **Reflex** — Uncommon, some environmental afflictions

The save type is parsed from the item and displayed in all save prompts.

---

## Initial Save

When an affliction is first applied, the target may need an **initial saving throw** to resist the affliction entirely:

1. The module creates a chat message prompting the target to roll.
2. The appropriate save type and DC are shown.
3. The target rolls (either the player or the GM for NPCs).
4. The module compares the total to the DC.

| Result | Outcome |
| --- | --- |
| **Critical Success** | Affliction removed — not affected |
| **Success** | Affliction removed — not affected |
| **Failure** | Affliction takes hold at Stage 1 |
| **Critical Failure** | Affliction takes hold at Stage 2 (or Stage 1 if only 1 stage exists) |

### Mysterious Initial Save

If **GM Rolls Mysterious Saves** is enabled, the initial save is rolled privately by the GM. Players only see a vague notification that a save was made. This is useful for afflictions the character doesn't know they were exposed to.

---

## Ongoing Saves (Stage Saves)

Once afflicted, the token must make saves periodically to improve or worsen:

1. On the token's turn in combat (or at the right world-time interval), a chat message prompts a save.
2. The current stage and DC are shown.
3. The save is rolled.
4. The stage changes according to the result — see [Stages & Progression](Affliction-Stages-and-Progression).

---

## Degree of Success Calculation

The module calculates degree of success using standard PF2e rules:

- Roll total **≥ DC + 10** → Critical Success
- Roll total **≥ DC** → Success
- Roll total **< DC** → Failure
- Roll total **< DC − 10** → Critical Failure

The d20 die value is checked for natural 20s and 1s, which can bump the degree up or down by one step per the PF2e rules.

---

## Save Confirmation

When **Require Save Confirmation** is enabled in settings, the full save workflow gains an additional step:

1. The player rolls the save as normal.
2. Instead of immediately applying consequences, a **confirmation message** appears in chat.
3. The message shows the roll result, degree, and what the consequence would be.
4. A **"Apply Consequences"** button appears — only the GM can click it.
5. Until the GM clicks the button, the original save button is **locked** for all clients (preventing re-rolls or duplicate submissions).
6. The GM clicks "Apply Consequences" and the result is applied.

This workflow supports **Hero Points**: the GM can hold off on clicking "Apply Consequences" while the player uses a Hero Point to reroll. After the reroll, the GM confirms the final result.

### Reroll Support

When a player rerolls (via Hero Points or an ability), the module detects the reroll and preserves the pending confirmation state so the new roll feeds into the same confirmation flow.

---

## Button Locking and Unlocking

To prevent duplicate save submissions in multiplayer:

- When a save button is clicked, it is **disabled** for all connected clients via socket synchronization.
- If Save Confirmation is enabled, the button remains locked until the GM confirms.
- If Save Confirmation is disabled, the button is unlocked after consequences are applied.
- If the GM cancels or an error occurs, the button can be re-enabled.

---

## Treatment Bonuses

Before rolling a stage save, a character may have been treated by a Medicine check. If a treatment bonus is active:

- It appears as a **circumstance bonus** on the save roll prompt.
- The bonus is automatically applied to the die total.
- Treatment is tracked as "used this stage" — it cannot be applied multiple times for the same stage.

See [Treatment](Treatment-and-Medicine) for how bonuses are granted.

---

## Save Prompts and Anonymization

When **Anonymize Save Messages** is enabled:

- Players see only "Save Required" without the affliction name, type, or stage.
- The save type and DC are still shown (since the character would know they need to save).
- The GM still sees full details in their own chat view.

---

## Manual Save Triggering

The GM can trigger a save manually at any time using the **Roll Save** button in the [Affliction Manager](Affliction-Manager). This is useful for:

- Triggering a missed save.
- Testing affliction behavior.
- Out-of-combat saves when **Auto-Prompt Saves** is disabled.
