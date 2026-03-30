# Character Select Flow

This page documents the live account-roster, lobby-lock, creator, recovery, and character-select flow.

## Main pieces involved

### Runtime classes

- `Realmweavers`
- `CharacterManager`
- `CharacterSelectPage`
- `CharacterAppearancePage`
- `CharacterRecoveryPage`
- `CharacterLobbyInputFilter`

### Data/config inputs

- `CharacterRosterData`
- `CharacterProfileData`
- `CharacterTokenDefinition`
- `CharacterSettings` in `RpgModConfig`
- race, class, and level-system definitions

## Entry point

On `PlayerReadyEvent`, `Realmweavers` forwards the player into `CharacterManager.handlePlayerReady(...)`.

## Current flow

### 1. Feature gate and persistence load

The character manager first checks whether the character module is enabled.

If enabled, it loads persisted `CharacterRosterData` assets and keeps them cached by account UUID.

### 2. Resolve account roster

The manager resolves the account-level roster using the player's account UUID and username.

If no roster exists, one is created in memory.

The roster now stores more than just profiles. It also carries:

- account username
- selected character id
- account-wide achievement progress
- recovery history timestamps
- account token balances
- unlocked extra character slots

### 3. Optional legacy migration

If legacy migration is enabled and no profiles exist yet, the manager can capture the player's current live state into a newly created fallback character profile.

This is the bridge from older single-character assumptions into the newer roster model.

### 4. Clear active character tracking

The account's active-character pointer is cleared before entering the selection flow.

### 5. Enter character select

`enterCharacterSelect(...)` does three important things:

- cancels any pending logout-to-select timer
- moves the player into the configured lobby/select context only if they are not already there
- opens the `CharacterSelectPage`

Preview background and preview camera selection are then resolved from `CharacterSettings` plus the currently focused profile.

### 6. Lobby lock while no active character is loaded

The select flow is now enforced by a lobby UI lock.

While a player is in the lobby world with no active character:

- `CharacterManager.requiresCharacterUiLock(...)` returns `true`
- `CharacterLobbyInputFilter` blocks movement, interaction-chain packets, and normal window opens
- dismissing the select, recovery, or creator pages reopens the character-select UI unless the manager intentionally suppressed that reopen during a page transition

This prevents players from moving around or opening normal gameplay UI before selecting or creating a character.

## Character select page behavior

`CharacterSelectPage` is a custom page backed by `CharacterSelectPage.ui`.

### Main UI actions currently handled

- `Refresh`
- `Focus`
- `Select`
- `Delete`
- `OpenRecovery`
- `CreateNew`
- `RotateLeft`
- `RotateRight`
- `LeaveServer`

The page gathers raw UI event data, then bounces handling back onto the world thread before mutating gameplay state.

The page also now renders account-level slot/token state, including:

- active and selected character ids
- deleted character count
- current slot usage and capacity
- slot breakdown by base slots, unlocked slots, prerequisite-granted slots, and hard max
- visible account token balances

## Character slot capacity and account tokens

Character capacity is no longer just a flat max count.

Current capacity is calculated from:

- `DefaultCharacterSlots`
- `UnlockedExtraCharacterSlots`
- `ConditionalSlotGrants` whose prerequisites are currently met

The result is still capped by `MaxCharacterSlots`.

If a player is out of currently available slots but still below the hard max, character creation will try to auto-spend one account token from `ExtraCharacterSlotTokenId`. On success, the roster gains one unlocked extra slot and creation can continue.

The shipped token asset in the repo is `ExtraCharacterSlot`, and visible token balances are surfaced directly in the select UI.

## Creating a character

Character creation is no longer an inline form on the roster page.

Selecting `CreateNew` opens `CharacterAppearancePage` in create mode.

That page currently handles:

- character name entry
- race selection
- starter class selection
- appearance-category browsing and search
- option, color, and variant selection
- randomize look
- preview rotation
- create confirmation overlay
- optional hardcore toggle when hardcore mode is enabled globally

When creation is confirmed:

1. slot availability is validated, including token-backed slot unlocks
2. character creation policy from `CharacterSettings` is checked
3. name, race, and starter-class rules are validated
4. a sanitized appearance is generated or accepted
5. a new `CharacterProfileData` is created
6. base level progression is initialized
7. race progression and race abilities are applied
8. starter-class data and starter-class abilities are applied if configured
9. empty inventory/stat/binding snapshots are created
10. the profile's `Hardcore` flag and `Appearance` snapshot are saved
11. the roster is persisted
12. the new profile is immediately selected on success

## Selecting a character

When the user selects a profile:

1. the target profile is looked up in the roster
2. deleted or recovery-pending profiles are rejected
3. any current active character snapshot is saved, but only when a real active character is loaded
4. the selected profile is applied back onto the live player
5. active-character tracking is updated
6. the roster's selected-character pointer is updated
7. the page is closed
8. configured login VFX are played
9. the player is moved into the gameplay spawn/login flow

Applied profile state includes progression, abilities, bindings, appearance, inventory, saved transform/world, and active slot state.

The inventory snapshot path is also careful to preserve zero-capacity containers so profile restore does not crash when a container such as the default backpack is empty.

## Delete and recover flow

The system supports both destructive deletion and soft-delete recovery, depending on config.

The current shipped default config has deletion enabled and uses `SoftDeleteRecovery`.

### Delete path

When soft-delete recovery is enabled:

- the profile is marked deleted
- `DeletedAtEpochMs` is recorded
- the profile leaves the active roster view
- the profile remains recoverable until the configured retention window expires

If hard-delete mode is configured instead, the profile can be removed permanently.

### Recovery page

Deleted characters are handled through `CharacterRecoveryPage`, not directly in the main roster list.

That page shows:

- deleted roster entries
- retention hours
- recovery-window limits
- deleted profile metadata and preview

Recovery enforces:

- recovery mode must be enabled
- the profile must currently be soft-deleted
- the retention window must not have expired
- the account must remain under `MaxRecoveriesPerWindow` for the current `RecoveryWindowHours` window

## Logout back to select

The character manager also supports logging out from gameplay back to character select.

This flow can be immediate or delayed by `LogoutTimerSeconds`.

When it completes, the system:

- saves the active character snapshot
- plays logout VFX if configured
- returns the player to the select page

## Profile state captured in the roster

A profile can store at least:

- identity metadata
- race progression
- class progression
- class abilities
- ability bindings
- achievement progress
- level progression
- stat snapshot
- saved world and transform
- inventory snapshot
- active hotbar, utility, and tools slot state
- appearance snapshot
- hardcore flag
- created/last-played/deleted timestamps

This is what lets the mod support multiple characters per account cleanly.

## Presentation controls supported by config

The character-select flow currently understands:

- lobby-instance enablement and template id
- login spawn mode
- default and race-specific lobby spawn ids
- default and race-specific lobby background ids
- default and race-specific preview camera preset ids
- login and logout VFX
- barber shop pricing and currency scope

## Why this flow matters

This is one of the core architectural seams in the whole mod.

It is where:

- account identity
- roster persistence
- account tokens and slot unlocks
- race selection
- starter class setup
- appearance authoring
- lobby lock and preview presentation
- spawn/login presentation

all eventually meet.

## Related pages

- [Progression and Character Systems](Progression-and-Character-Systems.md)
- [Config Schema Reference](Config-Schema-Reference.md)
- [UI Page Reference](UI-Page-Reference.md)
- [Race Definition Schema](Race-Definition-Schema.md)
- [Class Definition Schema](Class-Definition-Schema.md)
