# Frontend Integration Guide

> **Last Updated:** January 2026
> **Contract Version:** v3.1 (Pre-assigned Bao, Admin-driven flow)

This document provides the complete API reference for integrating with the Lucky Survivor smart contracts on Aptos.

---

## 1. Contract Deployment Info

**Network:** Aptos Testnet

**Addresses:** See [`apps/sc/addresses.json`](../apps/sc/addresses.json)

| Key | Description |
|-----|-------------|
| `lucky_survivor` | Main contract resource address |
| `deployer` | Admin/deployer address |
| `payment_asset` | Default payment asset metadata address (APT = `0xa`) |

```json
{
  "deployer": "ed9fe33e1551e4f7b5bbbdbec6a0f5c4b14f6fab17e9d9ac578c35e809af72b6",
  "lucky_survivor": "0x79547205824a75e9cf206893ce4896e4b0cc244ab0815de1cd9603068e14700e",
  "payment_asset": "0xa"
}
```

---

## 2. Core User Actions (Entry Functions)

These are the functions players will call from the frontend.

### `join_game()`

Join the game during the PENDING phase.

```typescript
// Signature
fun join_game(user: &signer): void

// TypeScript/SDK Usage
await aptos.transaction.build.simple({
  sender: userAddress,
  data: {
    function: `${MODULE_ADDRESS}::game::join_game`,
    typeArguments: [],
    functionArguments: []
  }
});
```

**Preconditions:**
- Game status must be `PENDING` (0)
- User must not have already joined

**Emits:** `PlayerJoined`

---

### Bao Selection (Pre-Assigned Model)

> **CRITICAL: Selection Mechanic Overview**
>
> In the v3.1 "Pre-Assigned Bao" model:
> 1. When `start_game()` is called, each player is **automatically assigned** their own bao (player i gets bao i)
> 2. During `SELECTION` phase, players decide what to do with their pre-assigned bao:
>    - **Keep it** (assign to self)
>    - **Give it** (assign to another player)
> 3. Players can receive **multiple baos** from others
>
> | Action | Call | Description |
> |--------|------|-------------|
> | Keep | `choose_bao(self_address)` | Assign your bao to yourself |
> | Give | `choose_bao(other_address)` | Gift your bao to another player |
>
> **Important Notes:**
> - There is only ONE function: `choose_bao(target: address)`
> - Players who don't act before `finalize_selection` **auto-keep** their bao
> - Use `get_player_statuses()` to see who has acted

#### `choose_bao(target: address)`

Assign your pre-assigned bao to a target player (yourself or another).

```typescript
// Signature
fun choose_bao(user: &signer, target: address): void

// TypeScript/SDK Usage - KEEP (assign to self)
await aptos.transaction.build.simple({
  sender: userAddress,
  data: {
    function: `${MODULE_ADDRESS}::game::choose_bao`,
    typeArguments: [],
    functionArguments: [userAddress] // target = self = KEEP
  }
});

// TypeScript/SDK Usage - GIVE (assign to other)
await aptos.transaction.build.simple({
  sender: userAddress,
  data: {
    function: `${MODULE_ADDRESS}::game::choose_bao`,
    typeArguments: [],
    functionArguments: [otherPlayerAddress] // target = other = GIVE
  }
});
```

**Preconditions:**
- Game status must be `SELECTION` (1)
- Caller must be an active player
- Caller must not have already acted this round
- Target must be an active player

**Emits:** `BaoAssigned { player, bao_index, assigned_to }`

---

### `vote(choice: u8)`

Cast a vote during the VOTING phase after a round ends.

```typescript
// Signature
fun vote(user: &signer, choice: u8): void

// Vote Constants
const VOTE_STOP = 0;     // End game, split prize among survivors
const VOTE_CONTINUE = 1; // Continue to next round

// TypeScript/SDK Usage
await aptos.transaction.build.simple({
  sender: userAddress,
  data: {
    function: `${MODULE_ADDRESS}::game::vote`,
    typeArguments: [],
    functionArguments: [choice] // 0 = STOP, 1 = CONTINUE
  }
});
```

**Preconditions:**
- Game status must be `VOTING` (3)
- User must be an active (surviving) player
- User must not have already voted

**Emits:** `PlayerVoted { player, vote }`

---

### `claim_prizes(metadata: Object<Metadata>)`

Claim accumulated prizes from the vault.

```typescript
// Signature
fun claim_prizes(user: &signer, metadata: Object<Metadata>): void

// TypeScript/SDK Usage
await aptos.transaction.build.simple({
  sender: userAddress,
  data: {
    function: `${MODULE_ADDRESS}::vault::claim_prizes`,
    typeArguments: [],
    functionArguments: [assetMetadataAddress] // e.g., "0xa" for APT
  }
});
```

> **Note:** `Object<Metadata>` arguments accept the asset's metadata address as a hex string from the frontend.

