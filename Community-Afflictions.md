# Community Afflictions

PF2e Afflictioner ships with a bundled set of **community affliction definitions** — pre-parsed and manually verified definitions for common PF2e poisons, diseases, and curses. These provide more accurate data than pure auto-parsing, especially for items with complex or non-standard description formatting.

---

## What Are Community Afflictions?

Community afflictions are definition entries in the module's `data/community-afflictions.json` file. Each entry specifies the full affliction data (DC, stages, conditions, damage, etc.) keyed to a specific compendium item UUID.

When the module detects an affliction from a matching UUID, it uses the community definition instead of parsing the description text. This ensures consistent, accurate data for supported items.

---

## Auto-Import on Version Update

Community definitions are automatically imported into your world **when the module updates to a new version**. This happens silently in the background on the GM client when the world loads after an update.

The import process:

1. Checks the stored `communityDataVersion` against the current module version.
2. If the version is newer, loads the community definitions JSON.
3. Compares each definition against existing custom definitions in your world.
4. If no conflict exists, imports the new definition.
5. If a conflict exists (you have a custom edit for the same UUID), the **Conflict Resolution Dialog** opens.
6. Updates `communityDataVersion` to prevent re-importing.

---

## Conflict Resolution

If you have edited a definition that the community data also covers, the module presents the Conflict Resolution Dialog:

| Option | Behavior |
| --- | --- |
| **Keep Mine** | Your custom edit is preserved; the community definition is skipped |
| **Use Community** | The community definition replaces your edit |
| **Merge** | Review both versions side by side and choose fields individually |

You can resolve conflicts for each affected definition independently.

---

## Viewing Community Definitions

Community definitions appear in the **Edited Afflictions Manager** once imported. They show:

- The affliction name and type.
- The source UUID from the PF2e compendium.
- The `editedBy` field showing they were imported from community data.
- The import timestamp.

You can edit or delete imported community definitions just like any other custom definition.

---

## Updating Community Data

Community data is updated with each module release. To get the latest definitions:

1. Update the module via the FoundryVTT module manager.
2. The new definitions are auto-imported on the next world load.
3. Any definitions that conflict with your existing edits will prompt the Conflict Resolution Dialog.

---

## Contributing Definitions

If you want to contribute a community definition for an affliction that isn't covered:

1. Use the [Affliction Editor](Affliction-Editor) to create and verify the definition.
2. Export it via the Edited Afflictions Manager.
3. Submit it to the module's [GitHub repository](https://github.com/RoiLeaf/pf2e-afflictioner) as a pull request or issue.

---

## Supported Afflictions

Community definitions currently cover a wide range of official PF2e afflictions from:

- The PF2e Core Rulebook
- Pathfinder Adventure Paths
- The PF2e equipment and hazard compendiums

For a full list, see the `data/community-afflictions.json` file in the module's installation directory.
