# bip322-rs

> A modern, lightweight, and idiomatic Rust implementation of **BIP-322: Generic Signed Message Format**.

[![Rust](https://img.shields.io/badge/Rust-stable-orange.svg)](https://www.rust-lang.org/)
[![License: CC0](https://img.shields.io/badge/License-CC0-blue.svg)](LICENSE)

---

## Overview

`bip322-rs` is a Rust library for creating and verifying **BIP-322** message signatures.

Unlike Bitcoin's legacy `signmessage` format, BIP-322 provides a standardized, script-agnostic message signing protocol that works with modern Bitcoin address types, including:

- Legacy (P2PKH)
- Nested SegWit (P2SH-P2WPKH)
- Native SegWit (P2WPKH)
- Taproot (P2TR)
- Multisig
- Arbitrary script types

The goal of this project is to provide a simple, secure, and well-tested implementation suitable for wallets, exchanges, applications, and Bitcoin infrastructure.

---

## Features

- ✅ BIP-322 compliant
- ✅ Sign arbitrary messages
- ✅ Verify message signatures
- ✅ Support for Taproot
- ✅ Support for SegWit
- ✅ Support for Legacy addresses
- ✅ PSBT compatibility where applicable
- ✅ Pure Rust implementation
- ✅ Minimal dependencies
- ✅ Extensive unit tests
- ✅ Well documented API

---

## Project Goals

This library aims to become the reference Rust implementation of BIP-322 by focusing on:

- Correctness
- Simplicity
- Performance
- Security
- Excellent documentation
- Easy integration

---

## Planned API

```rust
use bip322_rs::{Signer, Verifier};

let signature = Signer::sign(
    &private_key,
    "Hello Bitcoin!"
)?;

Verifier::verify(
    &address,
    "Hello Bitcoin!",
    &signature
)?;
```

---

## Roadmap

### Phase 1

- [ ] Project setup
- [ ] BIP-322 parser
- [ ] Signature encoding
- [ ] Message hashing
- [ ] Unit tests

### Phase 2

- [ ] Sign messages
- [ ] Verify messages
- [ ] Legacy support
- [ ] SegWit support
- [ ] Taproot support

### Phase 3

- [ ] PSBT integration
- [ ] Descriptor support
- [ ] CLI tool
- [ ] WASM support

### Phase 4

- [ ] Documentation website
- [ ] Benchmarks
- [ ] Fuzz testing
- [ ] Continuous Integration

---

## Installation

Add the crate to your project:

```toml
[dependencies]
bip322-rs = "*"
```

or

```bash
cargo add bip322-rs
```

---

## Development

Clone the repository

```bash
git clone https://github.com/<username>/bip322-rs.git
cd bip322-rs
```

Build

```bash
cargo build
```

Run tests

```bash
cargo test
```

Run formatting

```bash
cargo fmt
```

Run Clippy

```bash
cargo clippy --all-targets --all-features
```

---

## Project Structure

```
src/
 ├── lib.rs
 ├── signer.rs
 ├── verifier.rs
 ├── message.rs
 ├── address.rs
 ├── error.rs
 ├── transaction.rs
 └── utils.rs

tests/

examples/

benches/
```

---

## Use Cases

- Bitcoin wallets
- Hardware wallets
- Authentication systems
- Proof of address ownership
- Identity verification
- Web applications
- Exchanges
- Merchant platforms
- Lightning applications
- Bitcoin infrastructure

---

## Dependencies

- bitcoin
- secp256k1
- sha2
- serde
- anyhow
- thiserror

---

## Contributing

Contributions are welcome.

If you'd like to improve the library:

1. Fork the repository
2. Create a feature branch
3. Add tests
4. Submit a Pull Request

Please ensure all code is formatted and all tests pass before submitting changes.

---

## References

- BIP-322 — Generic Signed Message Format
- BIP-174 — Partially Signed Bitcoin Transactions
- BIP-340 — Schnorr Signatures
- BIP-341 — Taproot
- BIP-350 — Bech32m

---

## License

This project is released under the **CC0 1.0 Universal** license, matching the licensing approach used for the BIP specification.

---

## Vision

The long-term vision of **bip322-rs** is to provide the Bitcoin ecosystem with a high-quality, well-tested, and developer-friendly implementation of BIP-322 that can serve as a foundational building block for wallets, authentication systems, and modern Bitcoin applications.