# Rust Polymarket Crypto Maker Bot — Design Spec

**Date:** 2026-03-18
**Status:** Draft
**Project:** New standalone Rust project (not a port of the Python bot)

---

## 1. Goal

Build an autonomous Rust bot that trades 15-minute BTC/ETH/SOL up/down
markets on Polymarket. Detects price direction via OKX WebSocket, confirms
with Allium smart money signals, and places GTC maker limit orders on the
likely winning side. Supports paper trading against real orderbook data.

---

## 2. Non-Goals

- Telegram integration (Phase 3, not this spec)
- MCP server for Claude Code supervision (Phase 2, not this spec)
- Weather bracket strategy (separate project)
- Narrative arbitrage (separate project)
- Multi-exchange price feeds (OKX only)
- OKX onchainos-skills in the core trading loop (agent-layer concern)

---

## 3. Architecture

```
polymarket-maker/
  src/
    main.rs              # Entry point, CLI args, runtime setup
    config.rs            # TOML config loading + env var overlay
    engine.rs            # Top-level trading loop orchestrator
    feeds/
      mod.rs
      okx.rs             # OKX WebSocket price feed
      allium.rs          # Allium smart money HTTP client
      polymarket_ws.rs   # Polymarket orderbook WebSocket (paper trading)
    markets/
      mod.rs
      discovery.rs       # Gamma API — find active 15-min up/down markets
      window.rs          # 15-min window state machine
    trading/
      mod.rs
      direction.rs       # Price direction detection + confidence scoring
      order.rs           # Order placement, cancellation, fill checking
      paper.rs           # Paper trading — orderbook observation engine
      signing.rs         # Polymarket CLOB order signing (EIP-712)
    risk/
      mod.rs
      bankroll.rs        # Budget, loss limits, cooldowns, circuit breaker
      sizing.rs          # Kelly criterion position sizing
    state/
      mod.rs
      journal.rs         # Trade journal (append-only structured log)
      persistence.rs     # Bankroll + window state checkpoint to disk
    tui/
      mod.rs
      dashboard.rs       # ratatui live terminal UI
  config.example.toml    # Example configuration
  Cargo.toml
  tests/
    direction_tests.rs
    bankroll_tests.rs
    sizing_tests.rs
    window_tests.rs
    paper_tests.rs
```

### Component diagram

```
                        +-----------+
                        |    TUI    |
                        | (ratatui) |
                        +-----+-----+
                              |
                              | reads state
                              v
+------------------------------------------------------------+
|                      Engine (tokio)                         |
|                                                            |
|  +---------------+  +---------------+  +-----------------+ |
|  | Window Tracker|  |   Direction   |  |  Order Manager  | |
|  | (per coin)    |->|   Detector    |->|  (real/paper)   | |
|  +-------+-------+  +-------+-------+  +--------+--------+ |
|          |                   |                    |          |
|          |   +---------------+-------+           |          |
|          |   |                       |           |          |
|          v   v                       v           v          |
|  +-------+---+--+  +------------+  ++-----------+-------+  |
|  | OKX WS Feed  |  |  Allium    |  | Polymarket CLOB    |  |
|  | (prices)     |  |  (signals) |  | (orders + resolve) |  |
|  +--------------+  +------------+  +--------------------+  |
|                                                            |
|  +---------------+  +---------------+  +-----------------+ |
|  |   Bankroll    |  | Trade Journal |  |    Config       | |
|  |   Manager     |  | (append-only) |  |    (TOML)      | |
|  +---------------+  +---------------+  +-----------------+ |
+------------------------------------------------------------+
```

---

## 4. Data Flow

### 4.1 Core Trading Loop (per coin, per 15-min window)

