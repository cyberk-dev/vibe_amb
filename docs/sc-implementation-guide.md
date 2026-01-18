# Hướng dẫn Implement Smart Contract "Lucky Survivor" v3.2

Tài liệu này hướng dẫn implement contract cho game "Lì Xì Battle Royale" với kiến trúc: Mass Multiplayer, Fixed Elimination Count, BPS-based Prizes, **Voting Phase**.

**Đối tượng sử dụng**: AI Agent, Blockchain Dev.
**Mục tiêu**: Xây dựng Core Contract (Game State + Randomness + Vault) theo TDD.

---

## 1. Tổng quan Kiến trúc (Architecture Overview)

### Thay đổi chính
| Aspect | Description |
|--------|-------------|
| **Players** | N người/game (không chia phòng) |
| **Selection** | Đồng thời (Simultaneous), First-come-first-served |
| **Elimination** | Fixed count = `floor(N/4)` mỗi round |
| **Prizes** | BPS-based (percentage), linh hoạt với mọi N |
| **State** | Full On-chain, FE polling |
| **Gas** | Fee Payer (Backend sponsor) |

### Module Structure
```
apps/sc/sources/
├── package_manager.move  # Resource Account & Upgrade Control
├── vault.move            # Quản lý tiền (đã implement ✅)
├── game.move             # Core game logic
```

### 1.1. Resource Account Upgrade Pattern ⚡ NEW

> **Vấn đề:** Aptos mặc định không cho phép xóa/đổi tên public functions khi upgrade.
> **Giải pháp:** Sử dụng Resource Account pattern từ oripa-sc.

#### Deployment Flow
1. Deploy package với CLI command `create-resource-and-publish-package`
2. Resource Account được tạo và deploy module
3. `package_manager::init_module` extract `SignerCapability`
4. Admin có thể upgrade qua `package_manager::upgrade()`

#### Package Manager Module

```move
// sources/package_manager.move
module lucky_survivor::package_manager {
    use std::signer;
    use aptos_framework::account::{Self, SignerCapability};
    use aptos_framework::code;
    use aptos_framework::resource_account;
    use aptos_std::smart_table::{Self, SmartTable};
    use std::string::String;

    friend lucky_survivor::game;
    friend lucky_survivor::vault;

    const E_NOT_ALLOWED: u64 = 1;

    /// Stores SignerCapability for controlling the resource account.
    struct PermissionConfig has key {
        signer_cap: SignerCapability,
        addresses: SmartTable<String, address>
    }

    /// Initialize on first deploy - extract SignerCapability
    fun init_module(package_signer: &signer) {
        let signer_cap = resource_account::retrieve_resource_account_cap(
            package_signer, 
            @deployer
        );
        move_to(
            package_signer,
            PermissionConfig {
                addresses: smart_table::new<String, address>(),
                signer_cap
            }
        );
    }

    /// Admin upgrade entry point
    entry fun upgrade(
        upgrader: &signer, 
        package_metadata: vector<u8>, 
        code: vector<vector<u8>>
    ) acquires PermissionConfig {
        assert!(signer::address_of(upgrader) == @deployer, E_NOT_ALLOWED);
        let resource_signer = &get_signer();
        code::publish_package_txn(resource_signer, package_metadata, code)
    }

    /// Friend modules can obtain resource account signer
    public(friend) fun get_signer(): signer acquires PermissionConfig {
        let signer_cap = &borrow_global<PermissionConfig>(@lucky_survivor).signer_cap;
        account::create_signer_with_capability(signer_cap)
    }

    public fun get_resource_address(): address acquires PermissionConfig {
        signer::address_of(&get_signer())
    }
}
```

#### Move.toml Configuration

```toml
[package]
name = "LuckySurvivor"
version = "1.0.0"

[addresses]
lucky_survivor = "_"  # Sẽ được fill khi deploy
deployer = "_"        # Admin wallet address

[dependencies.AptosFramework]
git = "https://github.com/aptos-labs/aptos-framework.git"
rev = "testnet"
subdir = "aptos-framework"
```

#### Deploy Commands

```bash
# First-time deployment (creates resource account)
aptos move create-resource-and-publish-package \
  --seed "lucky_survivor_v1" \
  --address-name lucky_survivor \
  --named-addresses deployer=0xYOUR_ADMIN_ADDRESS \
  --profile lucky-testnet

# Upgrade existing contract
aptos move compile --save-metadata
aptos move run \
  --function-id RESOURCE_ADDRESS::package_manager::upgrade \
  --args hex:$(cat build/LuckySurvivor/package-metadata.bcs | xxd -p | tr -d '\n') \
  --args "hex:[$(cat build/LuckySurvivor/bytecode_modules/*.mv | xxd -p | tr -d '\n')]" \
  --profile lucky-testnet
```

#### Benefits

| Aspect | Without Resource Account | With Resource Account |
|--------|--------------------------|----------------------|
| Remove functions | ❌ Not allowed | ⚠️ Still restricted* |
| Add functions | ✅ Allowed | ✅ Allowed |
| State migration | ❌ Complex | ✅ Same address |
| Admin control | Via deployer wallet | Via `upgrade()` entry |

*Aptos vẫn enforce upgrade policy, nhưng Resource Account cho phép quản lý tốt hơn.

---

## 2. Core Logic

### 2.1. Elimination Count Formula
```
elimination_count = floor(N / 4)

Ví dụ:
- 21 người → 5 loại/round → 4 rounds
- 38 người → 9 loại/round → 5 rounds  
- 50 người → 12 loại/round → 4-5 rounds
```

### 2.2. Final Round Logic
```
if (remaining_players <= elimination_count) {
    // Loại tất cả trừ 1
    bombs_this_round = remaining_players - 1;
}
```

