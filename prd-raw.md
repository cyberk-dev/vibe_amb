PRODUCT REQUIREMENTS DOCUMENT (PRD)
Dự án: Lì Xì Battle Royale (Tên mã: Lucky Survivor) Phiên bản: 1.0 (MVP Hackathon 48h) Ngày lập: 16/01/2026 Người yêu cầu: Product Lead Phạm vi: Core Gameplay + Wallet Integration

1. TỔNG QUAN SẢN PHẨM (PRODUCT OVERVIEW)
Concept: Đấu trường sinh tồn 4 người chơi. Người chơi đặt cược (APT), trải qua các vòng chọn bao lì xì may rủi và bỏ phiếu tâm lý để tìm ra người thắng cuộc.
USP (Điểm nhấn):
Blind Risk: Biết rõ tỷ lệ rủi ro (số lượng Bom) nhưng không biết vị trí.
Prisoner's Dilemma: Cơ chế bỏ phiếu "Dừng lại chia tiền" hay "Đi tiếp để độc chiếm" tạo ra xung đột tâm lý (Social Engineering).
Mục tiêu: Hoàn thiện luồng game chính trong 48h, loại bỏ mọi tính năng rườm rà (Shop, Chat, Profile).
2. LUỒNG NGƯỜI DÙNG (USER FLOW)
Kết nối (Connect): Người chơi login bằng ví (Petra/Martian).
Sảnh chờ (Lobby):
Nhấn "Play Now".
Ký Transaction nạp tiền cược vào ví Escrow của hệ thống.
Hệ thống ghép cặp (Matchmaking) đủ 4 người.
Trong Game (In-Game Loop):
Start Round: Random vị trí Bom/Tiền.
Phase 1 (Action): Chọn bao (Giữ/Gí/Bỏ qua).
Phase 2 (Reveal): Mở bao -> Loại người trúng Bom.
Phase 3 (Vote): Người sống sót vote đi tiếp hay dừng lại.
Lặp lại cho đến khi tìm ra người thắng hoặc thỏa thuận dừng lại.
Kết thúc (End Game):
Server gọi Smart Contract trả thưởng.
Người chơi quay về Lobby.
3. CƠ CHẾ TRÒ CHƠI (GAME MECHANICS)
3.1. Thiết lập bàn chơi (Setup)
Số lượng: 4 Người/Phòng.
Tài nguyên (Deck): Reset mỗi vòng dựa trên số người sống sót.
Quy tắc: Luôn có 01 Bao BOM (Chết ngay) và (N-1) Bao TIỀN (Sống).
Ví dụ: Còn 3 người chơi -> Hệ thống rải 3 bao (1 Bom, 2 Tiền).
3.2. Diễn biến một vòng chơi (Round Logic)
Giai đoạn 1: Hành động (Action Phase) - 15 giây Người chơi bắt buộc chọn 1 trong 3 hành động:
Ôm (Pick Self): Chọn 1 bao và giữ cho mình.
Gí (Attack): Chọn 1 bao và ép người khác nhận (Target không được từ chối).
Bỏ qua (Skip): Không chọn gì, chờ hệ thống xếp đặt.
Giai đoạn 2: Tự động phân phối (Auto-Resolve) Sau khi hết giờ, hệ thống xử lý những người chưa có bao (do chọn Skip hoặc chưa kịp chọn):
Nếu số bao còn lại > 1: Random ngẫu nhiên cho những người chưa có.
Nếu số bao còn lại = 1: Tự động gán cho người duy nhất chưa có.
Giai đoạn 3: Công bố (Reveal Phase)
Mở tất cả bao đồng loạt.
Trúng BOM: Loại khỏi game (Eliminated).
Trúng TIỀN: Được quyền tham gia giai đoạn Vote.
Giai đoạn 4: Phán quyết (Voting Phase) - Cốt lõi tâm lý
Điều kiện: Chỉ kích hoạt khi còn ≥ 2 người sống sót.
Người chơi có 10 giây để chọn:
Option A - Dừng lại (Split): Chia đều tiền thưởng hiện tại và kết thúc game.
Option B - Chiến tiếp (Continue): Muốn loại đối thủ để ăn trọn.
Quy tắc đồng thuận:
Game chỉ dừng lại khi 100% người chơi chọn Dừng lại.
Nếu có bất kỳ ai chọn Chiến tiếp: Game buộc phải sang vòng sau (Những người chọn Dừng lại sẽ biết ai là kẻ "tham lam" muốn giết mình -> tạo drama).
4. YÊU CẦU KỸ THUẬT & GIAO DIỆN
4.1. Backend (Off-chain Logic)
Xử lý Game Logic Real-time (WebSocket).
Đảm bảo tính ngẫu nhiên (RNG) của vị trí Bom được xử lý tại Server, không lộ dưới Client.
API xử lý Vote cần bảo mật danh tính người vote cho đến khi công bố kết quả.
4.2. Frontend (UI/UX)
Phong cách: Tết, vui vẻ nhưng hồi hộp (nhạc nền nhanh dần).
Hiển thị:
Nút "Nhận" (Xanh) - Nút "Gí" (Đỏ) - Nút "Bỏ qua" (Xám).
Màn hình Vote: Hiển thị rõ tỷ lệ vote và highlight người chọn "Chiến tiếp" (nếu design quyết định công khai danh tính).
Hiệu ứng: Rung lắc mạnh khi mở bao.
4.3. Blockchain (Minimal Integration)
Contract: 01 Escrow Contract đơn giản (Giữ tiền & Chia tiền).
Trigger: Backend là đơn vị duy nhất có quyền gọi hàm payout để tránh hack client.