```
1. Window opens
   - Record OKX price as window_start_price
   - State: Waiting

2. Entry time reached (configurable, default T-120s)
   - NOTE: entry_seconds_before_close is the key tuning parameter.
     T-120s (2 min) balances fill time vs. signal reliability.
     T-480s (8 min) gives more fill time but weaker signal.
     Validate during paper trading before going live.
   - Read current OKX price
   - Compute pct_move = (current - start) / start * 100
   - If |pct_move| < min_move_pct → State: Skipped (ambiguous)
   - Else → direction = up/down, confidence = |pct_move|

3. Allium confirmation
   - Query Allium smart money signal for this coin + window
   - Returns signal with strength (0.0-1.0) indicating conviction
   - If contradicts direction → State: Skipped (smart money disagree)
   - If confirms → boost confidence by signal strength (e.g. * (1.0 + 0.3 * strength))
   - If unavailable → proceed on price alone (degraded)

4. Risk checks
   - Bankroll: sufficient funds?
   - Daily loss limit: not exceeded?
   - Loss streak: not in cooldown?
   - Quiet hours: not in quiet window?
   - If any fail → State: Skipped (risk)

5. Order placement
   - Discover active market via Gamma API
   - Calculate bid_price from confidence (linear $0.88-$0.95)
   - Calculate size via Kelly criterion
   - Real mode: POST GTC maker order to Polymarket CLOB
   - Paper mode: record simulated order, start watching orderbook
   - State: OrderPlaced

6. Window closes (T-0)
   - Real mode: check if order was filled via CLOB API
   - Paper mode: check if any trades crossed our bid price
   - If not filled → cancel (real) or discard (paper), refund bankroll
   - If filled → State: AwaitingResolution

7. Resolution (T+60s to T+300s after close)
   - Query token price from Polymarket
   - If token >= 0.90 → WIN (resolved in our favor)
   - If token <= 0.10 → LOSS (resolved against us)
   - If neither after 5 min → query market resolution endpoint directly
   - If still ambiguous → State: ManualReview (flag in journal, refund bankroll)
   - Record result in trade journal, update bankroll
   - State: Resolved | ManualReview
```

### 4.2 Window State Machine

```
              +---------+
              | Waiting |  (window just started)
              +----+----+
                   |
                   | entry time reached
                   v
            +------+-------+
            | Evaluating   |  (direction + allium + risk checks)
            +------+-------+
                   |
          +--------+--------+
          |                 |
          v                 v
    +-----+------+   +-----+-----+
    | Skipped    |   | Ordering  |
    | (reason)   |   +-----+-----+
    +------------+         |
                           v
                   +-------+--------+
                   | OrderPlaced    |
                   | (order_id,     |
                   |  bid, size)    |
                   +-------+--------+
                           |
                  +--------+--------+
                  |                 |
                  v                 v
           +------+------+  +------+------+
           | Unfilled    |  | Filled      |
           | (cancelled) |  +------+------+
           +-------------+         |
                                   v
                          +--------+--------+
                          | AwaitResolution |
                          +--------+--------+
                                   |
                          +--------+--------+
                          |        |        |
                          v        v        v
                    +-----+--+ +--+---+ +--+----------+
                    |  Win   | | Loss | | ManualReview |
                    +--------+ +------+ +--------------+
```

Each state carries its data. No boolean flags.

---

## 5. Components

### 5.1 OKX WebSocket Feed (`feeds/okx.rs`)

Connects to `wss://ws.okx.com:8443/ws/v5/public`.

Subscribes to the `tickers` channel for instrument IDs:
- `BTC-USDT`
- `ETH-USDT`
- `SOL-USDT`

**Subscription message:**
```json
{
  "op": "subscribe",
  "args": [
    {"channel": "tickers", "instId": "BTC-USDT"},
    {"channel": "tickers", "instId": "ETH-USDT"},
    {"channel": "tickers", "instId": "SOL-USDT"}
  ]
}
```

**Responsibilities:**
- Parse ticker updates, extract `last` price
- Store latest price per coin in a shared `Arc<RwLock<HashMap<Coin, PriceTick>>>`
- Record window-start price when a new 15-min window begins
- Ping/pong heartbeat every 20s
- Auto-reconnect with exponential backoff (1s, 2s, 4s, 8s, max 30s)
- Staleness detection: if no tick received for a coin in 5s, mark feed unhealthy
- Expose health status to the engine and TUI

**`PriceTick` struct:**
```rust
struct PriceTick {
    price: f64,
    timestamp: Instant,
    instrument: Coin,
}
```

### 5.2 Allium Client (`feeds/allium.rs`)

HTTP client querying Allium's on-chain data API.

**Responsibilities:**
- Query smart money flow for a given coin and time window
- Return a signal: `Confirms(side)`, `Contradicts(side)`, `NoData`
- Timeout: 3s max. If Allium is slow or down, return `NoData` (degraded mode)
- Cache signals per window to avoid redundant queries
- Rate limiting: respect Allium's API limits

**`AlliumSignal` enum:**
```rust
enum AlliumSignal {
    Confirms { side: Direction, strength: f64, record: AlliumRecord },
    Contradicts { side: Direction, strength: f64, record: AlliumRecord },
    NoData,
}

/// Raw Allium metrics — structured for journal queries
struct AlliumRecord {
    flow_imbalance: f64,       // Net buy vs sell flow (-1.0 to 1.0)
    smart_wallet_count: u32,   // Number of smart money wallets active
    smart_wallet_win_rate: f64, // Avg win rate of active wallets
    volume_usd: f64,           // Total smart money volume this window
}
```

