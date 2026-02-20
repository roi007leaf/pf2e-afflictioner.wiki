# Getting Started

This page walks through the typical workflow for using PF2e Afflictioner at the table, from the moment a poison is applied to the moment it's cured or expires.

---

## The Basic Flow

```text
Item rolled in chat
      ↓
Module auto-detects affliction
      ↓
Initial save prompted (if required)
      ↓
  [Save Failed] → Affliction applied to token
      ↓
Each combat turn: save prompted
      ↓
  [Success/Crit] → Stage reduced / affliction cured
  [Failure/Crit] → Stage advanced / worse effects
      ↓
Stage effects applied (conditions, damage, weakness)
      ↓
Affliction expires at max duration OR is cured
```

---

## Step 1: Apply an Affliction

### Via Automatic Detection (Recommended)

When a GM or player uses an affliction item (e.g., a poison attack or a disease-causing spell), the module automatically detects it from the chat message:

1. A creature makes an attack with a poison item (e.g., dagger with Black Adder Venom).
2. The chat card appears with the attack result.
3. PF2e Afflictioner detects the poison trait on the item.
4. An **"Apply Affliction to Target"** button appears in chat (visible to the GM).
5. Clicking it applies the affliction to the targeted token and triggers the initial save.

See [Auto-Detection](Auto-Detection) for more details on how detection works.

### Via the Affliction Manager

You can manually add any affliction:

1. Click the **biohazard icon** (☣) on the Token HUD (right-click a token).
2. The [Affliction Manager](Affliction-Manager) opens.
3. Click **Add Affliction** and choose from actor items, compendium search, or manual entry.

### Via Drag and Drop

Drag a poison or disease item from an actor's inventory or a compendium directly onto the open **Affliction Manager** window to apply it to the current token. Curse-only items are not accepted via drag-and-drop — add them through the **Add Affliction** dialog instead.

---

## Step 2: Initial Save

Once an affliction is applied, the target may need to make an initial saving throw:

- The save type and DC are parsed from the item automatically.
- A chat message appears asking the target to roll their save.
- The result is automatically compared to the DC.
- On a **success or critical success**, the affliction is removed.
- On a **failure or critical failure**, the affliction takes hold and moves to Stage 1 (or an onset period begins).

If **Save Confirmation** is enabled in settings, the GM reviews the result before consequences are applied — useful for allowing Hero Points.

See [Saving Throws](Saving-Throws) for full details.

---

## Step 3: Onset (if applicable)

Some afflictions have an **onset** period before they become active (e.g., "Onset 1 minute"). During this time:

- The affliction is tracked but no saves are prompted.
- The onset timer counts down in combat rounds or world time.
- Once onset expires, the affliction becomes active and saves begin.

---

## Step 4: Combat Saves

While the affliction is active and the creature is in combat:

- **On the afflicted token's turn**, the module checks if a save is due.
- A save prompt appears in chat.
- The player (or GM for NPCs) rolls the save.
- Based on the result, the affliction **progresses** to a worse stage or **regresses** to a better one.

Stage effects (conditions like Sickened, damage, weakness) are applied and removed automatically as stages change.

See [Stages & Progression](Affliction-Stages-and-Progression) and [Conditions & Effects](Conditions-and-Effects).

---

## Step 5: Treatment and Counteraction

While afflicted, characters can take additional actions to help:

- **Medicine (Treat Poison/Disease):** A character with the Treat Poison action can make a Medicine check. A success grants a +2 circumstance bonus to the next save; a critical success grants +4. See [Treatment](Treatment-and-Medicine).

- **Counteract Spells:** Spells like *Cleanse Affliction* or *Neutralize Poison* can counteract afflictions. The module handles the counteract rank comparison automatically. See [Counteract](Counteract).

---

## Step 6: Resolution

An affliction ends when:

- The target critically succeeds on a save (or succeeds twice for virulent afflictions).
- The affliction is **manually removed** from the Affliction Manager.
- The **maximum duration** is reached (if the affliction has one).
- The affliction is successfully **counteracted**.

---

## Visual Indicators

Tokens with active afflictions display a subtle **red tint** to make them easy to identify at a glance. The GM can also use the **Affliction Monitor** indicator at the bottom of the screen to quickly see all afflicted tokens in the scene.

---

## Tips for GMs

- Enable **Save Confirmation** if your players use Hero Points frequently — it lets you pause before applying consequences.
- Enable **Anonymize Save Messages** if you don't want players to know what affliction they're fighting.
- Use the **Affliction Editor** to customize bundled definitions or create new ones for homebrew poisons.
- The **Biohazard button** on the token HUD is only visible to the GM.