### 2.3. Prize BPS (Basis Points)
```
R1 losers: 25 BPS  (0.25%)
R2 losers: 50 BPS  (0.50%)
R3 losers: 75 BPS  (0.75%)
R4+ losers: 100 BPS (1.00%)
Winner: prize_pool - total_consolation
```

---

## 3. Data Structures

### 3.1. Game State

```move
module lucky_survivor::game {
    use std::vector;
    use std::signer;
    use aptos_std::smart_table::{Self, SmartTable};
    use aptos_framework::randomness;
    use aptos_framework::event;
    use aptos_framework::timestamp;
    use lucky_survivor::vault;

    // === Constants ===
    const STATUS_PENDING: u8 = 0;
    const STATUS_SELECTION: u8 = 1;
    const STATUS_REVEALING: u8 = 2;
    const STATUS_VOTING: u8 = 3;      // NEW: Voting phase
    const STATUS_ENDED: u8 = 4;
    
    const VOTE_STOP: u8 = 0;
    const VOTE_CONTINUE: u8 = 1;

    // === Errors ===
    const E_GAME_NOT_PENDING: u64 = 2001;
    const E_BAO_ALREADY_CHOSEN: u64 = 2002;
    const E_PLAYER_ALREADY_CHOSE: u64 = 2003;
    const E_INVALID_BAO_INDEX: u64 = 2004;
    const E_ROUND_NOT_IN_SELECTION: u64 = 2005;
    const E_PLAYER_NOT_ACTIVE: u64 = 2006;
    const E_TARGET_ALREADY_CHOSE: u64 = 2007;
    const E_NOT_ENOUGH_PLAYERS: u64 = 2008;
    const E_GAME_NOT_STARTED: u64 = 2009;

    // === Structs ===
    struct Game has key {
        round: u8,
        status: u8,
        players: vector<address>,               // Active players this round
        all_players: vector<address>,           // All players who joined
        elimination_count: u64,                 // Fixed = floor(N/4)
        bao_assignments: SmartTable<u64, address>,
        player_to_bao: SmartTable<address, u64>,
        total_bao: u64,
        bomb_indices: vector<u64>,
        round_deadline: u64,
        prize_pool: u64,
        consolation_bps: vector<u64>,           // [25, 50, 75, 100] for R1-R4+
        votes: SmartTable<address, u8>,         // NEW: player -> vote (STOP=0, CONTINUE=1)
        vote_deadline: u64,                     // NEW: Voting phase deadline
    }

    // === Events ===
    #[event]
    struct PlayerJoined has drop, store {
        player: address,
        total_players: u64,
    }

    #[event]
    struct GameStarted has drop, store {
        round: u8,
        num_players: u64,
        elimination_count: u64,
        deadline: u64,
    }

    #[event]
    struct BaoChosen has drop, store {
        player: address,
        bao_index: u64,
        chosen_for: address,
    }

    #[event]
    struct BombsRevealed has drop, store {
        round: u8,
        bomb_indices: vector<u64>,
        eliminated: vector<address>,
        consolation_per_person: u64,
    }

    #[event]
    struct RoundEnded has drop, store {
        round: u8,
        survivors_count: u64,
    }

    #[event]
    struct GameEnded has drop, store {
        winner: address,
        prize: u64,
    }
    
    // NEW: Voting Events
    #[event]
    struct VotingStarted has drop, store {
        round: u8,
        survivors_count: u64,
        deadline: u64,
    }
    
    #[event]
    struct PlayerVoted has drop, store {
        player: address,
        vote: u8,  // 0=STOP, 1=CONTINUE
    }
    
    #[event]
    struct VotingResolved has drop, store {
        result: u8,  // 0=ALL_STOP (split), 1=CONTINUE
        continue_count: u64,
        stop_count: u64,
    }
    
    #[event]
    struct PrizeSplit has drop, store {
        survivors: vector<address>,
        prize_per_person: u64,
    }
}
```

---

## 4. Core Functions Implementation

### 4.1. Initialize

```move
public entry fun initialize(
    admin: &signer,
    prize_pool: u64,
) {
    // Default BPS: R1=25, R2=50, R3=75, R4+=100
    move_to(admin, Game {
        round: 0,
        status: STATUS_PENDING,
        players: vector::empty(),
        all_players: vector::empty(),
        elimination_count: 0,  // Set when game starts
        bao_assignments: smart_table::new(),
        player_to_bao: smart_table::new(),
        total_bao: 0,
        bomb_indices: vector::empty(),
        round_deadline: 0,
        prize_pool,
        consolation_bps: vector[25, 50, 75, 100],
    });
}

#[test_only]
public fun init_for_test(admin: &signer, prize_pool: u64) {
    initialize(admin, prize_pool);
}
```

### 4.2. Join Game

```move
public entry fun join_game(user: &signer) acquires Game {
    let addr = signer::address_of(user);
    let game = borrow_global_mut<Game>(@lucky_survivor);
    
    assert!(game.status == STATUS_PENDING, E_GAME_NOT_PENDING);
    
    // Prevent duplicate join
    assert!(!vector::contains(&game.players, &addr), E_PLAYER_ALREADY_CHOSE);
    
    vector::push_back(&mut game.players, addr);
    vector::push_back(&mut game.all_players, addr);
    
    event::emit(PlayerJoined {
        player: addr,
        total_players: vector::length(&game.players),
    });
}
```

### 4.3. Start Game

