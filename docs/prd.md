# PRODUCT REQUIREMENTS DOCUMENT (PRD)
## Project: Lì Xì Battle Royale (Lucky Survivor)
**Version**: 3.2 (Mass Multiplayer - Voting Phase)
**Last Updated**: 2026-01-17
**Language**: Vietnamese / English Technical Terms

---

## 1. TỔNG QUAN SẢN PHẨM (PRODUCT OVERVIEW)

### Concept
Mô phỏng trò chơi "Gắp thăm may mắn" (Russian Roulette style) dưới dạng các bao lì xì. Tất cả người chơi (N người) tham gia cùng lúc vào một đấu trường tâm lý, tranh nhau chọn bao lì xì trong thời gian giới hạn.

### Điểm khác biệt (Key Features)
- **Mass Multiplayer**: Tất cả N người chơi vào 1 game session (không chia phòng).
- **Simultaneous Selection**: Tất cả người chơi chọn đồng thời trong countdown, ai nhanh chọn được bao tốt.
- **Fixed Elimination**: Số người bị loại mỗi round cố định = `floor(N/4)`, đảm bảo ~4 rounds.
- **Voting Phase**: Sau mỗi round, survivors vote STOP (chia tiền) hoặc CONTINUE (tiếp tục).
- **All On-chain State**: Toàn bộ game state lưu trên contract, FE polling để cập nhật.
- **On-chain Randomness**: Sử dụng `aptos:randomness` để định đoạt vị trí Bom công bằng.
- **Percentage-based Prizes**: Thưởng an ủi tính theo % pool, linh hoạt với mọi số người chơi.
- **Fee Payer (Sponsored Transaction)**: User chọn bao không tốn gas, backend sponsor.

---

## 2. LUỒNG NGƯỜI DÙNG (USER FLOW)

1.  **Login**: Kết nối ví Aptos (Petra, Martian, Pontem...).
2.  **Lobby**:
    *   Người chơi nhấn "Join Game" để tham gia.
    *   Hệ thống hiển thị số lượng người đã join và countdown.
    *   Admin kích hoạt `start_game` khi đủ điều kiện (minimum 5 players).
3.  **Gameplay (Lặp lại cho đến khi còn 1 người hoặc tất cả vote STOP)**:
    *   **Selection Phase**: Countdown N phút, tất cả người chơi đồng thời chọn bao.
    *   **Reveal Phase**: Bot wallet gọi `reveal_bombs` → Random xác định vị trí bom.
    *   **Elimination**: Loại `elimination_count` người mỗi round. Người bị loại nhận giải an ủi.
    *   **Voting Phase** (nếu còn > 1 người):
        - Survivors được vote: **STOP** (chia tiền) hoặc **CONTINUE** (tiếp tục).
        - Có thời gian giới hạn để vote (30s-60s).
        - Default vote = CONTINUE nếu không vote.
    *   **Resolve**:
        - Nếu **có ≥ 1 người vote CONTINUE** → Admin gọi `start_next_round()`.
        - Nếu **TẤT CẢ vote STOP** → Chia đều remaining pool cho survivors.
4.  **Payout**: Người dùng tự Claim phần thưởng từ trang "My Rewards".

---

## 3. CƠ CHẾ GAMEPLAY (GAME MECHANICS)

### 3.1. Thiết lập game (Setup)
- **Số lượng**: N người chơi (minimum 5, recommended 10-50).
- **Số bao lì xì**: = Số người chơi trong round đó.
- **Số bom mỗi round**: = `elimination_count` (cố định từ đầu game).

### 3.2. Công thức Elimination Count
```
elimination_count = floor(N / 4)

Ví dụ:
- 21 người → floor(21/4) = 5 người/round
- 38 người → floor(38/4) = 9 người/round
- 50 người → floor(50/4) = 12 người/round
```

### 3.3. Ví dụ với 21 người
| Round | Bắt đầu | Loại | Còn lại |
|-------|---------|------|---------|
| R1 | 21 | 5 | 16 |
| R2 | 16 | 5 | 11 |
| R3 | 11 | 5 | 6 |
| R4 | 6 | 5 | **1 (WINNER)** |

