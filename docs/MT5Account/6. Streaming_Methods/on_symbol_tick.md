# On Symbol Tick (stream)

> Live tick updates for one or more symbols — the push alternative to polling `symbol_info_tick`.

**Check the first MT5 quote.** Match the exact broker symbol, including any suffix. For a bid of 1.08420, an ask of 1.08432 and a point size of 0.00001, the spread is 12 points. Convert both prices to integer points before subtracting (`108432 - 108420`).

The [offline Rust example](https://github.com/MetaRPC/MetaRPC/blob/1ef1c6dbab8c80caa2a58cc87d8b22f184f969ae/quote-check/quote.rs) uses a clock at 10,000 ms. A quote stamped 9,800 ms is 200 ms old. Change the timestamp to 7,999 ms to see `stale`. The two-second cutoff is just for this exercise. Compare timestamps on the same clock and in the same units.

[Watch the MT5 WebSocket walkthrough](https://mrpc.pro/tutorials/console/websocket?lang=en&utm_source=github&utm_medium=referral&utm_campaign=sdk_quote_stream&utm_content=rustmt5_en) to compare the subscription, incoming quotes and cleanup in the console. Use the SDK calls below in your application.

<details>
<summary>MT5 WebSocket walkthrough in 15 more languages</summary>
<p><a lang="es" hreflang="es" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=es&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_es">Español</a> · <a lang="pt" hreflang="pt" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=pt&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_pt">Português</a> · <a lang="fr" hreflang="fr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=fr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_fr">Français</a> · <a lang="ru" hreflang="ru" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ru&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_ru">Русский</a> · <a lang="zh" hreflang="zh" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=zh&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_zh">中文</a> · <a lang="ja" hreflang="ja" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ja&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_ja">日本語</a> · <a lang="ko" hreflang="ko" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=ko&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_ko">한국어</a> · <a lang="vi" hreflang="vi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=vi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_vi">Tiếng Việt</a> · <a lang="id" hreflang="id" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=id&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_id">Bahasa Indonesia</a> · <a lang="th" hreflang="th" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=th&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_th">ไทย</a> · <a lang="tr" hreflang="tr" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=tr&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_tr">Türkçe</a> · <a lang="ar" hreflang="ar" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ar&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_ar">العربية</a> · <a lang="hi" hreflang="hi" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=hi&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_hi">हिन्दी</a> · <a lang="bn" hreflang="bn" dir="ltr" href="https://mrpc.pro/tutorials/console/websocket?lang=bn&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_bn">বাংলা</a> · <a lang="ur" hreflang="ur" dir="rtl" href="https://mrpc.pro/tutorials/console/websocket?lang=ur&amp;utm_source=github&amp;utm_medium=referral&amp;utm_campaign=sdk_quote_stream&amp;utm_content=rustmt5_ur">اردو</a></p>
</details>

**API Information:**

* **Low-level API:** `MT5Account::on_symbol_tick(request)` (defined in [`src/mt5/account.rs`](https://github.com/MetaRPC/RustMT5/blob/main/src/mt5/account.rs))
* **gRPC service:** `mt5_term_api.SubscriptionService`
* **RPC:** `OnSymbolTick(OnSymbolTickRequest) -> stream OnSymbolTickReply`
* **Item payload:** `OnSymbolTickData`

## 💬 Just the essentials

* **What it is.** A server-push stream of ticks for the symbols you subscribe to.
* **Why you need it.** React to every price change without a polling loop.
* **When to use.** Live dashboards, tick-driven strategies. For a one-off quote use [`symbol_info_tick`](../2.%20Symbol_Information/symbol_info_tick.md).

---

## Method Signature

```rust
pub async fn on_symbol_tick(
    &self,
    request: pb::OnSymbolTickRequest,
) -> Result<impl tokio_stream::Stream<Item = Result<pb::OnSymbolTickData, MT5Error>>, MT5Error>
```

**Request / item:**

```protobuf
message OnSymbolTickRequest { repeated string symbol_names = 1; }

message OnSymbolTickData {
  MrpcSubscriptionMqlTick symbol_tick = 1;   // optional
  string terminal_instance_guid_id = 2;
}

message MrpcSubscriptionMqlTick {
  google.protobuf.Timestamp time = 1;
  double bid = 2; double ask = 3; double last = 4;
  uint64 volume = 5; int64 time_msc = 6; uint32 flags = 7;
  double volume_real = 8; string symbol = 9;
}
```

---

## 🔽 Input

| Param | Rust type | Description |
|-------|-----------|-------------|
| `symbol_names` | `Vec<String>` | One or more symbols to stream. |

## ⬆️ Item — `OnSymbolTickData`

| Field | Rust type | Description |
|-------|-----------|-------------|
| `symbol_tick` | `Option<MrpcSubscriptionMqlTick>` | The tick (bid/ask/last/volume/time + `symbol`). |
| `terminal_instance_guid_id` | `String` | Originating terminal session. |

`MrpcSubscriptionMqlTick` mirrors [`MrpcMqlTick`](../2.%20Symbol_Information/symbol_info_tick.md) but `time` is a `Timestamp` and it adds the `symbol` field (handy when streaming many).

---

## 🧩 Notes & Tips

* **Select the symbols first** so the feed is live.
* **`symbol_tick` is `Option`.** Guard before using.
* **`symbol` disambiguates.** With multiple subscriptions, route by `symbol_tick.symbol`.
* **Drop to unsubscribe.** Ending the loop / dropping the stream stops the feed.

---

## 🔗 Usage Examples

### 1) Stream EURUSD ticks

```rust
use tokio_stream::StreamExt;
use metarpc_mt5::proto::mt5_term_api as pb;

let mut s = account.on_symbol_tick(pb::OnSymbolTickRequest { symbol_names: vec!["EURUSD".into()] }).await?;
while let Some(item) = s.next().await {
    match item {
        Ok(d) => if let Some(t) = d.symbol_tick {
            println!("{} {:.5}/{:.5}", t.symbol, t.bid, t.ask);
        },
        Err(e) => { eprintln!("stream error: {e}"); break; }
    }
}
```

### 2) Several symbols, routed by name

```rust
use tokio_stream::StreamExt;
use metarpc_mt5::proto::mt5_term_api as pb;

let mut s = account.on_symbol_tick(pb::OnSymbolTickRequest {
    symbol_names: vec!["EURUSD".into(), "GBPUSD".into()],
}).await?;
while let Some(Ok(d)) = s.next().await {
    if let Some(t) = d.symbol_tick {
        println!("[{}] mid {:.5}", t.symbol, (t.bid + t.ask) / 2.0);
    }
}
```

### 3) Stop after N ticks

```rust
use tokio_stream::StreamExt;
use metarpc_mt5::proto::mt5_term_api as pb;

let mut s = account.on_symbol_tick(pb::OnSymbolTickRequest { symbol_names: vec!["EURUSD".into()] }).await?;
let mut n = 0;
while let Some(Ok(d)) = s.next().await {
    if d.symbol_tick.is_some() { n += 1; }
    if n >= 10 { break; }   // dropping `s` unsubscribes
}
```

---

## ⚠️ Pitfalls

* **Forgetting `use tokio_stream::StreamExt;`.** `.next()` won't resolve otherwise.
* **Unwrapping `symbol_tick`.** It's an `Option`.
* **Blocking the runtime.** Do heavy work off the stream task (e.g. `tokio::spawn`).

---

## 🧪 Testing Suggestions

* **During market hours.** Frames arrive steadily; `bid`/`ask` populated.
* **Closed market.** Few/no frames — your loop just waits.

---

## 📚 See also

* [symbol_info_tick](../2.%20Symbol_Information/symbol_info_tick.md) · [on_position_profit](on_position_profit.md)
* **Back to:** [Streaming Methods — Overview](Streaming_Methods.Overview.md) · [MT5Account — Master Overview](../MT5Account.Master.Overview.md)