```move
public entry fun start_game(admin: &signer, round_duration_secs: u64) acquires Game {
    let game = borrow_global_mut<Game>(@lucky_survivor);
    assert!(game.status == STATUS_PENDING, E_GAME_NOT_PENDING);
    
    let num_players = vector::length(&game.players);
    assert!(num_players >= 5, E_NOT_ENOUGH_PLAYERS);  // Minimum 5 players
    
    // Calculate fixed elimination count for entire game
    game.elimination_count = num_players / 4;
    if (game.elimination_count == 0) {
        game.elimination_count = 1;  // At least 1
    };
    
    game.round = 1;
    game.status = STATUS_SELECTION;
    game.total_bao = num_players;
    game.round_deadline = timestamp::now_seconds() + round_duration_secs;
    
    event::emit(GameStarted {
        round: game.round,
        num_players,
        elimination_count: game.elimination_count,
        deadline: game.round_deadline,
    });
}
```

### 4.4. Choose Bao

```move
public entry fun choose_bao(user: &signer, bao_index: u64) acquires Game {
    let addr = signer::address_of(user);
    choose_bao_internal(addr, bao_index, addr);
}

public entry fun choose_bao_for_other(
    user: &signer,
    bao_index: u64,
    target: address
) acquires Game {
    let addr = signer::address_of(user);
    let game = borrow_global<Game>(@lucky_survivor);
    assert!(vector::contains(&game.players, &addr), E_PLAYER_NOT_ACTIVE);
    
    choose_bao_internal(addr, bao_index, target);
}

fun choose_bao_internal(caller: address, bao_index: u64, target: address) acquires Game {
    let game = borrow_global_mut<Game>(@lucky_survivor);
    
    assert!(game.status == STATUS_SELECTION, E_ROUND_NOT_IN_SELECTION);
    assert!(bao_index < game.total_bao, E_INVALID_BAO_INDEX);
    assert!(!smart_table::contains(&game.bao_assignments, bao_index), E_BAO_ALREADY_CHOSEN);
    assert!(!smart_table::contains(&game.player_to_bao, target), E_PLAYER_ALREADY_CHOSE);
    assert!(vector::contains(&game.players, &target), E_PLAYER_NOT_ACTIVE);
    
    smart_table::add(&mut game.bao_assignments, bao_index, target);
    smart_table::add(&mut game.player_to_bao, target, bao_index);
    
    event::emit(BaoChosen {
        player: caller,
        bao_index,
        chosen_for: target,
    });
}
```

### 4.5. Finalize Selection (Auto-assign)

```move
public entry fun finalize_selection(admin: &signer) acquires Game {
    let game = borrow_global_mut<Game>(@lucky_survivor);
    assert!(game.status == STATUS_SELECTION, E_ROUND_NOT_IN_SELECTION);
    
    // Find unassigned players
    let unassigned_players = vector::empty<address>();
    let i = 0;
    let len = vector::length(&game.players);
    while (i < len) {
        let player = *vector::borrow(&game.players, i);
        if (!smart_table::contains(&game.player_to_bao, player)) {
            vector::push_back(&mut unassigned_players, player);
        };
        i = i + 1;
    };
    
    // Find unassigned bao
    let unassigned_bao = vector::empty<u64>();
    let j = 0;
    while (j < game.total_bao) {
        if (!smart_table::contains(&game.bao_assignments, j)) {
            vector::push_back(&mut unassigned_bao, j);
        };
        j = j + 1;
    };
    
    // Auto-assign
    let k = 0;
    let min_len = min(
        vector::length(&unassigned_players),
        vector::length(&unassigned_bao)
    );
    while (k < min_len) {
        let player = *vector::borrow(&unassigned_players, k);
        let bao = *vector::borrow(&unassigned_bao, k);
        smart_table::add(&mut game.bao_assignments, bao, player);
        smart_table::add(&mut game.player_to_bao, player, bao);
        k = k + 1;
    };
    
    game.status = STATUS_REVEALING;
}

fun min(a: u64, b: u64): u64 {
    if (a < b) { a } else { b }
}
```

### 4.6. Reveal Bombs (Randomness)

```move
#[randomness]
entry fun reveal_bombs(admin: &signer) acquires Game {
    let game = borrow_global_mut<Game>(@lucky_survivor);
    assert!(game.status == STATUS_REVEALING, E_GAME_NOT_STARTED);
    
    let remaining = vector::length(&game.players);
    
    // Calculate bombs for this round
    let bombs_count = if (remaining <= game.elimination_count) {
        remaining - 1  // Final round: leave only 1
    } else {
        game.elimination_count
    };
    
    // Generate random bomb positions (no duplicates)
    let bombs = vector::empty<u64>();
    let used = vector::empty<u64>();
    
    let i = 0;
    while (i < bombs_count) {
        let idx = randomness::u64_range(0, game.total_bao);
        while (vector::contains(&used, &idx) || 
               !smart_table::contains(&game.bao_assignments, idx)) {
            idx = (idx + 1) % game.total_bao;
        };
        vector::push_back(&bombs, idx);
        vector::push_back(&used, idx);
        i = i + 1;
    };
    
    game.bomb_indices = bombs;
    
    // Calculate consolation for this round
    let consolation_bps = get_consolation_bps(game.round, &game.consolation_bps);
    let consolation_amount = game.prize_pool * consolation_bps / 10000;
    
    // Determine eliminated players
    let eliminated = vector::empty<address>();
    let j = 0;
    while (j < vector::length(&bombs)) {
        let bomb_idx = *vector::borrow(&bombs, j);
        let victim = *smart_table::borrow(&game.bao_assignments, bomb_idx);
        vector::push_back(&eliminated, victim);
        
        // Record consolation prize
        vault::record_prize(victim, consolation_amount);
        j = j + 1;
    };
    
    event::emit(BombsRevealed {
        round: game.round,
        bomb_indices: bombs,
        eliminated,
        consolation_per_person: consolation_amount,
    });
    
    // Remove eliminated from active players
    remove_players(&mut game.players, &eliminated);
    
    // Check if game ended
    let survivors_count = vector::length(&game.players);
    if (survivors_count <= 1) {
        if (survivors_count == 1) {
            let winner = *vector::borrow(&game.players, 0);
            // Winner gets remaining pool (approximation - actual should track spent)
            let winner_prize = calculate_winner_prize(game);
            vault::record_prize(winner, winner_prize);
            event::emit(GameEnded { winner, prize: winner_prize });
        };
        game.status = STATUS_ENDED;
    } else {
        setup_next_round(game);
        event::emit(RoundEnded {
            round: game.round - 1,
            survivors_count,
        });
    };
}

fun get_consolation_bps(round: u8, bps_list: &vector<u64>): u64 {
    let idx = ((round as u64) - 1);
    let len = vector::length(bps_list);
    if (idx < len) {
        *vector::borrow(bps_list, idx)
    } else {
        *vector::borrow(bps_list, len - 1)  // Use last value for R4+
    }
}

fun calculate_winner_prize(game: &Game): u64 {
    // Simplified: winner gets remaining pool
    // In production, track total_consolation_paid
    game.prize_pool * 75 / 100  // Approximate 75% for winner
}

fun setup_next_round(game: &mut Game) {
    // Clear assignments for new round
    game.bao_assignments = smart_table::new();
    game.player_to_bao = smart_table::new();
    game.bomb_indices = vector::empty();
    
    game.round = game.round + 1;
    game.total_bao = vector::length(&game.players);
    game.status = STATUS_SELECTION;
}

fun remove_players(players: &mut vector<address>, to_remove: &vector<address>) {
    let i = 0;
    while (i < vector::length(to_remove)) {
        let addr = *vector::borrow(to_remove, i);
        let (found, idx) = vector::index_of(players, &addr);
        if (found) {
            vector::remove(players, idx);
        };
        i = i + 1;
    };
}
```