**Preconditions:**
- User must have a claimable balance > 0 for the specified asset

**Emits:** `PrizeClaimed { recipient, metadata, amount }`

---

## 3. View Functions (Read State)

All view functions can be called without signing a transaction.

### Game State Views

| Function | Returns | Description |
|----------|---------|-------------|
| `get_status()` | `u8` | Current game status (see Status Codes) |
| `get_round()` | `u8` | Current round number (0 = not started) |
| `get_players_count()` | `u64` | Total number of active players |
| `get_elimination_count()` | `u64` | Players eliminated per round |

#### Status Codes

| Value | Constant | Description |
|-------|----------|-------------|
| 0 | `STATUS_PENDING` | Waiting for players to join |
| 1 | `STATUS_SELECTION` | Players choosing to keep/give baos |
| 2 | `STATUS_REVEALING` | Admin can reveal bombs |
| 3 | `STATUS_VOTING` | Survivors voting to continue/stop |
| 4 | `STATUS_ENDED` | Game finished |

---

### Player State Views

#### `get_player_status(player: address): bool`

Check if a player has acted (kept or given their bao) this round.

```typescript
// Returns: boolean (true = has acted, false = hasn't acted yet)
const hasActed = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_player_status`,
    typeArguments: [],
    functionArguments: [playerAddress]
  }
});
```

---

#### `get_player_statuses(): (vector<address>, vector<bool>)`

Get all active players and their action status for the current round.

```typescript
// Returns: [players: address[], statuses: boolean[]]
// statuses[i] = true means players[i] has acted
const [players, statuses] = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_player_statuses`,
    typeArguments: [],
    functionArguments: []
  }
});
```

---

#### `get_round_victims(): vector<address>`

Get the list of players eliminated in the current round (after `reveal_bombs`).

```typescript
// Returns: address[] of eliminated players
const victims = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_round_victims`,
    typeArguments: [],
    functionArguments: []
  }
});
```

> **Use Case:** Display "Bomb" UI effects for eliminated players after reveal.

---

#### `get_vote(player: address): (bool, u8)`

Check a player's vote.

```typescript
// Returns: [hasVoted: boolean, vote: u8]
const [hasVoted, vote] = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_vote`,
    typeArguments: [],
    functionArguments: [playerAddress]
  }
});
```

---

#### `get_voting_state(): (u64, u64, u64)`

Get aggregated voting statistics.

```typescript
// Returns: [stopCount, continueCount, missingCount]
const [stopCount, continueCount, missingCount] = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_voting_state`,
    typeArguments: [],
    functionArguments: []
  }
});
```

---

### Prize Views

#### `get_round_prizes(): (u64, u64)`

Get current round prize information.

```typescript
// Returns: [consolationPrize, remainingPool]
const [consolation, remaining] = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::game::get_round_prizes`,
    typeArguments: [],
    functionArguments: []
  }
});
```

---

#### `get_claimable_balance(user: address, metadata: Object<Metadata>): u64`

Check a user's claimable prize balance.

```typescript
// Returns: u64 (amount in smallest units)
const balance = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::vault::get_claimable_balance`,
    typeArguments: [],
    functionArguments: [userAddress, assetMetadataAddress]
  }
});
```

---

#### `get_balance(metadata: Object<Metadata>): u64`

Get the vault's total balance for an asset.

```typescript
const vaultBalance = await aptos.view({
  payload: {
    function: `${MODULE_ADDRESS}::vault::get_balance`,
    typeArguments: [],
    functionArguments: [assetMetadataAddress]
  }
});
```

---

## 4. Admin Functions (Game Master)

These functions are restricted to the deployer address. The frontend may need to display state that reflects when admin actions are needed.

| Function | Description | Transitions To |
|----------|-------------|----------------|
| `start_game()` | Begin round 1 (requires >= 5 players, asset set, vault funded) | `SELECTION` |
| `finalize_selection()` | End selection phase, auto-keep for inactive players | `REVEALING` |
| `reveal_bombs()` | Randomly select bombs, eliminate players, award consolation | `VOTING` or `ENDED` |
| `finalize_voting()` | Tally votes and either continue or end game | `SELECTION` or `ENDED` |
| `reset_game()` | Reset game state for a new session | `PENDING` |

> **Note:** There are no deadlines. The admin (Game Master) drives all phase transitions manually.

---

## 5. Events

Subscribe to these events for real-time updates. All events are emitted from the `game` module unless noted.

### Game Flow Events

```typescript
interface PlayerJoined {
  player: address;
  total_players: u64;
}

interface GameStarted {
  round: u8;
  num_players: u64;
  elimination_count: u64;
}

interface BaoAssigned {
  player: address;       // Who made the choice
  bao_index: u64;        // Which bao was assigned
  assigned_to: address;  // Who receives the bao
}

interface BombsRevealed {
  round: u8;
  bomb_indices: u64[];
  eliminated: address[];
  consolation_per_person: u64;
}

