# Weapon Coating

PF2e Afflictioner supports applying injury poisons to weapons. Coated weapons deliver the poison on the next successful hit with a piercing or slashing weapon, following PF2e injury poison rules.

---

## Applying a Coating

### Via Chat Button

When a poison item is rolled in chat (with auto-detection enabled), a **"Coat Weapon"** button appears alongside the "Apply Affliction" button. Clicking it opens the weapon selection dialog.

### Via Vishkanya Envenom

When a Vishkanya uses the **Envenom** action (or an Enhance Venom feat action), the module detects it and shows a "Coat Weapon" button. The venom tier and DC are calculated automatically from the actor's feats and class DC. See [Feat Support — Vishkanya](Feat-Support#vishkanya-envenom--enhance-venom).

### Via the Coatings Tab

Open the [Affliction Manager](Affliction-Manager) and switch to the **Coatings** tab to manage coatings directly.

---

## Weapon Selection

The coating dialog shows all eligible weapons — only **piercing** or **slashing** weapons qualify for injury poison application. Weapons are collected from:

- The speaker's own inventory.
- Targeted tokens' inventories (when coating another creature's weapon).

Select a weapon and confirm to apply the coating.

---

## Coating Duration

If the [Prompt Coating Duration](Settings#prompt-coating-duration) setting is enabled, the GM is prompted to choose how long the coating lasts. Options:

| Duration | Behavior |
| --- | --- |
| **Unlimited** | Lasts until consumed by a successful hit |
| **Start of Next Turn** | Expires at the start of the coater's next turn |
| **End of Next Turn** | Expires at the end of the coater's next turn |
| **1 Minute** | Expires after 1 minute (10 rounds) |
| **10 Minutes** | Expires after 10 minutes |
| **1 Hour** | Expires after 1 hour |
| **Custom** | Enter any number and unit (rounds, minutes, hours) |

When disabled, all coatings are unlimited (consumed only on a successful hit).

Turn-based durations (start/end of next turn) are tracked via combat hooks and automatically removed when the turn arrives. Time-based durations use PF2e effect items with built-in expiration.

---

## Coating Effects

When a coating is applied:

1. A **PF2e effect item** is created on the actor, visible in their effects list, showing the weapon and poison name.
2. The **Coatings tab** in the Affliction Manager updates to show the active coating.
3. The poison item's **quantity is decremented** by 1 (consumed on application).

---

## Consuming a Coating

When the coated weapon lands a successful hit:

1. The module detects the attack via the damage roll hook.
2. The coating's affliction data is applied to the target — triggering the initial save prompt.
3. The coating is **removed** from the weapon (one-use, per PF2e rules).
4. The coating effect item is deleted from the actor.

If the attack misses, the coating is **not consumed** and remains for the next strike.

---

## Player Coating

Players can coat their own weapons. When a player initiates a coating action:

- The request is routed to the GM via socketlib for permission handling.
- The GM's client processes the coating application and flag updates.
- The result is synchronized back to all clients.

---

## Toxicologist Acid Swap

If the actor has the **Toxicologist** research field feat, the module offers to swap poison damage to acid damage when coating a weapon. See [Feat Support — Toxicologist](Feat-Support#toxicologist).

---

## Debilitating Venom

If a Vishkanya has the **Debilitating Venom** feat, the module prompts for a debilitation choice before applying the coating:

- **Hampering:** Stages 1–2 add a –5-foot status penalty to Speed; Stage 3 adds –10-foot.
- **Stumbling:** Stage 2 adds Off-Guard; Stage 3 adds Off-Guard and –5-foot status penalty to Speed.

See [Feat Support — Debilitating Venom](Feat-Support#debilitating-venom).

---

## Coating Data

Each coating stores:

| Field | Description |
| --- | --- |
| `poisonName` | Name of the applied poison |
| `weaponName` | Name of the coated weapon |
| `afflictionData` | Full parsed affliction data to apply on hit |
| `expirationMode` | Duration mode (unlimited, start-next-turn, etc.) |
| `appliedRound` | Combat round when applied |
| `appliedTimestamp` | Real timestamp of application |
| `coatingEffectUuid` | UUID of the PF2e effect item on the actor |

Coatings are stored as actor flags under the `pf2e-afflictioner` namespace.