### 4.8. Voting Phase Functions (NEW)

```move
// === Error Codes for Voting ===
const E_NOT_IN_VOTING: u64 = 2010;
const E_ALREADY_VOTED: u64 = 2011;

// Start voting after reveal (called internally)
fun start_voting_phase(game: &mut Game, vote_duration_secs: u64) {
    game.votes.clear();
    game.vote_deadline = timestamp::now_seconds() + vote_duration_secs;
    game.status = STATUS_VOTING;
    
    event::emit(VotingStarted {
        round: game.round,
        survivors_count: game.players.length(),
        deadline: game.vote_deadline,
    });
}

// User votes STOP (0) or CONTINUE (1)
public entry fun vote(user: &signer, choice: u8) acquires Game {
    let addr = signer::address_of(user);
    let game = borrow_global_mut<Game>(@lucky_survivor);
    
    assert!(game.status == STATUS_VOTING, E_NOT_IN_VOTING);
    assert!(game.players.contains(&addr), E_PLAYER_NOT_ACTIVE);
    assert!(!game.votes.contains(addr), E_ALREADY_VOTED);
    
    game.votes.add(addr, choice);
    
    event::emit(PlayerVoted { player: addr, vote: choice });
}

// Admin resolves voting
public entry fun finalize_voting(admin: &signer) acquires Game {
    assert!(signer::address_of(admin) == @lucky_survivor, E_GAME_NOT_PENDING);
    let game = borrow_global_mut<Game>(@lucky_survivor);
    assert!(game.status == STATUS_VOTING, E_NOT_IN_VOTING);
    
    // Count votes
    let continue_count: u64 = 0;
    let stop_count: u64 = 0;
    let i = 0;
    let len = game.players.length();
    
    while (i < len) {
        let player = game.players[i];
        if (game.votes.contains(player)) {
            let vote = *game.votes.borrow(player);
            if (vote == VOTE_CONTINUE) {
                continue_count = continue_count + 1;
            } else {
                stop_count = stop_count + 1;
            }
        } else {
            // Default = CONTINUE if no vote
            continue_count = continue_count + 1;
        };
        i = i + 1;
    };
    
    event::emit(VotingResolved {
        result: if (continue_count > 0) { VOTE_CONTINUE } else { VOTE_STOP },
        continue_count,
        stop_count,
    });
    
    // Resolve
    if (continue_count > 0) {
        // At least 1 person wants to continue
        setup_next_round(game);
    } else {
        // ALL voted STOP → Split prize equally
        split_prize_equally(game);
        game.status = STATUS_ENDED;
    }
}

// Split remaining pool equally among survivors
fun split_prize_equally(game: &Game) {
    let survivors_count = game.players.length();
    if (survivors_count == 0) { return };
    
    let remaining_pool = calculate_remaining_pool(game);
    let prize_per_person = remaining_pool / survivors_count;
    
    let i = 0;
    while (i < survivors_count) {
        let player = game.players[i];
        vault::record_prize(player, prize_per_person);
        i = i + 1;
    };
    
    event::emit(PrizeSplit {
        survivors: game.players,
        prize_per_person,
    });
}

// Calculate remaining pool (simplified, should track consolation spent)
fun calculate_remaining_pool(game: &Game): u64 {
    game.prize_pool * 75 / 100  // Approximate
}
```

### 4.7. View Functions