===========

TECHNICAL SPECIFICATION & FEATURE SCOPE
Project: Lì Xì Battle Royale (Lucky Survivor)
Stack: Next.js 14+ (FE), NestJS (BE), Socket.IO, Aptos SDK (giả định dùng APT).
1. FEATURE SCOPE (PHẠM VI TÍNH NĂNG - MVP)
Để kịp deadline 48h, chúng ta chia tính năng thành P0 (Bắt buộc) và P1 (Nếu còn thời gian).
Phân hệ
Tính năng
Priority
Mô tả kỹ thuật
Auth
Connect Wallet
P0
Dùng Aptos Wallet Adapter. Chỉ lấy Address làm UserID.
Payment
Deposit (Cược)
P0
Client gọi Smart Contract chuyển APT vào ví Admin/Escrow. BE verify transaction hash.
Lobby
Matchmaking
P0
Hàng đợi đơn giản (Queue). Đủ 4 người -> Tạo Room ID -> Emit sự kiện Start.
Game Core
Sync State
P0
BE gửi toàn bộ trạng thái bàn chơi (Vị trí người chơi, số bao còn lại) qua Socket 5 lần/giây.


Timer System
P0
Server đếm ngược (15s Action, 10s Vote). Hết giờ tự trigger sự kiện.


Pick & Attack
P0
Xử lý logic chọn bao, gí bao. Validate điều kiện (đã chọn chưa, bao còn không).


Reveal & Die
P0
Logic RNG (Random) vị trí Bom. Tính toán ai sống/chết.


Voting
P0
Logic bỏ phiếu đồng thuận. Nếu 1 người chọn "Tiếp" -> Next Round.
Payment
Payout (Trả thưởng)
P0
BE dùng Admin Private Key ký transaction chuyển tiền cho Winner/Split.
UX
Animation
P1
Hiệu ứng nổ, bay tiền, Toast notification.
System
Reconnect
P1
Nếu user F5, BE nhận diện qua Socket ID/Wallet Address để restore state.


2. SYSTEM ARCHITECTURE (KIẾN TRÚC HỆ THỐNG)
Do thời gian gấp, ta sẽ bỏ qua Database (Postgres/Mongo) cho logic game. Sử dụng In-Memory State (biến cục bộ trên RAM Server) để lưu trạng thái phòng chơi.
Lưu ý: Nếu server khởi động lại sẽ mất dữ liệu (chấp nhận được trong Hackathon).
2.1. Client-Side (Next.js)
Structure:
app/game/[id]/page.tsx: Game Canvas chính.
hooks/useSocket.ts: Wrapper cho Socket.io-client, xử lý connect/disconnect.
stores/gameStore.ts (Zustand): Lưu Global State (Players, Cards, Timer, MyStatus) để render UI.
Logic: Client không chứa logic game (không random, không check thắng thua). Client chỉ: Emit Action và Listen State Update.
2.2. Server-Side (NestJS)
Modules:
GatewayModule: Quản lý kết nối Socket (@WebSocketGateway).
GameManagerService: "Bộ não" trung tâm. Chứa 1 Map<RoomID, RoomState>.
BlockchainService: Wrapper dùng Aptos SDK để check transaction nạp và thực hiện trả thưởng.

3. DATA STRUCTURES (CẤU TRÚC DỮ LIỆU)
Đây là phần quan trọng nhất để FE và BE hiểu nhau.
3.1. Room State (In-Memory Object)
TypeScript
interface RoomState {
  roomId: string;
  status: 'WAITING' | 'PLAYING' | 'VOTING' | 'ENDED';
  round: number; // 1, 2, 3
  potAmount: number; // Tổng tiền trong hũ
  
