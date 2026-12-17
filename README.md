# RustMT5 SDK

> Asynchronous, memory-safe Rust SDK for MetaTrader 5 algorithmic trading automation over gRPC.

[![Docs](https://img.shields.io/badge/docs-RustMT5-blue.svg)](https://metarpc.github.io/RustMT5/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

📄 **Full documentation**: [https://metarpc.github.io/RustMT5/](https://metarpc.github.io/RustMT5/)

**Test a connected demo terminal.** [Read the account summary with Rust over REST](https://mrpc.pro/sdks/rust?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_en&platform=mt5#request). [Preview the Rust REST request](https://livecodes.io/?mode=result&config=https://raw.githubusercontent.com/MetaRPC/MetaRPC/0243b5b48ba2d9336d17efe451fc492f5b6d1d2a/request-lab/livecodes.json&htmlAttrs=data-lab%3D%22mt5--rust%22) without credentials, or run it on your server with your API key and MT5 terminal ID. [Compare broker server latency](https://mrpc.pro/broker-ping?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_en) from Germany and Singapore.

In VS Code, use the [read-only Rust snippet](https://github.com/MetaRPC/MetaRPC/tree/main/editor) `mrpc-mt5` to check a connected demo terminal. It prints only the HTTP status. Without a terminal, use the [MetaTrader documentation MCP server](https://github.com/MetaRPC/MetaRPC/tree/main/docs-mcp#vs-code) to compare `GET /SymbolInfoTick` in MT5 with `GET /Quote` in MT4.

[Check five sample quotes in Rust](https://godbolt.org/clientstate/eyJzZXNzaW9ucyI6W3siaWQiOjEsImxhbmd1YWdlIjoicnVzdCIsInNvdXJjZSI6Ii8vIE1ldGFSUEMgfCBTeW50aGV0aWMgcXVvdGVzIGluIGludGVnZXIgcG9pbnRzLCB0aW1lcyBpbiBtcy4gTm8gYWNjb3VudCBuZWVkZWQuXG5mbiBjaGVjayhiaWQ6IGkzMiwgYXNrOiBpMzIsIGFnZV9tczogaTY0KSAtPiBTdHJpbmcge1xuICAgIGlmIGFnZV9tcyA8IDAgeyByZXR1cm4gXCJmdXR1cmVcIi5pbnRvKCk7IH1cbiAgICBpZiBhZ2VfbXMgPiAyMDAwIHsgcmV0dXJuIFwic3RhbGVcIi5pbnRvKCk7IH1cbiAgICBpZiBhc2sgPCBiaWQgeyByZXR1cm4gXCJjcm9zc2VkXCIuaW50bygpOyB9XG4gICAgZm9ybWF0IShcInNwcmVhZD17fVwiLCBhc2sgLSBiaWQpXG59XG5cbmZuIG1haW4oKSB7XG4gICAgZm9yIChiaWQsIGFzaywgdGltZSkgaW4gW1xuICAgICAgICAoMTA4NDIwLDEwODQzMiw5ODAwKSwgKDEwODQyMCwxMDg0MzIsNzk5OSksXG4gICAgICAgICgxMDg0MzIsMTA4NDIwLDk5MDApLCAoMTA4NDIwLDEwODQzMiwxMDAwMSksXG4gICAgICAgICgxMDg0MjAsMTA4NDIwLDgwMDApLFxuICAgIF0ge1xuICAgICAgICBwcmludGxuIShcInt9XCIsIGNoZWNrKGJpZCwgYXNrLCAxMDAwMCAtIHRpbWUpKTtcbiAgICB9XG59XG4iLCJleGVjdXRvcnMiOlt7ImNvbXBpbGVyIjp7ImlkIjoicjE4NTAiLCJsaWJzIjpbXSwib3B0aW9ucyI6IiJ9LCJzdGRpbiI6IiIsImFyZ3VtZW50cyI6IiJ9XX1dfQ==) in Compiler Explorer. See how a stale MT5 tick differs from a crossed quote. Use synthetic data only. [Local code and 16 language guides](https://github.com/MetaRPC/MetaRPC/tree/main/quote-check). [Check a live MT5 tick with on_symbol_tick](docs/MT5Account/6.%20Streaming_Methods/on_symbol_tick.md).

<details>
<summary>Read-only guide in 16 languages</summary>

[English](https://mrpc.pro/sdks/rust?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_en&platform=mt5#request) · [Русский](https://mrpc.pro/sdks/rust?lang=ru&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_ru&platform=mt5#request) · [中文](https://mrpc.pro/sdks/rust?lang=zh&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_zh&platform=mt5#request) · [日本語](https://mrpc.pro/sdks/rust?lang=ja&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_ja&platform=mt5#request) · [한국어](https://mrpc.pro/sdks/rust?lang=ko&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_ko&platform=mt5#request) · [Español](https://mrpc.pro/sdks/rust?lang=es&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_es&platform=mt5#request) · [हिन्दी](https://mrpc.pro/sdks/rust?lang=hi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_hi&platform=mt5#request) · [Français](https://mrpc.pro/sdks/rust?lang=fr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_fr&platform=mt5#request) · [العربية](https://mrpc.pro/sdks/rust?lang=ar&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_ar&platform=mt5#request) · [Português](https://mrpc.pro/sdks/rust?lang=pt&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_pt&platform=mt5#request) · [ไทย](https://mrpc.pro/sdks/rust?lang=th&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_th&platform=mt5#request) · [বাংলা](https://mrpc.pro/sdks/rust?lang=bn&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_bn&platform=mt5#request) · [اردو](https://mrpc.pro/sdks/rust?lang=ur&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_ur&platform=mt5#request) · [Tiếng Việt](https://mrpc.pro/sdks/rust?lang=vi&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_vi&platform=mt5#request) · [Türkçe](https://mrpc.pro/sdks/rust?lang=tr&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_tr&platform=mt5#request) · [Bahasa Indonesia](https://mrpc.pro/sdks/rust?lang=id&utm_source=github&utm_medium=referral&utm_campaign=sdk_quickstarts&utm_content=rustmt5_id&platform=mt5#request)

</details>

---

## 🧱 Three-layer architecture

| Layer | Type | What it gives you |
|-------|------|-------------------|
| Low | `MT5Account` | Raw gRPC, auto-metadata, typed `…Data` payloads |
| Mid | `MT5Service` | Friendly args (typed enums, `&str`), clean scalar returns |
| High | `MT5Sugar` | One-liners: balances, prices, order construction, risk sizing |

Each layer wraps the one below; ready [Strategies](https://metarpc.github.io/RustMT5/Strategies/Strategies.Master.Overview/) build on top.

---

## 📦 Installation

```toml
# Cargo.toml
[dependencies]
metarpc-mt5 = { git = "https://github.com/MetaRPC/RustMT5.git" }
tokio = { version = "1", features = ["full"] }
tokio-stream = "0.1"   # only if you consume streams
```

or:

```bash
cargo add metarpc-mt5 --git https://github.com/MetaRPC/RustMT5.git
cargo add tokio --features full
```

> **Windows without MSVC?** Build against the GNU toolchain (`x86_64-pc-windows-gnu`) with a MinGW-w64 install on `PATH`.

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

For a read-only demo balance, follow the [first project](docs/All_Guides/Your_First_Project.md).

Use a dedicated demo account. Set `MT5_LOGIN`, `MT5_PASSWORD`, `MT5_SERVER` and `MRPC_API_KEY` in your environment. Keep secrets out of source control.

**Terminal usage** — Connecting can incur fees. In this Rust SDK, `disconnect(false)` drops the local connection and clears the session ID. Check the hosted terminal in [your panel](https://mrpc.pro/my) and stop it there when finished.

---

## 🏃 Running the examples

**Why can the balance move by $1,061.40 when trades account for $11.40?** [`get_profit`](src/mt5/sugar.rs) sums the `profit` fields of closed positions returned by `get_deals`. To reconcile a balance change, check the deposit and credit rows separately and verify how the broker reports charges. [Filter the four example rows in 16 languages](https://github.com/MetaRPC/MetaRPC/tree/main/history-sql/charts) · [Export MT5 history](https://mrpc.pro/tutorials/console/history?lang=en&utm_source=github&utm_medium=referral&utm_campaign=mt5_history_chart&utm_content=rust_mt5)

Clone the repo and configure the connection. Settings come from `examples/0_common/settings.json` **and/or** environment variables — **environment variables override the file**:

```bash
git clone https://github.com/MetaRPC/RustMT5.git
cd RustMT5

# option A — edit the JSON template:
#   examples/0_common/settings.json  (user, password, server_name, api_key, …)

# option B — environment variables (override the file):
export MT5_LOGIN=12345678            # Windows PowerShell: $env:MT5_LOGIN="12345678"
export MT5_PASSWORD="your-password"
export MT5_SERVER="MetaQuotes-Demo"  # defaults to MetaQuotes-Demo if unset
export MRPC_API_KEY="your_api_key"   # defaults to TRIAL if unset
```

Then launch the **interactive menu** and pick a demo by number:

```bash
cargo run --example menu
```

…or run any example directly:

```bash
cargo run --example quickstart
cargo run --example lowlevel_market_data
cargo run --example service_demo
cargo run --example sugar_basics
cargo run --example strategies_demo
```

---

## 🔑 API key & authentication

Connecting to MetaRPC production (`mt5.mrpc.pro:443`) requires an API key:

1. **Sign up** — free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_readme_signup&utm_content=rustmt5_en).
2. **Generate a key** — in the portal at [https://mrpc.pro/my](https://mrpc.pro/my), under **API Keys**.
3. **Provide it** — the SDK reads the `MRPC_API_KEY` environment variable (falling back to `TRIAL`) and sends it as the `apikey` metadata header on every call.

### Automatic session id

Two things authenticate each request: your **`apikey`** and a terminal **session `id`**. You don't fetch the id — `connect_by_server_name` / `connect_by_host_port` obtain it from the gateway (`ConnectEx` → `terminalInstanceGuid`), and the SDK attaches it to every later call and stream automatically (read it via `account.id()`).

---

## 🌐 Production endpoints

| Environment | Host | Port | Protocol |
| :--- | :--- | :--- | :--- |
| **Production** | `mt5.mrpc.pro` | `443` | TLS / gRPC |
| **Direct API UI (Swagger)** | `https://mt5.mrpc.pro/apiui` | `443` | HTTPS |
| **Portal Dashboard** | `https://mrpc.pro/my` | `443` | HTTPS |
| **Registration / API Key** | `https://mrpc.pro/signup` | `443` | HTTPS |

---

## 📄 Documentation & guides

Full docs at [https://metarpc.github.io/RustMT5/](https://metarpc.github.io/RustMT5/):

- 🚀 **[Getting Started](https://metarpc.github.io/RustMT5/All_Guides/GETTING_STARTED/)** & **[Your First Project](https://metarpc.github.io/RustMT5/All_Guides/Your_First_Project/)**
- 🧱 **[Project Map](https://metarpc.github.io/RustMT5/All_Guides/PROJECT_MAP/)** — the three layers and source layout
- 📡 **[gRPC Streaming](https://metarpc.github.io/RustMT5/All_Guides/GRPC_STREAM_MANAGEMENT/)** — live ticks, trades, position P/L
- 📊 **[Return Codes](https://metarpc.github.io/RustMT5/All_Guides/RETURN_CODES_REFERENCE/)** & **[ENUMs](https://metarpc.github.io/RustMT5/All_Guides/ENUMS_USAGE_REFERENCE/)**
- 💼 **API reference** — [MT5Account](https://metarpc.github.io/RustMT5/MT5Account/MT5Account.Master.Overview/) · [MT5Service](https://metarpc.github.io/RustMT5/MT5Service/MT5Service.Overview/) · [MT5Sugar](https://metarpc.github.io/RustMT5/MT5Sugar/MT5Sugar.Master.Overview/)

---

## 📜 License

MIT