### 3.4. Ví dụ với 38 người
| Round | Bắt đầu | Loại | Còn lại |
|-------|---------|------|---------|
| R1 | 38 | 9 | 29 |
| R2 | 29 | 9 | 20 |
| R3 | 20 | 9 | 11 |
| R4 | 11 | 9 | 2 |
| R5 | 2 | 1 | **1 (WINNER)** |

### 3.5. Round cuối (Final Round)
Khi `remaining_players <= elimination_count`:
- Loại tất cả trừ 1 người
- Người còn lại = **WINNER**

---

### 3.6. Vòng chơi (Round Loop)

#### A. Giai đoạn Chọn bao (Selection Phase)
- **Cơ chế**: Tất cả người chơi chọn ĐỒNG THỜI trong countdown.
- **Thời gian**: 2-3 phút cho mỗi round.
- **Hành động cho phép**:
    1.  **Choose for Self**: Chọn 1 bao lì xì chưa có chủ cho chính mình.
    2.  **Choose for Other**: Chọn 1 bao và gán cho người chơi khác (nếu họ chưa chọn).
- **First-come-first-served**: 
    - Nếu 2 người cùng chọn 1 bao, tx đầu tiên thắng.
    - Tx sau sẽ fail với lỗi "BAO_ALREADY_CHOSEN".
- **Timeout Auto-assign**: 
    - Hết thời gian → Contract tự assign bao còn lại cho người chưa chọn.
- **Fee Payer**: Mọi transaction `choose_bao` đều được backend sponsor gas.

#### B. Giai đoạn Công bố (Reveal Phase)
- Bot wallet (admin) gọi Smart Contract `reveal_bombs()`.
- Contract dùng `aptos_framework::randomness` sinh `elimination_count` vị trí BOM.
- Emit Event `BombsRevealed(bomb_indices: vector<u64>)`.

#### C. Giai đoạn Loại (Elimination)
- Người giữ bao chứa BOM → **LOẠI (ELIMINATED)**. Nhận giải an ủi theo round.
- Người còn lại → **SỐNG (SURVIVOR)**.

#### D. Giai đoạn Bình chọn (Voting Phase)
- **Điều kiện**: Còn > 1 người sống sót.
- **Thời gian**: Countdown 30-60 giây.
- **Các lựa chọn**:
    1.  **STOP**: Muốn dừng game, chia đều tiền còn lại.
    2.  **CONTINUE**: Muốn tiếp tục chơi.
- **Default**: Nếu không vote → mặc định là **CONTINUE**.
- **Kết quả**:
    - Nếu **có ≥ 1 người vote CONTINUE** → Chuyển sang round mới.
    - Nếu **TẤT CẢ vote STOP** → Game kết thúc, chia đều `remaining_pool` cho tất cả survivors.
- **Winner condition**:
    - Nếu còn 1 người → **WINNER** (không cần vote). Nhận phần thưởng lớn.

---

## 4. CƠ CHẾ TRẢ THƯỞNG (ECONOMICS & PAYOUT)

### 4.1. Phân bổ ngân sách (Budget Allocation)
- **Tổng quỹ (Campaign Pool)**: $200 (ví dụ).
- **Sponsored Gas Fund**: ~$15 (Dành để trả gas thay cho user).
- **Prize Pool**: ~$185 (Dành cho phần thưởng game).

### 4.2. Giải an ủi - Percentage-based (BPS)

**BPS = Basis Points. 1 BPS = 0.01% = 1/10000**

| Round bị loại | BPS/người | % | Với $200 pool |
|---------------|-----------|---|---------------|
| R1 | 25 BPS | 0.25% | **$0.50** |
| R2 | 50 BPS | 0.50% | **$1.00** |
| R3 | 75 BPS | 0.75% | **$1.50** |
| R4+ | 100 BPS | 1.00% | **$2.00** |
| **Winner** | Còn lại | ~75-88% | Tùy số người |