interface RoundEnded {
  round: u8;
  survivors_count: u64;
}

interface VotingStarted {
  round: u8;
  survivors_count: u64;
}

interface PlayerVoted {
  player: address;
  vote: u8;  // 0 = STOP, 1 = CONTINUE
}

interface VotingResolved {
  result: u8;  // 0 = STOP (split), 1 = CONTINUE
  continue_count: u64;
  stop_count: u64;
}

interface GameEnded {
  winner: address;
  prize: u64;
}

interface PrizeSplit {
  survivors: address[];
  prize_per_person: u64;
}

interface GameReset {
  timestamp: u64;
}
```

### Vault Events (from `vault` module)

```typescript
interface PrizeClaimed {
  recipient: address;
  metadata: Object<Metadata>;
  amount: u64;
}

interface PaymentDeposited {
  metadata: Object<Metadata>;
  amount: u64;
}
```

---

## 6. Error Code Mapping

Map these abort codes to user-friendly messages.

### Game Errors (2xxx)

| Code | Constant | User Message |
|------|----------|--------------|
| 2001 | `E_GAME_NOT_PENDING` | "Cannot join - game has already started" |
| 2002 | `E_PLAYER_ALREADY_JOINED` | "You have already joined this game" |
| 2003 | `E_NOT_ENOUGH_PLAYERS` | "Need at least 5 players to start" |
| 2005 | `E_PLAYER_ALREADY_ACTED` | "You have already made your choice this round" |
| 2007 | `E_ROUND_NOT_IN_SELECTION` | "Cannot choose - not in selection phase" |
| 2008 | `E_PLAYER_NOT_ACTIVE` | "Player is not active in this game" |
| 2009 | `E_NOT_IN_REVEALING` | "Cannot reveal - not in revealing phase" |
| 2010 | `E_NOT_IN_VOTING` | "Cannot vote - not in voting phase" |
| 2011 | `E_ALREADY_VOTED` | "You have already cast your vote" |
| 2012 | `E_ACCESS_DENIED` | "Only admin can perform this action" |
| 2013 | `E_INSUFFICIENT_VAULT_BALANCE` | "Vault does not have enough funds" |
| 2014 | `E_ASSET_NOT_SET` | "Payment asset not configured" |
| 2015 | `E_GAME_ALREADY_STARTED` | "Cannot change settings - game already started" |
| 2016 | `E_INVALID_PAYMENT_ASSET` | "Invalid payment asset" |
| 2017 | `E_TARGET_NOT_ACTIVE` | "Target player is not active in this game" |

### Vault Errors (1xxx)

| Code | Constant | User Message |
|------|----------|--------------|
| 1001 | `E_NO_CLAIMABLE_BALANCE` | "No prizes available to claim" |
| 1002 | `E_ZERO_AMOUNT` | "Claim amount is zero" |
| 1003 | `E_ACCESS_DENIED` | "Only admin can perform this action" |
| 1004 | `E_NOT_ALLOWED_PAYMENT_FA` | "This asset is not accepted for payment" |

---

## 7. Game Flow Summary

```
PENDING (0)
    │
    │ admin: start_game()
    │ (pre-assigns baos to players)
    ▼
SELECTION (1) ◄──────────────────┐
    │                            │
    │ players: choose_bao()      │
    │ (keep or give)             │
    │                            │
    │ admin: finalize_selection()│
    │ (auto-keep for inactive)   │
    ▼                            │
REVEALING (2)                    │
    │                            │
    │ admin: reveal_bombs()      │
    ▼                            │
    ┌─────────────────────┐      │
    │ survivors <= 1?     │      │
    └─────────────────────┘      │
         │           │           │
        YES         NO           │
         │           │           │
         ▼           ▼           │
     ENDED (4)   VOTING (3)      │
                     │           │
                     │ admin: finalize_voting()
                     ▼           │
              ┌──────────────┐   │
              │ continue > 0?│   │
              └──────────────┘   │
                  │       │      │
                 YES     NO      │
                  │       │      │
                  └───────┼──────┘
                          │
                          ▼
                      ENDED (4)
```

---

## 8. TypeScript Types Reference

```typescript
// Module addresses
const LUCKY_SURVIVOR_ADDRESS = "0x79547205824a75e9cf206893ce4896e4b0cc244ab0815de1cd9603068e14700e";
const GAME_MODULE = `${LUCKY_SURVIVOR_ADDRESS}::game`;
const VAULT_MODULE = `${LUCKY_SURVIVOR_ADDRESS}::vault`;

// Game status enum
enum GameStatus {
  PENDING = 0,
  SELECTION = 1,
  REVEALING = 2,
  VOTING = 3,
  ENDED = 4
}

// Vote options
enum Vote {
  STOP = 0,
  CONTINUE = 1
}

// Asset metadata for APT (native token)
const APT_METADATA = "0xa";
```