  // Timer server-side
  phase: 'ACTION' | 'REVEAL' | 'VOTE';
  phaseEndTime: number; // Timestamp kết thúc phase

  players: {
    [walletAddress: string]: {
      id: string;
      status: 'ALIVE' | 'DEAD' | 'DISCONNECTED';
      selectedCardId: string | null; // Bao đang giữ
      targetedBy: string | null; // Ai đang gí mình
      vote: 'STOP' | 'CONTINUE' | null;
    }
  };

  cards: {
    [cardId: string]: {
      id: string;
      status: 'AVAILABLE' | 'HELD' | 'OPENED';
      holderId: string | null; // Ai đang giữ
      isBomb: boolean; // TRUE = Bom (Client không được biết giá trị này cho đến khi Reveal)
    }
  }[];
}


4. API & WEBSOCKET CONTRACT (GIAO THỨC GIAO TIẾP)
4.1. HTTP API (REST)
POST /api/game/join:
Body: { txHash, walletAddress }
Logic: Verify tiền nạp -> Thêm vào Queue -> Trả về success.
4.2. WebSocket Events
Quy ước: C_ là Client gửi, S_ là Server gửi.
A. Khởi tạo & Đồng bộ
S_GAME_START: Báo client chuyển từ Lobby -> Game Screen. Payload: { roomId, players[] }.
S_SYNC_STATE: Server gửi 1s/lần hoặc khi có thay đổi lớn. Client nhận cục này đè vào Store để update UI. Quan trọng: Ẩn thông tin isBomb trong danh sách cards.
B. Gameplay (Action Phase)
C_PICK_CARD: { cardId } -> User tự chọn bao.
C_ATTACK_PLAYER: { cardId, targetPlayerId } -> Gí bao cho người khác.
C_SKIP_TURN: {} -> Bỏ lượt.
S_ACTION_RESULT: { success: boolean, message: "Bao này có người chọn rồi" }.
C. Kết quả & Vote
S_ROUND_RESULT: Gửi khi hết giờ Action. Payload chứa isBomb thật sự của các bao. Client chạy animation nổ.
S_START_VOTE: Chuyển UI sang màn hình Vote.
C_VOTE: { decision: 'STOP' | 'CONTINUE' }.
S_VOTE_RESULT: { votes: { userId: decision }, nextAction: 'END_GAME' | 'NEXT_ROUND' }.

5. LỘ TRÌNH TRIỂN KHAI (IMPLEMENTATION PLAN)
Giai đoạn 1: Khung sườn (Giờ 0 - 6)
BE: Setup NestJS, Gateway WebSocket, tạo Class GameManager với các hàm mock.
FE: Setup Next.js, cài Aptos Wallet Adapter, dựng UI tĩnh (Lobby, Game Board, Card Component).
Giai đoạn 2: Core Loop - Logic chạy bằng cơm (Giờ 6 - 20)
BE: Code logic JoinQueue, CreateRoom.
BE: Code logic Timer đếm ngược và tự chuyển Phase.
FE: Ghép socket, hiển thị được State từ Server gửi về (vị trí bao, thời gian đếm ngược).
Giai đoạn 3: Gameplay Interaction (Giờ 20 - 36)
BE: Xử lý logic Pick, Attack, Auto-Resolve (random cho người không chọn).
BE: Xử lý logic Reveal (tính toán ai chết).
FE: Bắt sự kiện click bao, gửi packet lên server. Hiển thị ai chết, ai sống.
Giai đoạn 4: Voting & Blockchain & Polish (Giờ 36 - 48)
BE: Code logic Vote đồng thuận.
BE: Tích hợp gọi Smart Contract để trả tiền.
FE: UI màn hình Vote, hiệu ứng nổ, Toast thông báo chiến thắng. Test và fix bug.

LƯU Ý KỸ THUẬT QUAN TRỌNG (TECH NOTES)
Race Conditions: Khi 2 người cùng chọn 1 bao trong tích tắc.
Giải quyết: NestJS đơn luồng (Node.js event loop) xử lý tuần tự. Request nào đến trước xử lý trước. Trong code: if (card.holderId) return error;
Cheating Prevention:
Tuyệt đối không gửi thông tin isBomb về Client trong S_SYNC_STATE khi chưa đến Phase Reveal. Chỉ gửi isBomb: null hoặc không gửi trường đó.
Clean Code (tương đối):
Dùng State Pattern hoặc đơn giản là switch(phase) case thật rõ ràng trong NestJS để tránh code bị rối rắm (Spaghetti code).

