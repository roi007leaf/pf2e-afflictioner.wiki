# API Reference

PF2e Afflictioner exposes a public API for use in macros and other modules. The API is accessible at:

```js
game.modules.get('pf2e-afflictioner').api
```

Or via the global shorthand (if set up in your macro):

```js
const api = game.modules.get('pf2e-afflictioner').api;
```

---

## Methods

### `openManager(options?)`

Opens the [Affliction Manager](Affliction-Manager) UI.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `options` | `object` | No | Options object |
| `options.filterTokenId` | `string` | No | If provided, the manager opens filtered to this token's afflictions |

**Example:**
```js
// Open the manager showing all afflictions
api.openManager();

// Open filtered to a specific token
api.openManager({ filterTokenId: canvas.tokens.controlled[0].id });
```

---

### `getAfflictions(token)`

Returns all active afflictions for a token.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token to query |

**Returns:** `Record<string, AfflictionData>` — An object keyed by affliction ID.

**Example:**
```js
const token = canvas.tokens.controlled[0].document;
const afflictions = api.getAfflictions(token);
console.log(afflictions);
```

---

### `getAffliction(token, id)`

Returns a specific affliction by ID.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token to query |
| `id` | `string` | Yes | The affliction's unique ID |

**Returns:** `AfflictionData | undefined`

---

### `addAffliction(token, data)`

Adds a new affliction to a token.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The target token |
| `data` | `AfflictionData` | Yes | The affliction data object |

**Returns:** `Promise<void>`

**Example:**
```js
const token = canvas.tokens.controlled[0].document;
await api.addAffliction(token, {
  name: 'Black Adder Venom',
  type: 'poison',
  dc: 18,
  stages: [
    { number: 1, conditions: [{ name: 'sickened', value: 1 }], duration: { value: 1, unit: 'round' } },
    { number: 2, conditions: [{ name: 'sickened', value: 2 }], duration: { value: 1, unit: 'round' } }
  ]
});
// Note: the affliction ID is generated internally; supply it via afflictionData.id if needed
```

---

### `removeAffliction(token, id)`

Removes an affliction from a token and cleans up its effects.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token |
| `id` | `string` | Yes | The affliction ID to remove |

**Returns:** `Promise<void>`

---

### `updateAffliction(token, id, updates)`

Merges updates into an existing affliction.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token |
| `id` | `string` | Yes | The affliction ID |
| `updates` | `Partial<AfflictionData>` | Yes | Fields to update |

**Returns:** `Promise<void>`

**Example:**
```js
// Manually advance an affliction to stage 3
await api.updateAffliction(token, afflictionId, { currentStage: 3 });
```

---

### `parseAffliction(item)`

Parses an affliction item and returns the parsed affliction data without applying it.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `item` | `ItemPF2e` | Yes | A PF2e poison/disease/curse item |

**Returns:** `AfflictionData | null`

**Example:**
```js
const item = actor.items.find(i => i.name === 'Arsenic');
const data = api.parseAffliction(item);
if (data) {
  console.log('Parsed stages:', data.stages.length);
}
```

---

### `promptInitialSave(token, afflictionData)`

Triggers the initial save prompt for an affliction without adding it to the token first.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The target token |
| `afflictionData` | `AfflictionData` | Yes | The affliction data |

**Returns:** `Promise<void>`

---

### `promptSave(token, affliction)`

Triggers a stage save prompt for an active affliction.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token |
| `affliction` | `AfflictionData` | Yes | The active affliction object |

**Returns:** `Promise<void>`

---

### `promptTreatment(token, affliction)`

Triggers a treatment Medicine check prompt.

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `token` | `TokenDocument` | Yes | The token |
| `affliction` | `AfflictionData` | Yes | The affliction to treat |

**Returns:** `Promise<void>`

---

### `getTokensWithAfflictions()`

Returns all tokens in the current scene that have at least one active affliction.

**Returns:** `{ token: Token, afflictions: Record<string, AfflictionData> }[]`

Each entry contains the placeable `Token` object and the full `afflictions` record for that token.

**Example:**
```js
const results = api.getTokensWithAfflictions();
console.log(`${results.length} tokens are afflicted.`);
for (const { token, afflictions } of results) {
  console.log(token.name, Object.keys(afflictions).length, 'affliction(s)');
}
```

---

### `refreshAllIndicators()`

Forces a refresh of visual indicators on all tokens in the current scene.

**Returns:** `void`

Useful after making manual changes via `updateAffliction` to ensure the visual state matches the data.

---

## AfflictionData Object Reference

The core data structure used throughout the API:

```js
{
  // Identity
  id: string,                        // Unique ID (auto-generated if not provided)
  name: string,                      // Affliction name
  type: 'poison' | 'disease' | 'curse',
  dc: number,                        // Save DC
  sourceItemUuid: string,            // Compendium UUID of source item (if any)

  // Configuration
  onset: { value: number, unit: string, isDice: boolean } | null,
  maxDuration: { value: number, unit: string } | null,
  isVirulent: boolean,
  multipleExposure: {
    enabled: boolean,
    stageIncrease: number,           // How many stages re-exposure advances
    minStage: number | null,         // Minimum current stage required for re-exposure to apply
    rawText: string                  // Raw text from description
  } | null,

  // Stages
  stages: [
    {
      number: number,
      effects: string,               // HTML description
      rawText: string,
      duration: { value: number, unit: string, isDice: boolean },
      damage: [{ formula: string, type: string, isChoice?: boolean, alternativeType?: string }],
      conditions: [{ name: string, value: number | null }],
      weakness: [{ type: string, value: number }],
      requiresManualHandling: boolean,
      isDead: boolean
    }
  ],

  // Runtime state (set/managed by the module)
  currentStage: number,              // 0 = cured, -1 = awaiting initial save
  inOnset: boolean,
  needsInitialSave: boolean,
  onsetRemaining: number,            // Seconds remaining in onset
  nextSaveRound: number | null,
  nextSaveInitiative: number | null,
  applicationInitiative: number | null,
  stageStartRound: number | null,
  addedRound: number | null,
  durationElapsed: number,
  maxDurationElapsed: number,
  nextSaveTimestamp: number | null,
  treatmentBonus: number,
  treatedThisStage: boolean,
  treatmentEffectUuid: string | null,
  addedTimestamp: number,            // Date.now() when applied
  addedInCombat: boolean,
  combatId: string | null
}
```

---

## Usage Notes

- All write operations (add, remove, update) require GM permissions. Player calls will be forwarded to the GM via socketlib automatically.
- Affliction data is stored as token flags. Changes take effect immediately but may require a UI refresh.
- Call `api.refreshAllIndicators()` after bulk manual updates to sync the visual state.
