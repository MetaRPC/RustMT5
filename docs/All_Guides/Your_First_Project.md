# Your First Project in 10 Minutes

> Read an MT5 demo account balance and equity with Rust. This example sends no orders.

---

## Step 0 — Get an API key

To reach MetaRPC (`mt5.mrpc.pro:443`):

1. Register free at [https://mrpc.pro/signup](https://mrpc.pro/signup?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_docs_signup&utm_content=rustmt5_en).
2. Generate a token in the portal at [https://mrpc.pro/my](https://mrpc.pro/my).
3. Store the key as `MRPC_API_KEY` in your environment.

You also need an MT5 **demo account** (login, password, server name) — see [MT5 for Beginners](MT5_For_Beginners.md).

---

## Step 1 — Create the project

```bash
cargo new my_rustmt5_bot
cd my_rustmt5_bot
cargo add metarpc-mt5 --git https://github.com/MetaRPC/RustMT5.git
cargo add tokio --features full
```

---

Run `cargo check` to verify the dependency. Commit `Cargo.lock` with your application to use the same SDK revision on the next build. To check response fields first, try the [offline example](GETTING_STARTED.md#check-your-installation-without-credentials).

## Step 2 — Read the account in `src/main.rs`

Use a dedicated demo account. Set `MT5_LOGIN`, `MT5_PASSWORD`, `MT5_SERVER` and `MRPC_API_KEY` in your environment. Keep secrets out of source control.

**Terminal usage** — Connecting can incur fees. In this Rust SDK, `disconnect(false)` drops the local connection and clears the session ID. Check the hosted terminal in [your panel](https://mrpc.pro/my) and stop it there when finished.

```rust
use metarpc_mt5::{MT5Account, MT5Service, MT5Sugar};
use std::env;

fn required(name: &str) -> Result<String, String> {
    env::var(name)
        .ok()
        .filter(|value| !value.trim().is_empty())
        .ok_or_else(|| format!("Set {name} before connecting"))
}

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let login: u64 = required("MT5_LOGIN")?.parse()?;
    if login == 0 {
        return Err("MT5_LOGIN must be positive".into());
    }
    let password = required("MT5_PASSWORD")?;
    let server = required("MT5_SERVER")?;
    required("MRPC_API_KEY")?;

    let account = MT5Account::new(login, password, None);
    let mut sugar = MT5Sugar::new(MT5Service::new(account)).with_default_symbol("EURUSD");
    sugar.connect_by_server_name(&server, 30).await?;
    let snapshot = sugar.get_account_info().await;
    sugar.disconnect(false).await?;

    let info = snapshot?;
    println!("#{}  balance {:.2} {}  equity {:.2}",
        info.login, info.balance, info.currency, info.equity);
    Ok(())
}
```

---

## Step 3 — Run

```bash
cargo run
```

Expected output (values vary):

```text
#12345678  balance 10000.00 USD  equity 10000.00
```

If you see a connection error, re-check the server name, credentials and `MRPC_API_KEY`.

---

## 🚀 Next steps

- **[gRPC Streaming](GRPC_STREAM_MANAGEMENT.md)** — subscribe to live ticks and position P/L.
- **[Return Codes](RETURN_CODES_REFERENCE.md)** — interpret trade results (`10009` = done).
- **[MT5Sugar — Master Overview](../MT5Sugar/MT5Sugar.Master.Overview.md)** — all 58 high-level methods.
- **[Strategies](../Strategies/Strategies.Master.Overview.md)** — ready orchestrators (`cargo run --example strategies_demo`).