```move
#[view]
public fun get_game_state(): (u8, u8, u64, u64, u64, u64) acquires Game {
    let game = borrow_global<Game>(@lucky_survivor);
    (
        game.round,
        game.status,
        vector::length(&game.players),
        game.total_bao,
        game.elimination_count,
        game.round_deadline,
    )
}

#[view]
public fun get_players(): vector<address> acquires Game {
    borrow_global<Game>(@lucky_survivor).players
}

#[view]
public fun get_bao_assignment(bao_index: u64): (bool, address) acquires Game {
    let game = borrow_global<Game>(@lucky_survivor);
    if (smart_table::contains(&game.bao_assignments, bao_index)) {
        (true, *smart_table::borrow(&game.bao_assignments, bao_index))
    } else {
        (false, @0x0)
    }
}

#[view]
public fun get_player_bao(player: address): (bool, u64) acquires Game {
    let game = borrow_global<Game>(@lucky_survivor);
    if (smart_table::contains(&game.player_to_bao, player)) {
        (true, *smart_table::borrow(&game.player_to_bao, player))
    } else {
        (false, 0)
    }
}

#[view]
public fun get_bomb_indices(): vector<u64> acquires Game {
    borrow_global<Game>(@lucky_survivor).bomb_indices
}

#[view]
public fun get_elimination_count(): u64 acquires Game {
    borrow_global<Game>(@lucky_survivor).elimination_count
}
```

---

## 5. TDD Roadmap

### Cycle 1: Vault ✅ DONE
- [x] Task 1.1: Init Vault
- [x] Task 1.2: Deposit
- [x] Task 1.3: Record Prize
- [x] Task 1.4: Claim Prize

### Cycle 2: Game Setup ✅ DONE
- [x] **Task 2.1: Initialize Game**
  - Code `game::initialize`
  - Test: Game struct created
  
- [x] **Task 2.2: Join Game**
  - Code `game::join_game`
  - Test: Players added to list

- [x] **Task 2.3: Start Game**
  - Code `game::start_game`
  - Test: elimination_count = floor(N/4)

### Cycle 3: Selection Phase ✅ DONE
- [x] **Task 3.1: Choose Bao**
  - Code `game::choose_bao`
  - Test: Assignment recorded
  - Test FAIL: Duplicate bao

- [x] **Task 3.2: Choose for Other**
  - Code `game::choose_bao_for_other`
  - Test: Target assigned

- [x] **Task 3.3: Finalize Selection**
  - Code `game::finalize_selection`
  - Test: Auto-assign works

### Cycle 4: Reveal & Elimination ✅ DONE (Unit Tests)
- [x] **Task 4.1: Reveal Bombs**
  - Code `game::reveal_bombs`
  - ⚠️ Requires Devnet for randomness testing

- [ ] **Task 4.2: Multi-round Flow**
  - Integration test on Devnet

### Cycle 4.5: Voting Phase ✅ DONE
- [x] **Task 4.5.1: Vote Function**
  - Code `game::vote(user, choice)` 
  - choice: VOTE_STOP (0) or VOTE_CONTINUE (1)
  - Test: Vote recorded
  - Test FAIL: Not in VOTING status

- [x] **Task 4.5.2: Finalize Voting**
  - Code `game::finalize_voting(admin)`
  - Logic: 
    - If ANY vote CONTINUE → `setup_next_round()`
    - If ALL vote STOP → split remaining pool equally
  - Default: players who didn't vote = CONTINUE
  - Test: Continue case → status = SELECTION
  - Test: All STOP → status = ENDED, prizes split

### Cycle 5: Prizes ✅ DONE (Partial)
- [x] **Task 5.1: BPS Consolation**
  - Implemented in `get_consolation_bps()`

- [x] **Task 5.2: Winner Prize**
  - Implemented in `calculate_winner_prize()`

- [x] **Task 5.3: Split Prize (Voting STOP)**
  - Implemented in `split_prize_equally()`
  - Test: `test_finalize_voting_all_stop`

### Cycle 6: Integration Testing (TypeScript SDK) 🚀 NEW
> Test full game flow trên Testnet với multiple wallets & Fee Payer

**Setup:**
- [ ] **Task 6.0: Project Setup**
  - Init `pnpm` trong `apps/sc`
  - Install `@aptos-labs/ts-sdk`, `dotenv-cli`, `ts-node`
  - Create `scripts/CONFIG.ts` (theo pattern oripa-sc)
  - Create `.env` với `APTOS_NETWORK=testnet`, `APTOS_API_KEY`
  - Create admin wallet (fee payer) with funded APT

**Wallet Generation (SDK):**
```typescript
// Generate wallets programmatically
const player = Account.generate();

// Fund từ Faucet API (không cần lên web!)
await aptos.fundAccount({
  accountAddress: player.accountAddress,
  amount: 100_000_000, // 1 APT
});
```

**Integration Tests:**
- [ ] **Task 6.1: Full Game Flow - Happy Path**
  - Script: `scripts/test_full_game.ts`
  - Steps:
    1. Generate 5 test wallets, fund từ SDK Faucet API
    2. Mỗi wallet gọi `join_game` (với Fee Payer)
    3. Admin gọi `start_game(120)`
    4. Verify `get_status() == 1` (SELECTION)
    5. Mỗi player gọi `choose_bao(baoIndex)` (với Fee Payer)
    6. Admin gọi `finalize_selection`
    7. Verify `get_status() == 2` (REVEALING)
    8. Admin gọi `reveal_bombs` (test randomness!)
    9. Verify `get_status() == 3` (VOTING)
    10. Some vote CONTINUE, some vote STOP (với Fee Payer)
    11. Admin gọi `finalize_voting`
    12. Verify next round hoặc game ends

- [ ] **Task 6.2: Fee Payer Pattern** ⚡ NEW
  - Admin account trả gas cho tất cả players
  - Players không cần hold APT (chỉ cần account exist)
  - Pattern:
  ```typescript
  const tx = await aptos.transaction.build.simple({
    sender: player.accountAddress,
    withFeePayer: true,  // 👈 Enable fee payer
    data: {
      function: `${CONTRACT_ADDRESS}::game::join_game`,
      functionArguments: [],
    },
  });
  
  // Player signs first
  const playerSig = aptos.transaction.sign({
    signer: player,
    transaction: tx,
  });
  
  // Fee payer (admin) signs and pays gas
  const feePayerSig = aptos.transaction.signAsFeePayer({
    signer: admin,
    transaction: tx,
  });
  
  // Submit with both signatures
  const result = await aptos.transaction.submit.simple({
    transaction: tx,
    senderAuthenticator: playerSig,
    feePayerAuthenticator: feePayerSig,
  });
  ```

