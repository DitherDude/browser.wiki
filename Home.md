This wiki is a work in progress. Please head to [[Getting Started|getting-started#-quick-start-guide]] for now.

# Task wall
## Next `main` Commit:
- [ ] `server` => Change `NOT_FOUND` for file read/access errors.
- [ ] `server` => Remove redundant `data.is_empty()` check after `let mut data = &data[12..];` 
- [ ] `utils` => Remove `NOT_IMPLEMENTED`
- [ ] `workspace` => ~~Bump `async-std` from `1.13.1` to `1.13.2`~~ replace `async-std` with `tokio` as it has become [deprecated](https://internals.rust-lang.org/t/async-std-deprecation/23395)
- [ ] `workspace` => Remove `runtime-async-std` redundant import from `sqlx`
- [ ] `dns_provider` => Replace `is_some()` and `unwrap()` to `if let Some()`
- [ ] `dns_provider` => Change `is_last_block` bool to read from correct byte.
- [ ] `dns_provider` => Ensure error/status codes are used correctly.
- [ ] `frontend` => ~~Reduce the `SearchEntry` search_delay value.~~ Deprecated since gtk 4.8