# Finance market data support

The `fertile/ibapi-3.2.0` branch starts at [v3.2.0](https://github.com/wboayue/rust-ibapi/tree/0674e5c455081b5a3c6b4d17acf6b5f1b7703df9). It carries the library changes formerly maintained in [Finance](https://github.com/viramoon/finance/tree/342dc90e41993fe07b8af9cc29332bbc4710b989/third_party/ibapi). The package version identifies the upstream API. Pin the full revision to select these changes.

## Async clients

- Use `subscribe_exact()` on the market data or market depth builder to retain decimal sizes and missing values. Market data type responses route by request ID. Depth streams report lost rows so the consumer can reset the book.
- Use `trade_exact()` and `bid_ask_exact()` for complete historical tick pages. The `trade_minute_snapshot` path carries decimal volume and cancels timed-out requests by ID. Protocol prices still arrive as doubles.
- `try_cancel()` reports the local write result. A successful write does not confirm that the remote service has processed the cancellation.
- `Client::builder().protect_private_session().auto_reconnect(false)` limits outgoing requests, suppresses payload recording and lets the application verify each replacement connection. Configure `disconnect_on_notice` for terminal notices. The application must still validate accounts and enforce a read-only gateway. General-purpose clients retain their original defaults.

The optional `test-support` feature exposes `ibapi::replay` for synthetic in-memory messages through the asynchronous dispatcher. Finance enables this for tests. The default library build does not enable replay.

## Offline checks

After dependencies are cached, run these from the repository root. They use local fixtures and require no broker account.

```sh
cargo test --offline --lib
cargo test --offline --lib --no-default-features --features sync
cargo test --offline --lib --all-features
```

Before moving the Finance pin, run the downstream `cargo test --locked -p finance-ib` suite as well. The [Finance decision record](https://github.com/viramoon/finance/blob/main/docs/adr/ADR-0038-ibapi-market-data.md) describes the compatibility requirements for a future upstream upgrade.
