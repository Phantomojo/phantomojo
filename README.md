# Phantomojo — Michael Irungu Muriithi

> I build the mesh that stays up when the infrastructure doesn't.

Systems & security engineer · GhostWire maintainer · four published Rust crates. Nairobi, Kenya.

status: online · pre-1.0 · four crates published · third-party audit pending

```text
$ phantomojo --identity
systems & security engineer
ghostwire maintainer · four published rust crates
nairobi, kenya

$ phantomojo --now
building offline-first mesh protocols in rust
maintaining ghostwire (pre-1.0)
pursuing a BSc in Cybersecurity & Digital Forensics
at the Open University of Kenya (expected 2027)
```

[Portfolio & hub](https://phantomojo.ghostwire.cc/) · [GhostWire site](https://www.ghostwire.cc/) · [crates.io](https://crates.io/users/phantomojo) · [DEV](https://dev.to/phantomojo) · [Codeberg](https://codeberg.org/PHANTOMOJO) · [LinkedIn](https://www.linkedin.com/in/michaelimuriithi) · [Email](mailto:mirungu015@gmail.com)

---

## GhostWire — the mesh that doesn't need a center

A Rust/libp2p protocol and reference node for communication when central infrastructure drops, links are intermittent, or you're offline. Messages move through whatever path exists: WiFi Direct, Bluetooth, LoRa, or delay-tolerant store-and-forward.

- **Stack:** Rust, libp2p (GossipSub, Kademlia DHT), DTN store-carry-forward with PRoPHET.
- **Crypto:** XChaCha20-Poly1305 AEAD; X25519 + ML-KEM-768 hybrid key exchange. Pre-1.0; post-quantum implementation is in code but not externally audited.
- **Routing:** four-layer stack — LightGBM → Gemma 4 → GNN → PRoPHET. The GNN layer is in progress.
- **Architecture:** application/API (Axum, WebSocket, CLI, TUI) → services (block store, mailbox, Sphinx) → routing → crypto → pluggable transports → libp2p mesh/DTN.

Four crates are published: `sphinx-rs` 0.1.1, `ghostwire-dtn` 0.1.0, `hlc-rs` 0.1.0, `trust-store` 0.1.0.

[Project site](https://www.ghostwire.cc/) · [Codeberg](https://codeberg.org/PHANTOMOJO/GhostWire-secure-mesh-communication) · [GitHub mirror](https://github.com/Phantomojo/GhostWire-secure-mesh-communication) · [crates.io profile](https://crates.io/users/phantomojo) · [sphinx-rs](https://crates.io/crates/sphinx-rs)

## CERBERUS — a honeynet that notices the pattern

An academic research framework that emulates router and CCTV IoT services and correlates attacker behavior across them. It moves through scheduled fingerprint morphing, quorum-sensing correlation, suspicion scoring, canary tokens, and local analytics.

- **Stack:** C (adaptation/correlation engines), Python (Cowrie SSH/Telnet services), nginx (static router/CCTV UIs), Docker Compose.
- **Context:** developed at the Open University of Kenya as part of BSc Cybersecurity & Digital Forensics research. It is a research framework, not a deployed product.

[Source](https://github.com/Phantomojo/cerberus-honeypot) · [Citation](https://github.com/Phantomojo/cerberus-honeypot#citation)

## Backend, ledger & product work

- **Vanta-ledger** — multi-company records/ERP-style platform: FastAPI, SQLAlchemy, Alembic, PostgreSQL, audit trails, business-process rules.
- **Passua Bites** — full-stack food-delivery/commerce platform: tRPC, Drizzle ORM, Neon PostgreSQL, M-Pesa integration, deployed demo.

Both are listed on the [portfolio hub](https://phantomojo.ghostwire.cc/) with the rest of the build.

---

## How I work

I take systems apart, find the overlooked weakness, and build the next version. I publish limitations next to claims: the GNN routing layer is in progress; post-quantum is not externally audited; GhostWire is pre-1.0. Automation and AI agents are part of the toolchain, and provenance is disclosed rather than hidden.

**Stack:** Rust, Python, C, TypeScript/JavaScript, Linux, Git, PostgreSQL, FastAPI, tRPC/Drizzle, Docker, libp2p.

**Also:** initiator of Obsidian Directive, an independent security research initiative.

---

## Snapshot

2026-11-25: 28 public GitHub repositories (24 non-fork) · 2 Codeberg repositories · 4 crates.io packages owned by `Phantomojo` · 379 commits on GhostWire's line of record (2026-11-24) · ~124K source lines measured 2026-11-25.

## Education

**BSc Cybersecurity & Digital Forensics** — Open University of Kenya (expected 2027).
The OUK Progressive Certificate was awarded 2026-11-27; it is not a degree.

---

## Contact

Rust systems, protocol design and security research. Nairobi, Kenya — remote work.

[Email](mailto:mirungu015@gmail.com) · [Portfolio](https://phantomojo.ghostwire.cc/) · [GitHub](https://github.com/Phantomojo) · [Codeberg](https://codeberg.org/PHANTOMOJO) · [LinkedIn](https://www.linkedin.com/in/michaelimuriithi)