### 4.3. Công thức tính thưởng
```
consolation_per_person = prize_pool × round_bps / 10000
total_consolation = sum(all consolations paid)
winner_prize = prize_pool - total_consolation
```

### 4.4. Ví dụ với 21 người, Pool $200

| Round | Loại | $/người | Tổng chi |
|-------|------|---------|----------|
| R1 | 5 | $0.50 | $2.50 |
| R2 | 5 | $1.00 | $5.00 |
| R3 | 5 | $1.50 | $7.50 |
| R4 | 5 | $2.00 | $10.00 |
| **Winner** | 1 | - | **$175.00** |
| **TOTAL** | 21 | - | **$200.00** ✅ |

### 4.5. Ví dụ với 38 người, Pool $200

| Round | Loại | $/người | Tổng chi |
|-------|------|---------|----------|
| R1 | 9 | $0.50 | $4.50 |
| R2 | 9 | $1.00 | $9.00 |
| R3 | 9 | $1.50 | $13.50 |
| R4 | 9 | $2.00 | $18.00 |
| R5 | 1 | $2.00 | $2.00 |
| **Winner** | 1 | - | **$153.00** |
| **TOTAL** | 38 | - | **$200.00** ✅ |

### 4.6. Cơ chế Claim
- Tiền thưởng KHÔNG được chuyển ngay. Hệ thống ghi nhận vào `claimable_balance` trong Contract.
- Người dùng vào trang "My Rewards" và bấm **Claim** để rút tiền.
- Transaction Claim được sponsor bởi Fee Payer (user không tốn gas).

---

## 5. YÊU CẦU KỸ THUẬT (TECHNICAL SPECS)

### 5.1. Tech Stack
- **Frontend**: Next.js 14, TailwindCSS, Aptos Wallet Adapter.
- **Backend**: NestJS (xử lý Fee Payer, Reveal trigger).
- **Database**: PostgreSQL (Lưu user, history) + Redis (Cache).
- **Blockchain**: Aptos Move Contract (Game State, Randomness, Prize Distribution).

### 5.2. Key Entry Functions

```move
// Admin functions
entry fun initialize(admin, prize_pool, r1_bps, r2_bps, r3_bps, r4_bps);
entry fun start_game(admin, round_duration_secs);
entry fun finalize_selection(admin);  // Auto-assign remaining bao
#[randomness]
entry fun reveal_bombs(admin);        // Reveal and eliminate
entry fun finalize_voting(admin);     // Resolve voting and proceed
entry fun end_game(admin);

// User functions (Fee Payer sponsored)
entry fun join_game(user);
entry fun choose_bao(user, bao_index);
entry fun choose_bao_for_other(user, bao_index, target);
entry fun vote(user, choice);         // choice: 0=STOP, 1=CONTINUE
entry fun claim_prizes(user);
```

### 5.3. Fee Payer (Sponsored Transaction)
- User ký transaction `choose_bao` trên Client (không broadcast).
- Client gửi signed tx về Backend.
- Backend (Fee Payer) ký thêm để trả gas và broadcast.
- **Lợi ích**: User chơi như Web2, không cần APT trong ví.

---

## 6. SCOPE MVP (48H)

### Must Have (P0)
- [ ] Login Aptos Wallet.
- [ ] Join Game & Start Game (Admin trigger).
- [ ] UI Game Board hiển thị tất cả bao và trạng thái.
- [ ] Logic Choose Bao đồng thời (First-come-first-served).
- [ ] Logic Auto-assign khi hết thời gian.
- [ ] Logic Reveal với Randomness (fixed elimination count).
- [ ] Logic Elimination & Next Round.
- [ ] Logic Payout (BPS-based, Claim mechanism).
- [ ] Fee Payer integration cho choose_bao và claim.

### Nice to Have (P1)
- [ ] Animation nổ bom hoành tráng.
- [ ] Sound/Music.
- [ ] History Dashboard.
- [ ] Leaderboard.
