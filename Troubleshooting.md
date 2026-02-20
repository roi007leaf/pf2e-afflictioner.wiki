# Troubleshooting

This page covers common issues and how to resolve them.

---

## Afflictions Not Being Detected

**Symptom:** Using a poison/disease/curse item produces a chat card, but no "Apply Affliction" button appears.

**Causes and fixes:**

1. **Auto-Detect is disabled** — Check Settings > PF2e Afflictioner > Auto-Detect Afflictions is enabled.
2. **Item lacks the correct trait** — The item must have the `poison`, `disease`, or `curse` trait in its PF2e system data. Check the item sheet.
3. **Item has no stages** — Items with these traits but no stage data are intentionally skipped. If the item should have stages, use the [Affliction Editor](Affliction-Editor) to add them.
4. **Module not enabled** — Verify the module is active in Game Settings > Manage Modules.

---

## Affliction Not Parsing Correctly

**Symptom:** Stages are missing, DC is wrong, or conditions are incorrect after detection.

**Causes and fixes:**

1. **Unusual description formatting** — The auto-parser relies on standard PF2e formatting. Homebrew or older items may format descriptions differently.
2. **Fix:** Use the [Affliction Editor](Affliction-Editor) to manually correct or override the definition. The custom definition will be used for all future applications of that item.
3. **Structured data missing** — Modern compendium items parse more reliably than text-only descriptions. If using an older item version, consider updating the item to the current compendium version.

---

## Save Button Not Working

**Symptom:** Clicking the save button in chat does nothing, or the button is permanently locked.

**Causes and fixes:**

1. **socketlib not active** — socketlib is required. Ensure it's installed and enabled.
2. **No GM connected** — Save processing requires a GM. Ensure a GM client is connected.
3. **Button permanently locked** — If a save was submitted but never confirmed (e.g., GM disconnected during Save Confirmation), the button may be stuck. Open the browser console (F12) and run:
   ```js
   // Find the message and manually unlock it
   // (contact the module author for a macro to reset button state)
   ```
4. **Duplicate submission** — The button locks after first click to prevent duplicates. If the lock didn't release, refreshing the page (F5) will reset the button state visually, though the underlying affliction data may still be pending.

---

## Conditions Not Being Applied

**Symptom:** A stage is recorded as the current stage, but no conditions appear on the actor.

**Causes and fixes:**

1. **Incorrect condition slug** — The condition name must match an exact PF2e slug (e.g., `sickened` not `Sickened`). Check the stage definition in the [Affliction Editor](Affliction-Editor).
2. **Manual handling required** — If the stage is flagged as `requiresManualHandling`, effects are intentionally not auto-applied. Check the chat for a reminder message.
3. **Effect already present** — The condition may already be applied from another source at a higher value. The module adds its own stack but the effective value may not change visibly.

---

## Visual Indicators Not Showing

**Symptom:** Tokens have active afflictions but no red tint indicator appears.

**Causes and fixes:**

1. **Setting disabled** — Check Settings > PF2e Afflictioner > Show Visual Indicators is enabled.
2. **Canvas needs refresh** — Indicators refresh automatically on combat updates. Trigger a manual refresh via:
   ```js
   game.modules.get('pf2e-afflictioner').api.refreshAllIndicators();
   ```
3. **Socket sync issue** — If you're a player, indicators are broadcast from the GM. Check socketlib is active.

---

## Saves Not Triggering in Combat

**Symptom:** It's the afflicted token's turn in combat, but no save prompt appears.

**Causes and fixes:**

1. **Affliction in onset** — If the affliction is still in its onset period, saves don't start yet. Check the Affliction Manager to see the onset remaining.
2. **needsInitialSave pending** — The initial save hasn't been resolved. Complete the initial save first.
3. **nextSaveRound is in the future** — The module may have calculated a future round for the next save. Check the affliction data in the Affliction Manager.
4. **Use Application Initiative mismatch** — If "Use Application Initiative" is enabled, the save triggers on the application initiative, not the token's own initiative. Verify the initiative values match.

---

## Out-of-Combat Saves Not Triggering

**Symptom:** World time is advancing, but affliction saves aren't being prompted.

**Causes and fixes:**

1. **Auto-Prompt Saves disabled** — Enable Settings > PF2e Afflictioner > Auto-Prompt Saves (Out of Combat).
2. **World time not advancing** — The module tracks world time via `updateWorldTime`. If world time is not advancing (no time tracker module or no time changes), saves won't trigger.
3. **Token not in a scene** — The token must be on the active scene.

---

## Community Afflictions Not Importing

**Symptom:** After updating the module, community affliction definitions are not available.

**Causes and fixes:**

1. **Not logged in as GM** — Auto-import only runs on the GM client. Log in as GM and reload the world.
2. **Version already recorded** — If the `communityDataVersion` matches the current module version, the module skips import. You can reset it via:
   ```js
   game.settings.set('pf2e-afflictioner', 'communityDataVersion', '0.0.0');
   // Then reload the world
   ```
3. **Data conflict** — A conflict dialog may have appeared and been dismissed. Check the Edited Afflictions Manager to see if definitions were imported.

---

## Module Conflict

**Symptom:** The module behaves unexpectedly after adding another module.

**Common conflicting modules:**

- Modules that alter chat message rendering may interfere with button injection.
- Modules that patch the PF2e condition API may conflict with condition application.
- Token manipulation modules may interfere with visual indicator application.

**Fix:** Disable other modules one by one to isolate the conflict, then report it on the module's [GitHub Issues](https://github.com/RoiLeaf/pf2e-afflictioner/issues) page.

---

## Reporting Bugs

If none of the above solutions resolve your issue:

1. Open the browser console (F12) and look for error messages from `pf2e-afflictioner`.
2. Note the exact steps to reproduce the issue.
3. Report it on [GitHub Issues](https://github.com/RoiLeaf/pf2e-afflictioner/issues) with:
   - FoundryVTT version
   - PF2e system version
   - Module version
   - Steps to reproduce
   - Console error output (if any)