- [ ] **Task 6.3: Edge Cases**
  - Test: Join after game started → should fail
  - Test: Choose bao in wrong phase → should fail
  - Test: Vote twice → should fail
  - Test: Non-admin calls admin functions → should fail

- [ ] **Task 6.4: Multi-round Flow**
  - Start với 21 players
  - R1: 5 eliminated → 16 survive → vote CONTINUE
  - R2: 4 eliminated → 12 survive → vote CONTINUE
  - R3: 3 eliminated → 9 survive → vote CONTINUE
  - R4: 2 eliminated → 7 survive → ALL vote STOP
  - Verify split prize equally

- [ ] **Task 6.5: Winner Scenario**
  - Continue until 1 survivor
  - Verify winner gets full prize
  - Verify `claim_prizes` works

**npm scripts (package.json):**
```json
{
  "scripts": {
    "test:full-game": "dotenv -e .env -- ts-node scripts/test_full_game.ts",
    "test:fee-payer": "dotenv -e .env -- ts-node scripts/test_fee_payer.ts",
    "test:edge-cases": "dotenv -e .env -- ts-node scripts/test_edge_cases.ts",
    "test:multi-round": "dotenv -e .env -- ts-node scripts/test_multi_round.ts",
    "reset-game": "dotenv -e .env -- ts-node scripts/reset_game.ts"
  }
}
```

**⚠️ IMPORTANT: Best Practices for Integration Testing (ĐỌC KỸ TRƯỚC KHI TEST)**

> **Mục đích**: Phần này lưu các lưu ý quan trọng để tránh lặp lỗi. AI PHẢI đọc phần này trước khi hướng dẫn integration testing.

### BP1: Simulate trước khi Submit (LUÔN LUÔN!)
```typescript
// Simulate = FREE, không tốn gas
const [result] = await aptos.transaction.simulate.simple({
  signerPublicKey: player.publicKey,
  transaction: tx,
});

if (!result.success) {
  console.log("❌ Would fail:", result.vm_status);
  return; // KHÔNG submit transaction fail
}

// Chỉ submit nếu simulate thành công
await aptos.signAndSubmitTransaction({ signer: player, transaction: tx });
```

### BP2: Dùng `reset_game` thay vì Redeploy

| Action | Gas cost |
|--------|----------|
| Redeploy contract | ~0.06 APT |
| `reset_game()` | ~0.001 APT |

**KHI MUỐN TEST LẠI TỪ ĐẦU → GỌI `reset_game`, KHÔNG redeploy!**

### BP3: Reuse Test Wallets (Persist Private Keys)
```typescript
// Lưu private keys trong .env hoặc file riêng
// Tạo 1 lần, xài lại nhiều lần
const PLAYER_1_PK = process.env.PLAYER_1_PRIVATE_KEY;
const player1 = Account.fromPrivateKey({ 
  privateKey: new Ed25519PrivateKey(PLAYER_1_PK) 
});
```

### BP4: Chỉ Fund khi cần thiết
```typescript
const balance = await aptos.getAccountAPTAmount({ 
  accountAddress: player.accountAddress 
});

if (balance < 50_000_000) { // < 0.5 APT
  console.log("Funding player...");
  await aptos.fundAccount({ 
    accountAddress: player.accountAddress, 
    amount: 100_000_000 
  });
}
// Nếu đủ balance → skip funding
```

### BP5: View Functions = FREE
```typescript
// KHÔNG tốn gas, gọi thoải mái
const status = await aptos.view({ 
  payload: { function: `${ADDR}::game::get_status` } 
});
```

### BP6: Gas Cost Reference Table

| Action | Approx Gas |
|--------|------------|
| View functions | **FREE** |
| Simulate | **FREE** |
| `reset_game` | ~0.001 APT |
| `join_game` | ~0.001 APT |
| `choose_bao` | ~0.001 APT |
| `vote` | ~0.001 APT |
| `reveal_bombs` | ~0.003 APT |
| `finalize_voting` | ~0.002 APT |
| Full game (5 players) | ~0.02 APT |
| **50 test runs** | **~1 APT** |

### BP7: Admin Wallet Recommendation
- **Fund admin với 10 APT** → đủ cho ~500 test runs
- Admin = Fee Payer cho tất cả players
- **KHÔNG để admin hết APT giữa chừng test!**

### BP8: Common Mistakes to Avoid
1. ❌ Quên gọi `reset_game` trước test mới → Game stuck ở status cũ
2. ❌ Không simulate → Tốn gas cho failed transactions
3. ❌ Generate wallet mới mỗi lần → Tốn funding
4. ❌ Quên wait for transaction confirmation → Race condition
5. ❌ Gọi entry function thay vì view function để check state → Tốn gas

---

### Test Helpers Specification (scripts/test-helpers.ts)

> **Mục đích**: Định nghĩa trước các helper functions để tái sử dụng trong tất cả integration tests. VIẾT HELPERS TRƯỚC, TEST SAU!

#### 1. Setup & Config Helpers

