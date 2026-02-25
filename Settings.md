# Settings

All PF2e Afflictioner settings are GM-only and can be found under **Game Settings > Configure Settings > Module Settings > PF2e Afflictioner**.

---

## World Settings

### Show Visual Indicators

**Default:** Enabled

When enabled, tokens with active afflictions display a subtle red tint. This provides a quick visual cue to the GM that a token is afflicted. Disabling this removes the visual effect without affecting tracking.

---

### Auto-Detect Afflictions

**Default:** Enabled

When enabled, the module monitors chat messages for poison, disease, and curse items being used. When detected, it automatically parses the affliction data and shows an **"Apply Affliction to Target"** button in chat.

Disable this if you want to apply all afflictions manually via the [Affliction Manager](Affliction-Manager).

See [Auto-Detection](Auto-Detection) for how detection works.

---

### Auto-Prompt Saves (Out of Combat)

**Default:** Disabled

When enabled, the module uses world time to prompt saves even when the party is not in combat. Saves are triggered based on the affliction's stage duration (e.g., every 10 minutes for a slow-acting disease).

When disabled, saves are only prompted during combat (on the afflicted token's turn).

> **Note:** This requires the PF2e system's world time to be advancing. It works best with the "Simple Calendar" or similar time-tracking module.

---

### Integrate with Storyframe

**Default:** Disabled

When enabled, the module will route save prompts through the [Storyframe](https://foundryvtt.com/packages/storyframe) module (if installed and active). This allows Storyframe to intercept rolls for narrative framing.

This setting has no effect if Storyframe is not installed.

---

### Require Save Confirmation

**Default:** Disabled

When enabled, after a player rolls a save, the GM receives a **"Apply Consequences"** button in a confirmation chat message before the save result is actually applied. This pause allows the GM to:

- Let the player spend a **Hero Point** to reroll.
- Override the result for narrative reasons.
- Verify the roll before the game state changes.

Until the GM clicks "Apply Consequences", the save button in the original message is locked for all clients.

See [Saving Throws — Save Confirmation](Saving-Throws#save-confirmation) for full details.

---

### Anonymize Save Messages

**Default:** Disabled

When enabled, players see only a generic "Save Required" message in chat without knowing the name, type, or stage of the affliction. The GM still sees full details.

Useful for:

- Mysterious afflictions the characters haven't identified.
- Building tension when players don't know what's affecting them.

---

### GM Rolls Mysterious Initial Saves

**Default:** Disabled

When enabled, the initial save for **mysterious afflictions** is rolled secretly by the GM rather than prompted to the player. Players never see the save request at all. An affliction is considered mysterious if:

- It has an **onset period** (effects aren't immediate), or
- Its **Stage 1 has no mechanical effects** (no conditions, damage, or weakness)

For all other afflictions, this setting has no effect — the normal save prompt is shown to the player.

Useful for afflictions the character would not know they were exposed to (e.g., a slow-acting poison with an onset period added to their food).

---

### Use Application Initiative

**Default:** Disabled

When enabled, instead of saves triggering on the afflicted token's initiative turn, they trigger on the initiative value at which the affliction was applied.

This is an unofficial rule (not explicitly stated in the PF2e rulebook) where afflictions act on their own independent initiative. Use this if your table prefers that interpretation.

---

### Use Token Tools Button

**Default:** Disabled (requires reload)

When enabled, the Affliction Manager button moves from the Token HUD to the **Token Tools sidebar** (the left-side scene controls). The button appears only when a token is selected and glows red when the selected token has active afflictions.

Useful if you prefer the sidebar over the right-click HUD, or if you have many HUD buttons from other modules.

---

### Prompt Coating Duration

**Default:** Enabled

When enabled, the GM is prompted to choose how long each weapon coating lasts whenever a poison is applied to a weapon. Available durations include:

- **Unlimited** (until consumed on a hit)
- **Start of Next Turn**
- **End of Next Turn**
- **1 Minute**
- **10 Minutes**
- **1 Hour**
- **Custom** (enter any number + unit)

When disabled, all coatings last indefinitely until consumed by a successful hit.

See [Weapon Coating](Weapon-Coating) for full details.

---

## Custom Affliction Definitions

At the bottom of the settings panel, a **"Manage Custom Afflictions"** button opens the [Edited Afflictions Manager](Affliction-Editor#edited-afflictions-manager). This shows all custom-edited affliction definitions, lets you edit or delete them, and allows exporting/importing definition sets.

---

## Hidden Settings

These settings are managed internally and do not appear in the UI:

| Setting Key | Purpose |
| --- | --- |
| `editedAfflictions` | Stores all custom/edited affliction definitions as world-level data |
| `communityDataVersion` | Tracks which version of the bundled community data has been imported |
