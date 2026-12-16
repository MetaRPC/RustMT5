# Getting Started with RustMT5

> Start automating MetaTrader 5 from Rust in minutes — connect, read the account, place a trade.

---

## 🎯 What is RustMT5?

**RustMT5** is a type-safe, async Rust client for **MetaTrader 5** terminals over **gRPC**. No C++ DLL wrappers — direct, typed, reliable programmatic trading.

### Three-layer architecture

| Layer | Type | What it gives you |
|-------|------|-------------------|
| Low | [`MT5Account`](../MT5Account/MT5Account.Master.Overview.md) | Raw gRPC, auto-metadata, typed `…Data` payloads |
| Mid | [`MT5Service`](../MT5Service/MT5Service.Overview.md) | Friendly args (typed enums, `&str`), clean scalar returns |
| High | [`MT5Sugar`](../MT5Sugar/MT5Sugar.Master.Overview.md) | One-liners: balances, prices, order construction, risk sizing |

Build on top with ready [Strategies](../Strategies/Strategies.Master.Overview.md).

---

## 📦 Installation

Add the crate and an async runtime:

```toml
# Cargo.toml
[dependencies]
metarpc-mt5 = { git = "https://github.com/MetaRPC/RustMT5.git" }           # this SDK
tokio = { version = "1", features = ["full"] }
tokio-stream = "0.1"        # only if you consume streams
```

The SDK is async-first and built on [tokio](https://tokio.rs); every API call is `.await`ed.

> **Windows without MSVC?** Build against the GNU toolchain (`x86_64-pc-windows-gnu`) with a MinGW-w64 install on `PATH`. See the project README for the exact toolchain setup.

---

## 🔑 API key & authentication

Connecting to MetaRPC production (`mt5.mrpc.pro:443`) needs an API key:

1. **Sign up** — free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_signup&utm_content=rustmt5_en).
2. **Generate a key** — in the portal at [https://mrpc.pro/my](https://mrpc.pro/my), under **API Keys**.
3. **Provide it** — the SDK reads `MRPC_API_KEY` from the environment (falling back to `"TRIAL"`), and sends it as the `apikey` metadata header on every call.

### Session id is automatic

Two things authenticate each request: your **`apikey`** and a terminal **session `id`**. You don't fetch the id yourself — `connect_*` obtains it from the gateway (`ConnectEx` → `terminalInstanceGuid`), the SDK stores it, and attaches it to every later unary call and stream. Read it any time with `account.id()`.

---

### Check your installation without credentials

Paste this into `src/main.rs` and run `cargo run`. The two sample positions are in memory. No terminal opens and no trade is sent.

```rust
use metarpc_mt5::proto::mt5_term_api::{OpenedOrdersData, PositionInfo};

fn main() {
    let reply = OpenedOrdersData {
        opened_orders: vec![],
        position_infos: vec![PositionInfo::default(), PositionInfo::default()],
    };
    println!("Pending orders: {}", reply.opened_orders.len());
    println!("Open positions: {}", reply.position_infos.len());
}
```

The output shows zero pending orders and two open positions. Counting only `opened_orders` would miss both positions. [Compare MT4 and MT5 replies in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/migration).

## Read a demo balance

Use a dedicated demo account. Set `MT5_LOGIN`, `MT5_PASSWORD`, `MT5_SERVER` and `MRPC_API_KEY` in your environment. Keep secrets out of source control.

**Terminal usage** — Connecting can incur fees. In this Rust SDK, `disconnect(false)` drops the local connection and clears the session ID. Check the hosted terminal in [your panel](https://mrpc.pro/my) and stop it there when finished.

[Build the read-only example](Your_First_Project.md) with the high-level API.

---

## 🧩 Error handling

Every call returns `Result<_, MT5Error>`. A returned `Ok` means the API worked — for **trading** calls, also check the `returned_code` (`10009` = success). See [Return Codes](RETURN_CODES_REFERENCE.md).

```rust
let res = sugar.service().place_order(req).await?;  // transport/gateway errors → MT5Error
if res.returned_code != 10009 {
    eprintln!("trade rejected: {} ({})", res.returned_code, res.returned_code_description);
}
```

---

## 🗺️ Where to go next

1. **[Return Codes](RETURN_CODES_REFERENCE.md)** — interpret trade results.
2. **[ENUMs Usage](ENUMS_USAGE_REFERENCE.md)** — pass property/type enums correctly.
3. **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** — live ticks, trades, position P/L.
4. **[MT5Account](../MT5Account/MT5Account.Master.Overview.md)** · **[MT5Service](../MT5Service/MT5Service.Overview.md)** · **[MT5Sugar](../MT5Sugar/MT5Sugar.Master.Overview.md)** — the API by layer.
5. **[Strategies](../Strategies/Strategies.Master.Overview.md)** — ready orchestrators and presets.
