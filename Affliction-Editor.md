# Affliction Editor

The Affliction Editor allows you to create and customize affliction definitions. This is useful for correcting incorrectly parsed afflictions, creating homebrew poisons or diseases, or adjusting community definitions to fit your campaign.

---

## When to Use the Editor

- An item's affliction was parsed incorrectly (wrong DC, missing stages, wrong conditions).
- You want to create a custom poison/disease/curse that doesn't exist in the PF2e compendium.
- You want to modify a bundled community affliction for your campaign.
- You want to add effects the auto-parser couldn't extract (complex conditions, special damage types).

---

## Opening the Editor

### From the Affliction Manager

1. Open the [Affliction Manager](Affliction-Manager) for an afflicted token.
2. Find the affliction you want to edit.
3. Click the **Edit** button (pencil icon).
4. The Affliction Editor opens for that specific affliction.

### From the Edited Afflictions Manager

The **Edited Afflictions Manager** lists all saved custom definitions. Open it via **Settings > Module Settings > PF2e Afflictioner > Manage Custom Afflictions**.

---

## Affliction Definition Fields

### Top-Level Fields

| Field                 | Description                                    |
| --------------------- | ---------------------------------------------- |
| **Name**              | Display name of the affliction                 |
| **Type**              | `poison`, `disease`, or `curse`                |
| **DC**                | The save DC                                    |
| **Save Type**         | `fortitude`, `will`, or `reflex`               |
| **Onset**             | Optional onset period (value + unit)           |
| **Max Duration**      | Optional maximum duration (value + unit)       |
| **Virulent**          | Whether this affliction has the virulent trait |
| **Multiple Exposure** | Whether and how re-exposure is handled         |

> **Note on Save Type:** This field is stored on the definition but does not currently affect which save is rolled. The module always prompts a Fortitude save regardless of the value set here.

### Onset and Duration Units

Supported time units: `round`, `minute`, `hour`, `day`, `week`

Dice-based values (e.g., "1d4 rounds") are supported using the isDice flag.

---

## Stage Editor

Each stage is edited separately using the **Stage Editor**, accessible from within the Affliction Editor.

### Stage Fields

| Field            | Description                                    |
| ---------------- | ---------------------------------------------- |
| **Stage Number** | The stage index (1, 2, 3, etc.)                |
| **Duration**     | How long this stage lasts before the next save |
| **Conditions**   | List of conditions applied at this stage       |
| **Damage**       | Persistent damage applied at this stage        |
| **Weakness**     | Weakness granted at this stage                 |
| **Effects Text** | Free-text description of stage effects         |

### Adding Conditions

In the Stage Editor, add conditions by entering:

- The condition name (must match a valid PF2e condition slug, e.g., `sickened`, `enfeebled`, `blinded`).
- The value (for valued conditions). Leave blank for valueless conditions.

Multiple conditions can be added per stage.

### Adding Persistent Damage

Enter the damage formula and damage type, e.g.:

- `2d6` with type `poison`
- `1d4` with type `fire`

### Adding Weakness

Enter the weakness type and value, e.g.:

- Type: `fire`, Value: `5`

---

## Saving Definitions

When you save an edited definition:

1. The module generates a **definition key** based on the affliction's source UUID (if available) or `custom-{name}-{type}` (lowercase, hyphen-separated, no DC).
2. The definition is stored in the world settings under `editedAfflictions`.
3. Any future application of the same affliction (by UUID or key match) will use the custom definition instead of parsing from the item.
4. The definition is tagged with who edited it and when.

---

## Edited Afflictions Manager

The Edited Afflictions Manager is a panel listing all saved custom definitions. Open it via **Settings > PF2e Afflictioner > Manage Custom Afflictions**.

### Features

- **View** all custom definitions with their name, type, DC, and last edited info.
- **Edit** any definition by clicking it.
- **Delete** a definition to revert to auto-parsing behavior.
- **Export** definitions to a JSON file for backup or sharing.
- **Import** definitions from a JSON file.

### Import Conflicts

When importing definitions, if an incoming definition has the same key as an existing one, the module opens the **Conflict Resolution Dialog**:

- **Keep Existing** — Keep your current version.
- **Replace with Imported** — Use the incoming version.
- **Merge** — Review both and choose field by field.

---

## Sharing Custom Definitions

You can export your custom definitions and share them with other GMs. The exported JSON file can be imported by anyone using PF2e Afflictioner.

This is also how community-contributed definitions are distributed — see [Community Afflictions](Community-Afflictions).

---

## Definition Key Reference

Definition keys are used to match a custom definition to the correct affliction:

| Source | Key Format |
| --- | --- |
| Item with UUID | The UUID string (e.g., `Compendium.pf2e.equipment-srd.Item.XXXX`) |
| Manual / no UUID | `custom-{name}-{type}` (e.g., `custom-black-adder-venom-poison`) |

The name component is lowercased with spaces replaced by hyphens. The DC is **not** included in the key. If the key matches, the custom definition is used. Otherwise, the module falls back to auto-parsing.
