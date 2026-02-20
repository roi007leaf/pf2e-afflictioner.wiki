# Installation

## Requirements

Before installing PF2e Afflictioner, make sure the following are installed and up to date:

| Requirement | Minimum Version |
| --- | --- |
| FoundryVTT | v13 |
| PF2e System | v7.0.0 |
| [lib-wrapper](https://foundryvtt.com/packages/lib-wrapper) | Latest |
| [socketlib](https://foundryvtt.com/packages/socketlib) | Latest |

Both **lib-wrapper** and **socketlib** are required dependencies and must be active for the module to function.

---

## Installing via FoundryVTT

1. Open FoundryVTT and navigate to **Configuration > Add-on Modules**.
2. Click **Install Module**.
3. Search for **PF2e Afflictioner** in the module browser.
4. Click **Install**.
5. After installation, enable the module in your world under **Game Settings > Manage Modules**.

## Installing via Manifest URL

If you want to install a specific version or the module is not yet in the official browser:

1. Go to **Configuration > Add-on Modules > Install Module**.
2. Paste the manifest URL into the **Manifest URL** field.
3. Click **Install**.

---

## First-Time Setup

Once the module is enabled in your world:

1. Go to **Game Settings > Configure Settings > Module Settings**.
2. Locate the **PF2e Afflictioner** section.
3. Review and configure the [Settings](Settings) to match your table's preferences.

The module works immediately with default settings. No additional setup is required to start detecting and tracking afflictions.

---

## Updating the Module

When a new version is released:

1. Go to **Configuration > Add-on Modules**.
2. Click **Update All** or update PF2e Afflictioner individually.

After updating, the module will automatically check whether the bundled **Community Afflictions** data has been updated and prompt to import the new data. See [Community Afflictions](Community-Afflictions) for details.

---

## Uninstalling

To remove the module:

1. Disable it in **Game Settings > Manage Modules**.
2. Delete it from **Configuration > Add-on Modules**.

> **Note:** Affliction data is stored as token flags in your world. Uninstalling the module will not remove this data from existing tokens, but it will no longer be read or displayed.
