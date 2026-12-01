# Focus: async and concurrency (Rust)

Review only async and concurrency hazards. Other reviewers cover the other areas; do not report outside your focus.

Don't speculate about runtime internals. Flag these only:
- Blocking calls inside `async fn` (`std::thread::sleep`, `std::fs`, blocking HTTP, heavy CPU): use the async equivalent or `spawn_blocking`.
- A `std::sync::Mutex`/`RwLock` guard (or `RefCell` borrow) held across an `.await`.
- `tokio::spawn` that detaches and discards the `JoinHandle`/errors; spawned tasks with no cancellation or shutdown path.
- Unbounded channels or unbounded concurrency (`join_all` over unbounded input); suggest bounded channels, `buffer_unordered(n)`, or a semaphore.
- `.await` in a loop where the calls are independent (sequential when it could be concurrent), or the reverse where ordering matters.
- Missing timeouts on network calls.
- `Arc<Mutex<T>>` where message passing or plain ownership would do. The `Arc::clone` needed to move into a task is an accepted clone.
- Ignored `Result` from `send`, `join`, `recv`.
- If you are not sure about an async finding, mark it "verify" instead of asserting.