### 5.3 Polymarket CLOB Client (`trading/signing.rs`, `trading/order.rs`)

Handles authentication, order signing, placement, and resolution queries.

**Authentication:**
- Load private key + wallet address from environment variables
- Derive API credentials via `create_or_derive_api_creds`
- EIP-712 typed data signing for order placement

**Order operations:**
- `place_order(token_id, price, size) -> Result<OrderId>`
- `cancel_order(order_id) -> Result<()>`
- `get_open_orders() -> Result<Vec<Order>>`
- `get_token_price(token_id) -> Result<f64>`

**Market discovery (`markets/discovery.rs`):**
- Query Gamma API for active 15-min crypto up/down events
- Extract token IDs for UP and DOWN outcomes
- Cache market info per window (markets don't change mid-window)

### 5.4 Paper Trading Engine (`trading/paper.rs`)

Simulates order fills against real Polymarket orderbook data.

**How it works:**
1. When the engine would place a real order, paper mode records the
   simulated order: `(coin, direction, bid_price, size, timestamp)`
2. Connects to Polymarket's public WebSocket for the relevant token
3. Watches the trade tape (not quote book) for the remainder of the window
4. Fill detection: we are a passive buyer (maker bid). A fill occurs when a
   seller crosses down to our price — i.e., a trade executes at a price <= our
   bid_price on the trade tape. This means someone sold at or below what we
   were willing to pay.
5. After window close, checks resolution the same way as real mode

**`PaperOrder` struct:**
```rust
struct PaperOrder {
    coin: Coin,
    direction: Direction,
    token_id: String,
    bid_price: f64,
    size: f64,
    cost: f64,
    placed_at: DateTime<Utc>,
    window_end: DateTime<Utc>,
    fill_status: PaperFillStatus,
}

enum PaperFillStatus {
    Watching,           // Still monitoring orderbook
    Filled(DateTime<Utc>),  // Trade crossed our price
    Unfilled,           // Window closed, no fill
}
```

**Polymarket orderbook WebSocket (`feeds/polymarket_ws.rs`):**
- Connects to Polymarket's public WS for trade/orderbook data
- Only active during paper trading mode
- Feeds trade events to the paper engine for fill simulation

### 5.5 Direction Detector (`trading/direction.rs`)

Pure function, no side effects. Easy to test.

```rust
struct DirectionResult {
    direction: Direction,  // Up or Down
    confidence: f64,       // Absolute % move (e.g., 0.25)
    start_price: f64,
    current_price: f64,
}

enum Direction {
    Up,
    Down,
}

fn detect_direction(
    start_price: f64,
    current_price: f64,
    min_move_pct: f64,
) -> Option<DirectionResult> {
    // Returns None if move < min_move_pct (ambiguous)
}

fn calculate_bid_price(
    confidence: f64,
    min_move_pct: f64,    // From config — interpolation floor
    confidence_ceiling: f64, // From config — interpolation ceiling (default 0.5%)
    bid_low: f64,
    bid_high: f64,
) -> f64 {
    // Linear interpolation: min_move_pct → bid_low, confidence_ceiling → bid_high
    // t = (confidence - min_move_pct) / (confidence_ceiling - min_move_pct)
    // Clamped to [bid_low, bid_high]
}
```

### 5.6 Bankroll Manager (`risk/bankroll.rs`)

Tracks financial state. Persisted to disk on every mutation.

```rust
struct Bankroll {
    starting_balance: f64,
    balance: f64,
    wins: u32,
    losses: u32,
    loss_streak: u32,
    daily_losses: f64,
    daily_date: NaiveDate,     // Reset counters on new day
    paused_until: Option<DateTime<Utc>>,  // Wall clock, not Instant — must survive restart
    pending_orders: Vec<PendingOrder>,
}

impl Bankroll {
    fn can_trade(&self, config: &RiskConfig) -> Result<(), SkipReason>;
    fn record_win(&mut self, cost: f64, payout: f64);
    fn record_loss(&mut self, cost: f64);
    fn reserve(&mut self, cost: f64);  // Deduct when order placed
    fn release(&mut self, cost: f64);  // Refund when order unfilled
}
```

**`SkipReason` enum (no silent skips):**
```rust
enum SkipReason {
    InsufficientBalance { available: f64, needed: f64 },
    DailyLossLimitHit { losses: f64, limit: f64 },
    LossStreakCooldown { remaining: Duration },
    QuietHours { until: DateTime<Utc> },
    FeedUnhealthy { coin: Coin },
}
```

### 5.7 Position Sizing (`risk/sizing.rs`)

```rust
fn kelly_size(
    win_probability: f64,   // See win probability source below
    bid_price: f64,         // What we pay per share
    payout: f64,            // $1.00 per share on win
    fraction: f64,          // Kelly fraction (default 0.10)
    bankroll: f64,          // Current balance
    min_bet: f64,
    max_bet: f64,
) -> f64 {
    // Half-Kelly or quarter-Kelly to be conservative
    // Clamped to [min_bet, max_bet]
}

/// Win probability source:
/// - Cold start (<20 trades): use config prior (default 0.80)
/// - Warm (>=20 trades): rolling historical win rate per coin
/// - Computed by Bankroll::win_rate_for(coin) which returns
///   the prior if insufficient data
fn win_probability(bankroll: &Bankroll, coin: Coin, config: &RiskConfig) -> f64;
```

### 5.8 Trade Journal (`state/journal.rs`)

Append-only structured log. One JSON line per event.

```rust
struct TradeRecord {
    id: Uuid,
    timestamp: DateTime<Utc>,
    coin: Coin,
    window_start: DateTime<Utc>,
    window_end: DateTime<Utc>,
    direction: Direction,
    start_price: f64,
    entry_price: f64,       // OKX price at decision time
    bid_price: f64,
    size: f64,
    cost: f64,
    allium_signal: Option<AlliumRecord>,  // Structured Allium metrics (None if unavailable)
    confidence_pct: f64,
    mode: TradingMode,      // Real or Paper
    outcome: TradeOutcome,
}

enum TradeOutcome {
    Win { payout: f64 },
    Loss,
    Unfilled,
    Skipped { reason: SkipReason },
    ManualReview { reason: String },  // Resolution unclear — needs human inspection
}
```

### 5.9 State Persistence (`state/persistence.rs`)

- Bankroll state serialized to `data/bankroll.json` on every mutation
- On startup, load previous state if exists
- Trade journal is append-only: `data/trades.jsonl`
- Window state is ephemeral (not persisted — windows are 15 min)

### 5.10 TUI Dashboard (`tui/dashboard.rs`)

Live terminal UI using `ratatui` + `crossterm`.

**Layout:**
```
+--------------------------------------------------+
|  Polymarket Maker v1.0        Mode: PAPER         |
|  Bankroll: $47.20  P&L: +$7.20  W/L: 12/3 (80%) |
+--------------------------------------------------+
|  BTC  | Monitoring | $67,432 → $67,512 (+0.12%)  |
|  ETH  | OrderPlaced| UP @ $0.91 | 5.4 shares     |
|  SOL  | Skipped    | Ambiguous (0.04% move)       |
+--------------------------------------------------+
|  Recent Trades                                    |
|  14:15 BTC UP   WIN  +$0.45  (filled @ $0.91)    |
|  14:00 ETH DOWN LOSS -$3.00  (filled @ $0.88)    |
|  13:45 SOL ---  SKIP  ambiguous                   |
|  13:30 BTC UP   WIN  +$0.60  (filled @ $0.92)    |
+--------------------------------------------------+
|  Feeds: OKX [OK] Allium [OK] CLOB [OK]           |
+--------------------------------------------------+
```

Refreshes every 100ms. No user input needed (read-only display).

---

## 6. Configuration

### 6.1 `config.toml`

```toml
[trading]
coins = ["BTC", "ETH", "SOL"]
entry_seconds_before_close = 120  # 2 min default; tune during paper trading
min_move_pct = 0.10

[trading.bid]
low = 0.88
high = 0.95
confidence_ceiling_pct = 0.50  # Interpolation ceiling for bid pricing

[bankroll]
starting_balance = 50.0
bet_size = 3.0
max_bet = 5.0
daily_loss_limit = 25.0
loss_streak_limit = 3
loss_cooldown_seconds = 3600
kelly_fraction = 0.10
win_rate_prior = 0.80       # Assumed win rate for first 20 trades (cold start)
win_rate_min_samples = 20   # Switch to historical rate after this many trades

[quiet_hours]
start_utc = 0
end_utc = 7

[feeds.okx]
ws_url = "wss://ws.okx.com:8443/ws/v5/public"
staleness_timeout_ms = 5000
reconnect_max_backoff_ms = 30000

[feeds.allium]
timeout_ms = 3000

[paper]
enabled = false
```

### 6.2 Environment Variables (secrets only)

```bash
POLYMARKET_PRIVATE_KEY=...
POLYMARKET_WALLET_ADDRESS=...
POLYMARKET_SIGNATURE_TYPE=1
ALLIUM_API_KEY=...
```

Config file for tunable parameters. Env vars for secrets. No mixing.

---

## 7. CLI Interface

```
polymarket-maker [OPTIONS]

Options:
  --config <PATH>     Config file path [default: config.toml]
  --paper             Enable paper trading (overrides config)
  --live              Enable live trading (overrides config)
  --data-dir <PATH>   Data directory [default: data/]
  -v, --verbose       Increase log verbosity
  -h, --help          Print help
  -V, --version       Print version
```

Examples:
```bash
# Paper trading (default for safety)
polymarket-maker --paper

# Live trading
polymarket-maker --live

# Custom config
polymarket-maker --config prod.toml --live
```

Default mode is `--paper` to prevent accidental live trading.

---

## 8. Error Handling

### 8.1 Feed failures

| Failure | Behavior |
|---------|----------|
| OKX WS disconnects | Auto-reconnect with backoff. Skip windows during reconnect. |
| OKX tick stale (>5s) | Mark feed unhealthy. Skip entry for affected coin. Alert in TUI. |
| Allium timeout/error | Degrade to price-only mode. Log warning. |
| Polymarket CLOB error | Retry once. If still fails, skip window. Log error. |
| Gamma API unavailable | Use cached market data if <15min old. Else skip. |

### 8.2 Order failures

| Failure | Behavior |
|---------|----------|
| Order rejected | Log rejection reason. Release bankroll reserve. |
| Cancel fails | Retry once. Log if still fails (order may have filled). |
| Fill check fails | Retry with backoff. After 3 failures, assume unfilled, release reserve. Flag as `ManualReview` in journal — the order may have filled silently. |
| Resolution unclear after 5 min | Query market resolution endpoint directly. If still unclear, record as `ManualReview` in journal, refund bankroll reserve. |

### 8.3 Concurrency model

The engine runs one tokio task per coin. All three coins evaluate
independently and may trigger orders in the same 15-min window.

**Bankroll is the shared resource.** To prevent overdraw when BTC and ETH
both trigger simultaneously:
- Bankroll is wrapped in `Arc<tokio::sync::Mutex<Bankroll>>`
- `can_trade()` + `reserve()` execute as a single atomic operation under
  the lock. The lock is held only for the balance check + deduction
  (microseconds), never across network calls.
- No per-window total exposure cap (the daily loss limit serves this role).
  If all three coins trigger and fill in one window, worst case is 3 * max_bet.

### 8.4 SOL inclusion note

SOL is included in the default config but showed a 53% win rate in the
reference Python bot. During paper trading, track per-coin win rates
separately. If SOL drops below 60% after 50 trades, remove it from the
config. The `win_probability` function already computes per-coin rates.

### 8.5 No silent failures

Every error path produces a structured log event via `tracing`. Every
skip produces a `SkipReason` recorded in the trade journal. The TUI
shows feed health status at all times.

---

## 9. Testing Strategy

### 9.1 Unit tests (pure logic)

- `direction_tests.rs` — direction detection at various % moves,
  edge cases (exactly at threshold, negative prices, zero start price)
- `sizing_tests.rs` — Kelly sizing at various win rates, bid prices,
  bankroll levels. Verify clamping to min/max.
- `bankroll_tests.rs` — win/loss recording, loss streak counting,
  cooldown timing, daily reset, balance accounting.
- `window_tests.rs` — state machine transitions, invalid transitions
  rejected, all terminal states reachable.

### 9.2 Integration tests

- `paper_tests.rs` — feed simulated trade events into paper engine,
  verify fill detection at exact bid price, above, below.
- Config loading — valid TOML parses, invalid TOML errors clearly,
  env var overlay works.

### 9.3 Property-based tests (proptest)

- `detect_direction(start, current, threshold)` — for any prices where
  `|move| >= threshold`, direction is always returned. For `|move| < threshold`,
  always returns None.
- `calculate_bid_price(confidence, low, high)` — output is always in
  `[low, high]` for any non-negative confidence.
- `kelly_size(...)` — output is always in `[min_bet, max_bet]` for any
  valid inputs.

---

## 10. Phased Delivery

### Phase 1: Core bot (this spec)
- OKX WebSocket feed
- Direction detection + Allium confirmation
- Polymarket order placement (real + paper)
- Bankroll management
- Trade journal
- TUI dashboard
- Tests

### Phase 2: MCP server
- Expose bot state as MCP tools
- `get_status`, `get_trades`, `pause`, `resume`, `adjust_config`
- Claude Code can supervise the running bot

### Phase 3: Telegram
- Trade alerts (win/loss/skip)
- Daily P&L summary
- Commands: pause, resume, adjust params
- Thin layer on top of Phase 2's state API