======== 

FEATURE SCOPE (PHẠM VI TÍNH NĂNG)
Dành cho: PM, BA, Designer, QC & All Devs.
Mục tiêu: Xác định chính xác CÁI GÌ (WHAT) cần làm trong 48h.
1. MỨC ĐỘ ƯU TIÊN (PRIORITIES)
P0 (Must Have): Tính năng cốt lõi, không có thì game không chạy được. Phải xong trong 36h đầu.
P1 (Nice to Have): Tính năng bổ trợ trải nghiệm. Chỉ làm khi P0 đã ổn định (12h cuối).
2. CHI TIẾT TÍNH NĂNG (FEATURE LIST)
Phân hệ 1: Authentication & Payment (Web3)
ID
Tính năng
Priority
Mô tả nghiệp vụ
A-01
Connect Wallet
P0
Người dùng kết nối ví Petra/Martian. Hệ thống lấy Wallet Address làm User ID.
A-02
Deposit (Cược)
P0
Người chơi ký xác nhận chuyển x APT vào ví Escrow của hệ thống để được tìm trận.
A-03
Payout (Thưởng)
P0
Hệ thống tự động chuyển thưởng về ví người thắng (hoặc chia đều) khi kết thúc game.

Phân hệ 2: Lobby & Matchmaking
ID
Tính năng
Priority
Mô tả nghiệp vụ
L-01
Tìm trận (Queue)
P0
Người dùng nhấn "Play" -> Vào hàng đợi.
L-02
Ghép phòng
P0
Hệ thống gom đủ 4 người trong hàng đợi -> Tạo phòng mới -> Chuyển sang màn hình Game.
L-03
Reconnect
P1
Nếu user lỡ F5 hoặc rớt mạng, khi vào lại sẽ tự động kết nối lại vào phòng đang chơi.

Phân hệ 3: Core Gameplay (In-Game)
ID
Tính năng
Priority
Mô tả nghiệp vụ
G-01
Đồng bộ trạng thái
P0
Hiển thị đúng số lượng bao, số người còn sống, vị trí người chơi theo thời gian thực.
G-02
Timer (Đếm ngược)
P0
Đồng hồ đếm ngược cho mỗi Phase (15s Hành động, 10s Vote). Hết giờ tự chuyển Phase.
G-03
Hành động: Ôm
P0
Người chơi chọn 1 bao cho chính mình. Bao này chuyển sang trạng thái "Locked".
G-04
Hành động: Gí
P0
Người chơi chọn 1 bao và chỉ định người nhận. Người bị gí bắt buộc nhận bao đó.
G-05
Auto-Resolve
P0
Hết giờ, ai chưa có bao sẽ bị hệ thống random gán bao (hoặc gán bao cuối cùng còn lại).
G-06
Reveal (Mở bát)
P0
Mở tất cả bao. Hiển thị ai dính Bom (Chết), ai dính Tiền (Sống).
G-07
Voting (Bỏ phiếu)
P0
Nếu còn >2 người: Hiện bảng vote "Dừng" hoặc "Tiếp". Xử lý kết quả theo quy tắc đồng thuận.

Phân hệ 4: UI/UX & Feedback
ID
Tính năng
Priority
Mô tả nghiệp vụ
U-01
Visual Feedback
P1
Hiệu ứng nổ khi chết, hiệu ứng tiền bay khi thắng.
U-02
Notifications
P1
Toast thông báo: "Người A đã gí bao cho Người B", "Vòng đàm phán thất bại".
U-03
Sound Effects
P1
Nhạc nền kịch tính, tiếng tick-tock đồng hồ.


======

