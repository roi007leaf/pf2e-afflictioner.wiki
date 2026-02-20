# Auto-Detection

PF2e Afflictioner can automatically detect when an affliction is applied to a target by monitoring chat messages. This is the primary workflow for most tables and requires minimal GM intervention.

---

## How It Works

When any item is used and produces a chat message, the module inspects it:

1. The item's traits are checked for `poison`, `disease`, or `curse`.
2. If detected, the item is parsed for affliction data (DC, stages, onset, duration, etc.).
3. The targeted token is identified from the message flags.
4. An **"Apply Affliction to Target"** button (with a biohazard icon) appears in the chat card — visible to the GM only.
5. Clicking the button applies the affliction to the target and triggers the initial save process.

> Auto-detection is controlled by the **Auto-Detect Afflictions** setting. Disable it if you prefer to apply all afflictions manually.

---

## What Gets Detected

The module detects items with any of these traits:

- `poison`
- `disease`
- `curse`

It works with:

- **NPC abilities** — e.g., a giant spider's web or a serpent demon's venomous bite
- **Player items** — e.g., alchemical poisons applied to weapons
- **Spells** — e.g., *Curse of Lost Time*, *Plague*, or other affliction spells

---

## Parsing Affliction Data

When an affliction is detected, the module attempts to parse:

- **DC** — From the item's system data or from the description text
- **Save type** — Always Fortitude (the module always prompts a Fortitude save)
- **Onset** — e.g., "Onset 1 minute" parsed from description
- **Max duration** — e.g., "Maximum duration 6 rounds"
- **Stages** — Each stage's conditions, damage, weakness, and duration
- **Virulent trait** — Whether the affliction has the virulent trait
- **Multiple exposure rules** — Whether re-exposure increases stage or is ignored

If the item uses the structured PF2e system format (modern compendium items), parsing is more reliable. Older or homebrew items parsed from description HTML may need manual correction via the [Affliction Editor](Affliction-Editor).

---

## The "Apply Affliction to Target" Button

After detection, a button appears on the chat card. This button:

- Shows a **biohazard icon** before use.
- Shows a **check-circle icon** after being clicked (indicating the affliction was applied).
- Is only visible to the GM.
- Applies the affliction to the token and triggers the initial save.

If the token was already targeted when the item was used, the target is pre-filled. If no target was selected, the GM may need to target the correct token first.

---

## Multiple Targets

If multiple tokens were targeted when the item was used, the module will apply the affliction to each targeted token independently. Each token gets its own affliction entry with its own stage tracking.

---

## Afflictions Without Stages

Some items have poison/disease/curse traits but no stage-based data (e.g., a simple "Poisoned" condition from a flat damage source). The module detects these but will skip them rather than creating an invalid affliction entry.

---

## Limitations

- Detection relies on the item having correct PF2e traits set.
- Custom or homebrew items without proper traits will not be auto-detected.
- Items with unusual description formatting may parse incorrectly — use the [Affliction Editor](Affliction-Editor) to correct these.
- NPC abilities that inflict conditions directly (not as a save-or-suffer affliction) are not stage-tracked.

---

## Disabling Auto-Detection

If you want to manage everything manually:

1. Go to **Settings > PF2e Afflictioner**.
2. Disable **Auto-Detect Afflictions**.
3. Apply afflictions manually via the [Affliction Manager](Affliction-Manager).
