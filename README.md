# 📡 DM — Direct Mesh Messenger

> 🌍 *A world where communication never fails — even when everything else does.*

**DM** is a free, open-source, offline-first P2P mesh messenger built for reliable communication during emergencies and disasters, when conventional connectivity infrastructure fails.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-blue.svg)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Android%20%7C%20iOS-green.svg)](#)
[![Flutter](https://img.shields.io/badge/Flutter-Dart-02569B.svg?logo=flutter)](#tech-stack)

---

## 🎯 The Problem

- 📵 Cell towers fail in **60–80%** of major disasters
- 🌐 **2.6 billion** people lack reliable internet access
- 🔒 **283** internet shutdowns across 39 countries in 2023 alone
- 💰 Existing mesh solutions require extra hardware or are proprietary

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 📶 **Mesh Networking** | Automatic peer discovery via BLE and WiFi Direct |
| 💬 **1:1 Messaging** | Text messages with delivery confirmations |
| 🔐 **E2E Encryption** | Signal Protocol (X3DH + Double Ratchet) |
| 🔀 **Multi-hop Relay** | Messages routed through up to 5 intermediate nodes |
| 💾 **Offline-first** | Local SQLite storage, works without internet |
| 🔑 **No Accounts** | Cryptographic key-based identity, no servers required |

## 🏗️ Architecture

```
┌─────────────────────────────────────────┐
│         Flutter/Dart UI Layer           │
│      (Material Design 3, Riverpod)      │
├─────────────────────────────────────────┤
│           Core Services                 │
│  MessageService · MeshRouter · KeyMgr   │
├─────────────────────────────────────────┤
│      Transport Abstraction Layer        │
│        (BLE + WiFi Direct)              │
├─────────────────────────────────────────┤
│       Native Platform Channels          │
│     Kotlin (Android) · Swift (iOS)      │
└─────────────────────────────────────────┘
```

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| **UI** | Flutter / Dart |
| **State Management** | Riverpod |
| **Local Database** | SQLite (Drift) |
| **Serialization** | Protocol Buffers |
| **Cryptography** | libsignal-protocol-dart |
| **Encryption** | AES-256-GCM, X25519, Ed25519 |
| **Android Native** | Kotlin |
| **iOS Native** | Swift |
| **CI/CD** | GitHub Actions |

## 🔐 Security

- **Signal Protocol** — the same protocol used by Signal messenger
- **Forward Secrecy** — Double Ratchet ensures compromised keys cannot decrypt past messages
- **Hardware-backed key storage** — Android Keystore / iOS Secure Enclave
- **Zero-trust relay nodes** — relays see only routing metadata, never message content

## 📅 Roadmap

| Phase | Description | Timeline |
|-------|-------------|----------|
| **Phase 0** | Foundation, PoC, CI/CD | ~1.5 weeks |
| **Phase 1** | Android MVP | ~8 weeks |
| **Phase 2** | Hardening, group chat, NGO pilots | ~5 weeks |
| **Phase 3** | iOS + cross-platform interop | ~5 weeks |
| **Phase 4** | Files, voice messages, location sharing | ~5 weeks |

## 📂 Project Structure

```
docs/
├── BRD.md          # Business Requirements Document
├── MRD.md          # Market Requirements Document
├── PRD.md          # Product Requirements Document
└── SRD.md          # Software Requirements Document
AGENTS.md           # AI agent role definitions
estimate-plan.md    # Development time estimates
```

## 🚀 Getting Started

> ⚠️ The project is currently in the planning phase. No code has been written yet.

```bash
# Clone the repository
git clone https://github.com/<your-username>/dm-messenger.git
cd dm-messenger

# (After Phase 0) Run the Flutter app
flutter pub get
flutter run
```

## 🤝 Contributing

Contributions are welcome! Please review the documentation in `docs/` before getting started.

## 📄 License

This project is licensed under [GPL-3.0](LICENSE) — all derivative works must remain open source.

---

<p align="center">
  <i>Built with ❤️ for a world where communication never fails.</i>
</p>
