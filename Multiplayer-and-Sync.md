# Multiplayer and Sync

PF2e Afflictioner is built for multiplayer sessions. It uses **socketlib** to synchronize affliction state, button interactions, and save handling across all connected clients.

---

## Architecture

In a multiplayer PF2e session:

- **Players** can roll saves, initiate treatment, and use counteract spells.
- **The GM** is responsible for all world-state changes: applying stage effects, updating token flags, adding/removing afflictions.

The module enforces this with a **request-response pattern** via socketlib:

1. A player action (e.g., clicking a save button) sends a socket request to the GM.
2. The GM client receives the request, performs the operation, and broadcasts the result.
3. All clients update their local state.

---

## What Is Synchronized

| Action | Initiated By | Processed By |
| --- | --- | --- |
| Apply save consequences | Player (click) | GM socket handler |
| Apply initial save consequences | Player (click) | GM socket handler |
| Apply treatment result | Player (click) | GM socket handler |
| Apply counteract result | Player (click) | GM socket handler |
| Remove affliction | Any client | GM socket handler |
| Update afflictions data | Any client | GM socket handler |
| Refresh visual indicators | GM broadcast | All clients |
| Lock/unlock save button | GM broadcast | All clients |

---

## Button State Synchronization

To prevent double-submissions, save buttons are synchronized across all clients:

- When any client clicks a save button, a socket message locks it for all other clients.
- The button remains locked until the GM processes the result (and, if Save Confirmation is enabled, until the GM clicks "Apply Consequences").
- If an error occurs or the GM cancels, an unlock message is broadcast to re-enable the button.

This prevents situations where multiple players or a player and the GM both submit a save result for the same prompt.

---

## Save Confirmation in Multiplayer

When **Require Save Confirmation** is enabled:

1. Player clicks the save button → button locked for all clients.
2. Save result is sent to GM via socket.
3. GM receives a private confirmation message with the result.
4. GM clicks "Apply Consequences" → consequences applied, button unlocked.

Only the GM client can interact with the "Apply Consequences" button, regardless of who rolled the save.

---

## Reroll Support

When a player rerolls a save (e.g., via Hero Point):

1. The module's `pf2e.preReroll` hook fires and captures the pending state.
2. The reroll is processed.
3. The `pf2e.reroll` hook fires, and the pending confirmation state is restored.
4. The rerolled result is submitted through the same confirmation flow.

This ensures that rerolls work correctly whether Save Confirmation is enabled or not.

---

## GM-Only Operations

Some operations can only be performed by the GM:

- Writing token flags (affliction data).
- Applying/removing PF2e conditions, effects, and damage.
- Processing save consequences.

Player clients that attempt these operations automatically forward them to the GM via socket requests. Players do not need to be GMs or have special permissions — the module handles escalation automatically.

---

## Multiple GM Clients

If multiple clients are logged in as GM, socket requests are routed to the **first active GM**. This is the standard socketlib behavior. Ensure that at least one GM client is connected and active when players are interacting with affliction buttons.

---

## Offline / No GM Present

If no GM is connected:

- Save button clicks will be queued but not processed until a GM connects.
- Visual indicators will not update.
- Affliction data will not change.

This is a limitation of the socketlib architecture. Afflictions require a live GM connection to advance.

---

## Storyframe Integration

If the **Integrate with Storyframe** setting is enabled and the [Storyframe](https://foundryvtt.com/packages/storyframe) module is active, save roll prompts are routed through Storyframe's interface. The socketlib sync layer still handles the result processing — Storyframe only affects how rolls are presented to players.

The integration uses a polling mechanism to detect Storyframe-intercepted roll results and feed them back into the standard affliction save flow.

---

## Troubleshooting Multiplayer Issues

**Buttons not locking for other players:**
- Verify socketlib is installed and active.
- Check the browser console for socket errors.

**Save results not applying:**
- Ensure at least one GM client is connected and active.
- Check that the GM has the module enabled and loaded.

**Visual indicators not showing on player clients:**
- The module broadcasts indicator refresh via socket. Check for socket errors.
- Ensure `showVisualIndicators` is enabled in settings.

See [Troubleshooting](Troubleshooting) for more.