TECHNICAL SPECIFICATION (ĐẶC TẢ KỸ THUẬT)
Dành cho: Lead Dev, Backend Dev, Frontend Dev. Mục tiêu: Hướng dẫn CÁCH LÀM (HOW) để build hệ thống bằng Next.js & NestJS.
1. KIẾN TRÚC HỆ THỐNG (SYSTEM ARCHITECTURE)
Mô hình: Server-Authoritative (Server cầm trịch)
Client (Frontend): "Dumb Client". Chỉ có nhiệm vụ gửi action của user và render lại UI dựa trên cục State mà Server gửi về. Không chứa logic tính toán thắng thua.
Server (Backend): Lưu trữ toàn bộ trạng thái game trong RAM (In-Memory). Tính toán logic, random, và timer.
Protocol: Sử dụng WebSocket (Socket.IO) để giao tiếp Real-time 2 chiều.
Tech Stack
Frontend: Next.js 14 (App Router), Zustand (State Management), Aptos Wallet Adapter.
Backend: NestJS, Socket.io Gateway.
Blockchain: Aptos TS SDK (dùng để verify transaction và sign transaction payout).
Database: Không dùng DB cho logic game (để tiết kiệm thời gian dev). Dùng biến toàn cục (Global Variable) trên Server.
2. CẤU TRÚC DỮ LIỆU (DATA STRUCTURES)
Room State Object (Lưu trên Server RAM)
Đây là object quan trọng nhất, mọi logic đều xoay quanh việc update object này.
TypeScript
// Interface đại diện cho một phòng chơi
interface RoomState {
  roomId: string;
  // Trạng thái vòng đấu
  status: 'WAITING' | 'PLAYING' | 'VOTING' | 'ENDED';
  roundNumber: number; // 1, 2, 3...
  
  // Timer quản lý thời gian
  currentPhase: 'ACTION' | 'REVEAL' | 'VOTE';
  phaseEndTime: number; // Timestamp (Unix ms) lúc phase kết thúc

  // Danh sách người chơi
  players: {
    [socketId: string]: {
      walletAddress: string;
      status: 'ALIVE' | 'ELIMINATED' | 'DISCONNECTED';
      heldCardId: string | null; // ID bao đang giữ
      voteDecision: 'STOP' | 'CONTINUE' | null; // Quyết định vote
    }
  };

  // Danh sách bao lì xì trên bàn
  cards: {
    id: string;
    isBomb: boolean; // QUAN TRỌNG: Field này KHÔNG BAO GIỜ được gửi về Client ở phase ACTION
    status: 'AVAILABLE' | 'LOCKED' | 'OPENED'; 
    holderId: string | null; // SocketID người đang giữ
  }[];
}

3. GIAO THỨC WEBSOCKET (SOCKET CONTRACT)
A. Client Gửi -> Server Nhận (Events)
JOIN_GAME: { walletAddress, txHash }
Logic: Verify Hash -> Tìm phòng trống hoặc tạo mới -> Join.
ACTION_PICK: { cardId }
Logic: Check card.status == AVAILABLE -> Gán card.holder = sender.
ACTION_ATTACK: { cardId, targetSocketId }
Logic: Check card.status == AVAILABLE -> Gán card.holder = target.
ACTION_SKIP: {}
Logic: Mark user as skipped.
SUBMIT_VOTE: { decision: 'STOP' | 'CONTINUE' }
Logic: Update vote -> Nếu đủ vote thì tính kết quả.
B. Server Gửi -> Client Nhận (Events)
GAME_STARTED: { roomId, players, roundInfo }
Client: Chuyển màn hình từ Lobby vào Game.
SYNC_STATE: { players, cards, phase, timeLeft }
Tần suất: Gửi khi có thay đổi hoặc 500ms/lần.
Lưu ý bảo mật: Trước khi gửi, Server phải xóa field isBomb khỏi danh sách cards (trừ khi đang ở phase REVEAL).
PHASE_CHANGED: { newPhase, duration }
Client: Hiện thông báo chuyển giai đoạn (ví dụ: "Mở Bát!", "Bỏ Phiếu!").
GAME_OVER: { winnerAddress, amountWon }
Client: Hiện màn hình kết quả cuối cùng.
4. LƯU Ý KỸ THUẬT (TECHNICAL NOTES)
Xử lý Race Condition (Tranh chấp)
Vấn đề: 2 người cùng click vào 1 bao lì xì cùng lúc.
Giải pháp: Do NodeJS là đơn luồng (Single Threaded), các request sẽ được xử lý tuần tự.
Request 1 đến: Server check card.status == AVAILABLE -> OK -> Set LOCKED.
Request 2 đến (ngay sau đó): Server check card.status == LOCKED -> Fail -> Gửi lỗi về Client 2.
Xử lý Auto-Resolve (Server-side Timer)
Sử dụng setTimeout hoặc setInterval trong NestJS Service để check phaseEndTime.
Khi hết giờ:
Pause nhận request từ Client.
Lọc danh sách players chưa có heldCardId.
Lọc danh sách cards còn AVAILABLE.
Chạy thuật toán Random để ghép cặp (Assign).
Emit SYNC_STATE mới nhất cho cả phòng.
Bảo mật (Anti-Cheat)
Tuyệt đối không gửi vị trí Bom về Client cho đến giai đoạn Reveal. Hacker có thể inspect WebSocket frame để xem trước kết quả nếu Developer lười lọc dữ liệu.