```typescript
// scripts/test-helpers.ts

import { 
  Account, Aptos, AptosConfig, Network, 
  Ed25519PrivateKey, AccountAddress,
  UserTransactionResponse 
} from "@aptos-labs/ts-sdk";

// ============ CONFIG ============
export const CONFIG = {
  NETWORK: process.env.APTOS_NETWORK as Network || Network.TESTNET,
  API_KEY: process.env.APTOS_API_KEY,
  CONTRACT_ADDRESS: process.env.CONTRACT_ADDRESS || "0xed9fe33e1551e4f7b5bbbdbec6a0f5c4b14f6fab17e9d9ac578c35e809af72b6",
  ADMIN_PRIVATE_KEY: process.env.ADMIN_PRIVATE_KEY,
};

export const aptos = new Aptos(
  new AptosConfig({
    network: CONFIG.NETWORK,
    clientConfig: { API_KEY: CONFIG.API_KEY },
  })
);

export const GAME_MODULE = `${CONFIG.CONTRACT_ADDRESS}::game`;
export const VAULT_MODULE = `${CONFIG.CONTRACT_ADDRESS}::vault`;
```

#### 2. Account Helpers

```typescript
// ============ ACCOUNT HELPERS ============

/** Load admin account from env */
export function getAdmin(): Account {
  if (!CONFIG.ADMIN_PRIVATE_KEY) throw new Error("ADMIN_PRIVATE_KEY not set");
  return Account.fromPrivateKey({
    privateKey: new Ed25519PrivateKey(CONFIG.ADMIN_PRIVATE_KEY),
  });
}

/** Generate new player account */
export function generatePlayer(): Account {
  return Account.generate();
}

/** Generate multiple players */
export function generatePlayers(count: number): Account[] {
  return Array(count).fill(0).map(() => Account.generate());
}

/** Fund account if balance < threshold (FREE via Faucet API) */
export async function ensureFunded(
  account: Account, 
  minBalance = 50_000_000 // 0.5 APT
): Promise<void> {
  const balance = await aptos.getAccountAPTAmount({ 
    accountAddress: account.accountAddress 
  });
  
  if (balance < minBalance) {
    console.log(`💰 Funding ${account.accountAddress.toString().slice(0, 10)}...`);
    await aptos.fundAccount({
      accountAddress: account.accountAddress,
      amount: 100_000_000, // 1 APT
    });
  }
}

/** Setup test players: generate, fund, return array */
export async function setupPlayers(count: number): Promise<Account[]> {
  const players = generatePlayers(count);
  await Promise.all(players.map(p => ensureFunded(p)));
  console.log(`✅ ${count} players created and funded`);
  return players;
}
```

#### 3. Transaction Helpers (with Fee Payer)

```typescript
// ============ TRANSACTION HELPERS ============

/** Execute entry function with simulation check */
export async function executeEntry(
  signer: Account,
  functionName: string,
  args: any[] = [],
  module = GAME_MODULE
): Promise<UserTransactionResponse> {
  const tx = await aptos.transaction.build.simple({
    sender: signer.accountAddress,
    data: {
      function: `${module}::${functionName}`,
      functionArguments: args,
    },
  });

  // Simulate first (FREE)
  const [simResult] = await aptos.transaction.simulate.simple({
    signerPublicKey: signer.publicKey,
    transaction: tx,
  });

  if (!simResult.success) {
    throw new Error(`Simulation failed: ${simResult.vm_status}`);
  }

  // Submit
  const result = await aptos.signAndSubmitTransaction({ signer, transaction: tx });
  const response = await aptos.waitForTransaction({ transactionHash: result.hash });
  
  return response as UserTransactionResponse;
}

/** Execute with Fee Payer (player signs, admin pays gas) */
export async function executeWithFeePayer(
  player: Account,
  admin: Account,
  functionName: string,
  args: any[] = [],
  module = GAME_MODULE
): Promise<UserTransactionResponse> {
  const tx = await aptos.transaction.build.simple({
    sender: player.accountAddress,
    withFeePayer: true,
    data: {
      function: `${module}::${functionName}`,
      functionArguments: args,
    },
  });

  // Player signs
  const playerSig = aptos.transaction.sign({ signer: player, transaction: tx });
  
  // Admin signs as fee payer
  const feePayerSig = aptos.transaction.signAsFeePayer({ signer: admin, transaction: tx });

  // Submit with both signatures
  const result = await aptos.transaction.submit.simple({
    transaction: tx,
    senderAuthenticator: playerSig,
    feePayerAuthenticator: feePayerSig,
  });

  const response = await aptos.waitForTransaction({ transactionHash: result.hash });
  return response as UserTransactionResponse;
}
```

#### 4. View Helpers (FREE - no gas)

```typescript
// ============ VIEW HELPERS ============

/** Get game status */
export async function getGameStatus(): Promise<number> {
  const [status] = await aptos.view({
    payload: { function: `${GAME_MODULE}::get_status` },
  });
  return Number(status);
}

/** Get players count */
export async function getPlayersCount(): Promise<number> {
  const [count] = await aptos.view({
    payload: { function: `${GAME_MODULE}::get_players_count` },
  });
  return Number(count);
}

/** Get current round */
export async function getRound(): Promise<number> {
  const [round] = await aptos.view({
    payload: { function: `${GAME_MODULE}::get_round` },
  });
  return Number(round);
}

/** Get claimable balance for address */
export async function getClaimableBalance(address: AccountAddress): Promise<number> {
  const [balance] = await aptos.view({
    payload: { 
      function: `${VAULT_MODULE}::get_claimable_balance`,
      functionArguments: [address.toString()],
    },
  });
  return Number(balance);
}

/** Game status enum helper */
export const GameStatus = {
  PENDING: 0,
  SELECTION: 1,
  REVEALING: 2,
  VOTING: 3,
  ENDED: 4,
} as const;
```

#### 5. Architecture Decision: Keep Helpers Generic

