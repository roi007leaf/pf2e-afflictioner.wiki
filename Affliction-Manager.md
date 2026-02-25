# Affliction Manager

The Affliction Manager is the central UI for viewing and controlling all active afflictions. It is accessible to the GM at any time and provides full manual control over every tracked affliction.

---

## Opening the Manager

There are three ways to open the Affliction Manager:

1. **Token HUD:** Right-click any token and click the **biohazard (☣) icon** in the HUD. This opens the manager filtered to that token's afflictions.
2. **Token Tools Button:** If the [Use Token Tools Button](Settings#use-token-tools-button) setting is enabled, the biohazard button appears in the left-side scene controls instead of the HUD. It glows red when the selected token has active afflictions.
3. **Macro / API:** Call `game.modules.get('pf2e-afflictioner').api.openManager()` from a macro. Optionally pass a token ID to filter: `openManager({ filterTokenId: tokenId })`.

---

## Tabs

The Affliction Manager has two tabs:

- **Afflictions** — view and manage active afflictions on tokens (the default view, described below).
- **Coatings** — view and manage weapon coatings. Shows all active coatings across tokens in the scene, with controls to remove coatings or apply new ones. See [Weapon Coating](Weapon-Coating) for details.

The Coatings tab displays a badge count when active coatings exist.

---

## Overview

The Afflictions tab displays a list of all afflictions for the selected token (or all tokens in the scene if opened without a filter). Each affliction entry shows:

- **Name** and **type** (poison / disease / curse)
- **Current stage** and total number of stages
- **DC** for saves
- **Status flags:** virulent, in onset, needs initial save, etc.
- **Stage effects** for the current stage (conditions, damage, weakness)
- **Duration info:** time elapsed, onset remaining, max duration

---

## Actions

### Add Affliction

Opens the **Add Affliction Dialog**, which provides three ways to add an affliction to the token:

- **From Actor Items:** Browse the token's own inventory for poison/disease/curse items and apply one directly.
- **Compendium Search:** Search the PF2e compendium for affliction items.
- **Drag and Drop:** Drag an item from any actor sheet or compendium onto the dialog.
- **Manual Entry:** Enter name, type, DC, stages, and effects by hand.

### Remove Affliction

Removes the affliction from the token entirely. Stage effects (conditions, etc.) that were applied by this affliction are also removed.

### Clear All Afflictions

Removes all afflictions from the token at once and cleans up any applied effects.

### Edit Affliction

Opens the [Affliction Editor](Affliction-Editor) for this specific affliction's definition. Changes made here are saved as a custom definition and override the default parsed data going forward.

---

## Stage Controls

For each affliction, the following manual stage controls are available:

### Progress Stage

Manually advances the affliction to the next stage. The old stage's effects are removed and the new stage's effects are applied. If the affliction is already at the final stage, it stays there.

### Regress Stage

Manually moves the affliction back one stage. Useful if the GM decides to override a save result or apply an item effect. Manual regression cannot reduce the stage below Stage 1 — a notification is shown if attempted. To cure the affliction entirely, use **Remove Affliction** instead.

---

## Save Controls

### Roll Save

Triggers the save prompt for the selected affliction immediately, regardless of timing. Useful for:

- Prompting a save manually outside of combat.
- Re-prompting a save that was missed.

### Roll Damage

Manually triggers a damage roll for the current stage's damage effect (if the stage has one). This does not advance or change the stage.

---

## Treatment and Counteraction

### Treat Affliction

Opens a Medicine check prompt for a character to attempt **Treat Poison** or **Treat Disease**. See [Treatment](Treatment-and-Medicine).

### Counteract Affliction

Opens the counteract dialog, allowing a caster to select a spell entry and counteract rank. See [Counteract](Counteract).

---

## Auto-Refresh

The manager automatically refreshes its display when:

- A combat turn or round changes.
- World time advances.
- A token's affliction data is updated from any client.

This means the manager stays current without requiring manual refreshes.

---

## Drag and Drop Support

You can drag a poison or disease item directly from an actor sheet or compendium and drop it onto the Affliction Manager to add it to the current token. The module will parse the item and populate the affliction definition automatically.

> **Note:** Curse-only items are not accepted via drag-and-drop. The Manager validates that the item has the `poison` or `disease` trait. Curse items must be added through the **Add Affliction** dialog instead.

---

## Affliction Monitor

The **Affliction Monitor** is a floating biohazard icon that appears at the corner of the screen when any token in the scene has active afflictions. It shows:

- A **badge count** of total active afflictions.
- A **pulsing animation** when an affliction needs attention (save overdue, onset expired, or duration exceeded).
- A **hover tooltip** listing affliction names, current stage, token names, and time until next save.

Click the monitor to open the Affliction Manager. The monitor is draggable (position persists across sessions) and only appears when the [Show Visual Indicators](Settings#show-visual-indicators) setting is enabled.