> **Decision:** Assertion Helpers and Game Flow Helpers are **NOT** included in `test-helpers.ts`.
> 
> **Rationale:**
> - `test-helpers.ts` = Generic SDK wrappers (accounts, transactions, views)
> - `test_xxx.ts` = Business logic, game-specific assertions
> 
> **Benefits:**
> 1. **Separation of Concerns** - Helpers = infrastructure, Tests = business logic
> 2. **Flexibility** - Each test can define its own assertions
> 3. **Less Coupling** - Changing game logic doesn't require helper changes
> 4. **Cleaner Helpers** - Small, focused, easy to maintain

**Example: Business Logic in Test File**
```typescript
// scripts/test_full_game.ts
import { accountHelpers, transactionHelpers, GameStatus } from "./test-helpers";
import { GAME_MODULE } from "./CONFIG";

async function assertStatus(expected: number, message = "") {
  const [status] = await transactionHelpers.view("get_status");
  if (Number(status) !== expected) {
    throw new Error(`Status mismatch: expected ${expected}, got ${status}. ${message}`);
  }
  console.log(`✅ Status is ${expected} ${message}`);
}

async function main() {
  const admin = accountHelpers.getAdmin();
  const players = await accountHelpers.setupPlayers(5);
  
  // Join all players
  for (const player of players) {
    await transactionHelpers.executeWithFeePayer(player, admin, "join_game");
  }
  
  // Verify
  const [count] = await transactionHelpers.view("get_players_count");
  console.log(`Players joined: ${count}`);
}

main().catch(console.error);
```
}

/** Setup complete game: reset → init vault/game → players join → start */
export async function setupFullGame(
  admin: Account,
  playerCount: number,
  prizePool = 100_000_000,
  duration = 120
): Promise<{ admin: Account; players: Account[] }> {
  console.log("\n🎮 Setting up full game...");
  
  // Reset
  await resetGame(admin);
  
  // Initialize (may fail if already initialized - OK)
  try {
    await executeEntry(admin, "initialize", [], VAULT_MODULE);
  } catch { console.log("ℹ️ Vault already initialized"); }
  
  try {
    await executeEntry(admin, "initialize", [prizePool]);
  } catch { console.log("ℹ️ Game already initialized"); }
  
  // Setup players
  const players = await setupPlayers(playerCount);
  
  // Join
  await allPlayersJoin(players, admin);
  
  // Start game
  await executeEntry(admin, "start_game", [duration]);
  await assertStatus(GameStatus.SELECTION);
  
  console.log("🎮 Game ready!\n");
  return { admin, players };
}
```

#### 7. File Structure After Setup

```
apps/sc/
├── scripts/
│   ├── CONFIG.ts              # Network config, addresses
│   ├── test-helpers.ts        # All helpers above
│   ├── test_full_game.ts      # Task 6.1
│   ├── test_fee_payer.ts      # Task 6.2
│   ├── test_edge_cases.ts     # Task 6.3
│   ├── test_multi_round.ts    # Task 6.4
│   └── reset_game.ts          # Utility script
├── .env                       # Environment variables
├── package.json
└── tsconfig.json
```

#### 8. Example Test Using Helpers

```typescript
// scripts/test_full_game.ts
import { getAdmin, setupFullGame, allPlayersChooseBao, executeEntry, assertStatus, GameStatus } from "./test-helpers";

async function main() {
  const admin = getAdmin();
  
  // Setup game with 5 players
  const { players } = await setupFullGame(admin, 5);
  
  // Phase: Selection
  await allPlayersChooseBao(players, admin);
  
  // Phase: Finalize selection
  await executeEntry(admin, "finalize_selection");
  await assertStatus(GameStatus.REVEALING);
  
  // Phase: Reveal bombs (test randomness!)
  await executeEntry(admin, "reveal_bombs");
  
  // Check result
  const status = await getGameStatus();
  if (status === GameStatus.VOTING) {
    console.log("🗳️ Multiple survivors - voting phase");
  } else if (status === GameStatus.ENDED) {
    console.log("🏆 Game ended - winner determined");
  }
}

main().catch(console.error);
```

---## 6. Test Commands

```bash
# Unit tests
aptos move test --named-addresses lucky_survivor=0xCAFE

# Deploy to Devnet
aptos init --profile lucky-survivor --network devnet
aptos move publish \
  --package-dir apps/sc \
  --named-addresses lucky_survivor=default \
  --profile lucky-survivor \
  --assume-yes
```

---

## 7. Test Scenarios

| Scenario | Input | Expected |
|----------|-------|----------|
| Initialize | prize_pool=200 | Game created, status=PENDING |
| Join 21 players | 21 users call join | players.length=21 |
| Start game | admin starts | elimination_count=5 |
| Choose bao 0 | User A picks 0 | assignments[0]=A |
| Choose taken bao | User B picks 0 | Abort E_BAO_ALREADY_CHOSEN |
| Finalize | 5 didn't pick | 5 auto-assigned |
| Reveal R1 | 21 players | 5 eliminated, status=VOTING |
| Vote CONTINUE | 1 player votes | Vote recorded |
| Vote STOP | Other votes STOP | Vote recorded |
| Finalize voting (1 CONTINUE) | - | status=SELECTION (next round) |
| All vote STOP | All survivors | status=ENDED, split prize |
| Reveal R4 (final) | 6 players | 5 eliminated, 1 winner |
| Winner prize | - | ~$175 (87.5%) |

---

## 8. Fee Payer Notes

Contract không cần thay đổi cho Fee Payer. Logic ở Client/Server:

```typescript
// Client
const tx = await aptos.transaction.build.simple({
  sender: userAddress,
  withFeePayer: true,
  data: { function: `${MODULE}::game::choose_bao`, args: [baoIndex] },
});
const userSig = await wallet.signTransaction(tx);
await api.post('/sponsor', { tx, sig: userSig });

// Server
const feePayerSig = await feePayerAccount.sign(tx);
await aptos.submit({ tx, senderAuth: userSig, feePayerAuth: feePayerSig });
```
