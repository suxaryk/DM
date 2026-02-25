# 📱 Product Requirements Document (PRD) — DM

> **DM** — Offline-first P2P mesh network messenger for emergency & disaster scenarios.

**Version:** 1.0
**Date:** 2026-02-17
**Status:** Draft

---

## Table of Contents

- [1. Product Overview](#1-product-overview)
- [2. User Personas](#2-user-personas)
- [3. User Stories](#3-user-stories)
- [4. MVP Feature Set (Stage 1 — Android)](#4-mvp-feature-set-stage-1--android)
- [5. Stage 2 Scope (iOS + Advanced)](#5-stage-2-scope-ios--advanced)
- [6. User Flows](#6-user-flows)
- [7. UI/UX Requirements](#7-uiux-requirements)
- [8. Message Delivery Guarantees](#8-message-delivery-guarantees)
- [9. Non-Functional Requirements](#9-non-functional-requirements)
- [10. Feature Priority Matrix](#10-feature-priority-matrix)

---

## 1. Product Overview

### 1.1 Product Statement

**DM** is a mobile messaging application that enables peer-to-peer text communication over Bluetooth Low Energy (BLE) and WiFi Direct, forming ad-hoc mesh networks without any internet or cellular infrastructure. Messages are end-to-end encrypted, stored locally, and can be relayed across multiple hops to reach recipients beyond direct radio range.

### 1.2 Key Value Propositions

| # | Value Proposition |
|---|-------------------|
| 1 | **Works without internet** — Send messages when cell towers are down |
| 2 | **No hardware needed** — Uses your existing smartphone's BLE and WiFi |
| 3 | **Private by default** — End-to-end encrypted, no servers, no data collection |
| 4 | **Self-forming network** — Devices automatically discover each other and form a mesh |
| 5 | **Extended range** — Messages hop across devices to reach distant recipients |
| 6 | **Free & open source** — No subscriptions, no ads, fully auditable |

### 1.3 Wireless Technology Comparison

| Technology / Mode | Range (Urban/City) | Range (Open Terrain) | Max Data Rate | Power Consumption |
| --- | --- | --- | --- | --- |
| **Meshtastic (LoRa)** | **500 m — 2 km** | **15 — 100+ km** | **0.3 — 27 Kbps** | **Ultra Low** |
| **BT 5.0 PHY LE 2M** | **5 — 10 m** | **30 — 50 m** | **2 Mbps** | **Very Low** |
| **BT 5.0 PHY LE Coded** | **30 — 50 m** | **200 — 400+ m** | **125 Kbps** | **Low** |
| **Wi-Fi 2.4 GHz** | **20 — 40 m** | **100 — 150 m** | **~300 Mbps** | **High** |
| **Wi-Fi 5 GHz** | **10 — 20 m** | **60 — 80 m** | **~1.3 Gbps** | **Very High** |


---

### 1.4 Platform Scope

| Stage | Platform | Target |
|-------|----------|--------|
| **Stage 1 (MVP)** | Android 8.0+ (API 26+) | Primary development target |
| **Stage 2** | iOS 14+ | Cross-platform expansion |

---

## 2. User Personas

### 🧑‍🚒 Sarah — Disaster Response Coordinator

> *"I need to coordinate my team when cell towers are down."*

- **Context:** Manages 10-30 field workers during disaster response
- **Needs:** Reliable group communication, message delivery confirmation, works immediately
- **Tech comfort:** Moderate — can install apps, follows simple instructions
- **Device:** Mid-range Android (Samsung Galaxy A series)

### 🌍 Miguel — Remote Community Member

> *"I want to send a message to the next village without walking for hours."*

- **Context:** Lives in a village without cell coverage; communicates with nearby villages
- **Needs:** Simple text messaging, minimal setup, works on old phones
- **Tech comfort:** Low — uses WhatsApp when available, needs intuitive UI
- **Device:** Budget Android (2-3 years old, Android 9-10)

### 🔒 Aisha — Privacy-Conscious Journalist

> *"I need to communicate during internet shutdowns without being surveilled."*

- **Context:** Covers sensitive stories in a country with frequent internet shutdowns
- **Needs:** Strong encryption, no metadata leakage, open source for trust
- **Tech comfort:** High — uses Signal, Tor, understands security concepts
- **Device:** Recent Android flagship

---

## 3. User Stories

### 3.1 Onboarding & Setup

| ID | Story | Priority | Persona |
|----|-------|----------|---------|
| US-01 | As a new user, I can install the app and set up my identity (display name) in under 1 minute | 🔴 Must | All |
| US-02 | As a new user, I am guided through granting BLE and WiFi permissions with clear explanations | 🔴 Must | Miguel |
| US-03 | As a new user, my encryption keys are generated automatically without manual steps | 🔴 Must | All |
| US-04 | As a new user, I can see a brief tutorial explaining how mesh messaging works | 🟡 Nice | Miguel |

### 3.2 Peer Discovery

| ID | Story | Priority | Persona |
|----|-------|----------|---------|
| US-10 | As a user, I can see a list of nearby peers detected via BLE/WiFi Direct | 🔴 Must | All |
| US-11 | As a user, the app automatically discovers nearby peers without manual action | 🔴 Must | All |
| US-12 | As a user, I can see the mesh network status (number of peers, connectivity) | 🟠 Should | Sarah |
| US-13 | As a user, I can see when a previously discovered peer goes out of range | 🟠 Should | All |
| US-14 | As a user, I can see peers that are reachable via multi-hop (not directly connected) | 🟡 Nice | Sarah |

### 3.3 Messaging

| ID | Story | Priority | Persona |
|----|-------|----------|---------|
| US-20 | As a user, I can send a text message to a discovered peer | 🔴 Must | All |
| US-21 | As a user, I can receive text messages from peers | 🔴 Must | All |
| US-22 | As a user, I can see message status (sending, sent, delivered) | 🔴 Must | Sarah |
| US-23 | As a user, my messages are end-to-end encrypted without any manual action | 🔴 Must | Aisha |
| US-24 | As a user, I can view my message history with each peer (persisted locally) | 🔴 Must | All |
| US-25 | As a user, my message is relayed via intermediate nodes if the recipient is not directly reachable | 🟠 Should | All |
| US-26 | As a user, I can send messages to a peer who is currently offline (store-and-forward) | 🟠 Should | Sarah |
| US-27 | As a user, I can send a message to a group of peers | 🟡 Nice | Sarah |
| US-28 | As a user, I can see read receipts from the recipient | 🟡 Nice | All |

### 3.4 Security & Privacy

| ID | Story | Priority | Persona |
|----|-------|----------|---------|
| US-30 | As a user, I can verify a peer's identity through a verification mechanism (QR code / safety number) | 🟠 Should | Aisha |
| US-31 | As a user, I can delete my messages and encryption keys (data wipe) | 🟠 Should | Aisha |
| US-32 | As a user, I can set messages to auto-delete after a time period | 🟡 Nice | Aisha |
| US-33 | As a user, I can see that my messages are encrypted (encryption indicator) | 🔴 Must | All |

### 3.5 Network & Reliability

| ID | Story | Priority | Persona |
|----|-------|----------|---------|
| US-40 | As a user, the app continues to participate in the mesh while in the background | 🔴 Must | All |
| US-41 | As a user, the app reconnects automatically after I move in and out of range | 🟠 Should | All |
| US-42 | As a user, I can see my device's role in the mesh (relay node indicator) | 🟡 Nice | Sarah |
| US-43 | As a user, I can configure power-saving vs. full-relay mode | 🟡 Nice | All |

---

## 4. MVP Feature Set (Stage 1 — Android)

### 4.1 Core Features

| Feature | Description | User Stories |
|---------|-------------|-------------|
| **Identity Setup** | Display name creation, automatic key generation, no account/server | US-01, US-03 |
| **Permission Onboarding** | Guided BLE + WiFi + Location permission flow with rationale | US-02 |
| **BLE Discovery** | Automatic scanning and advertising for nearby peers | US-10, US-11 |
| **WiFi Direct Discovery** | Peer discovery over WiFi Direct as BLE supplement | US-10, US-11 |
| **1:1 Text Messaging** | Send/receive text messages between two peers | US-20, US-21 |
| **E2E Encryption** | Automatic key exchange and message encryption | US-23, US-33 |
| **Message Persistence** | Local storage of all messages, offline-first | US-24 |
| **Message Status** | Sending → Sent → Delivered indicators | US-22 |
| **Multi-Hop Relay** | Messages forwarded through intermediate nodes | US-25 |
| **Background Mesh** | Mesh participation continues when app is backgrounded | US-40 |
| **Peer Status** | Online/offline/out-of-range indicators for peers | US-13 |

### 4.2 MVP Exclusions (Deferred to Later)

| Feature | Reason for Deferral |
|---------|-------------------|
| Group messaging | Adds significant complexity to encryption and routing |
| File/image sharing | Bandwidth constraints over BLE; text-first MVP |
| Voice messages | Bandwidth and codec complexity |
| iOS support | Platform-specific BLE/WiFi constraints need separate phase |
| Store-and-forward | Complex state management; requires mesh maturity |
| Identity verification (QR) | Important but not blocking for MVP usability |
| Auto-delete messages | Privacy feature, not core functionality |
| Mesh visualization | Nice-to-have, not essential |

---

## 5. Stage 2 Scope (iOS + Advanced)

### 5.1 iOS-Specific Requirements

| Requirement | Description |
|-------------|-------------|
| **CoreBluetooth Integration** | BLE central/peripheral roles for mesh participation |
| **MultipeerConnectivity** | Apple's framework for WiFi/BLE peer discovery (alternative to WiFi Direct) |
| **Background Execution** | BLE background modes; handle iOS app lifecycle constraints |
| **Cross-Platform Interop** | Android ↔ iOS mesh communication must work seamlessly |
| **iOS Permissions** | Bluetooth, Local Network permission flows |

### 5.2 iOS Limitations to Address

| Limitation | Impact | Workaround |
|-----------|--------|------------|
| No WiFi Direct on iOS | Cannot use Android WiFi Direct API | Use MultipeerConnectivity or BLE-only fallback |
| Background BLE restrictions | iOS limits BLE operations in background | State restoration, background modes, peripheral role |
| BLE data size limits | Smaller MTU negotiation on some iOS versions | Chunking protocol, MTU negotiation |
| No raw WiFi control | Cannot create WiFi hotspots programmatically | MultipeerConnectivity abstracts this |

### 5.3 Stage 2 Features (Both Platforms)

| Feature | Description |
|---------|-------------|
| **Group Messaging** | Multi-party encrypted conversations |
| **Store-and-Forward** | Relay messages for offline recipients with TTL |
| **Identity Verification** | QR code-based peer verification |
| **Battery Optimization** | Adaptive duty cycling, power profiles |
| **Message Auto-Delete** | Configurable disappearing messages |
| **Network Status Dashboard** | Mesh topology, peer count, connectivity quality |

---

## 6. User Flows

### 6.1 Onboarding Flow

```
┌─────────────┐     ┌─────────────────┐     ┌──────────────────┐
│  App Launch  │────►│  Welcome Screen  │────►│  Set Display     │
│  (First Run) │     │  "DM - Mesh Msg" │     │  Name            │
└─────────────┘     └─────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
┌─────────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Ready!         │◄────│  Permission      │◄────│  Explain          │
│  Show Peer List │     │  Grant Flow      │     │  Permissions      │
│  (Start Scan)   │     │  BLE+WiFi+Loc    │     │  (Why needed)     │
└─────────────────┘     └──────────────────┘     └──────────────────┘
```

**Key Requirements:**
- Total time: onboarding → ready to send < 2 minutes
- Encryption keys generated silently during onboarding
- No email, phone number, or account creation required
- Permission denial handled gracefully with re-prompt option

### 6.2 Sending a Message Flow

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  Peer List    │────►│  Select Peer     │────►│  Chat Screen     │
│  Screen       │     │  (tap on peer)   │     │  (conversation)  │
└──────────────┘     └──────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │  Type message    │
                                              │  Tap Send        │
                                              └──────────────────┘
                                                      │
                                                      ▼
                     ┌──────────────────┐     ┌──────────────────┐
                     │  ✓✓ Delivered    │◄────│  ✓ Sent          │
                     │  (recipient got  │     │  (left device)   │
                     │   the message)   │     │                  │
                     └──────────────────┘     └──────────────────┘
```

**Key Requirements:**
- First key exchange happens transparently on first message
- Message status updates in real-time
- Failed sends show retry option
- Offline messages queued with visual indicator

### 6.3 Mesh Discovery Flow

```
┌──────────────┐     ┌──────────────────┐     ┌──────────────────┐
│  App Start /  │────►│  BLE Scan +      │────►│  Peer Found!     │
│  Background   │     │  WiFi Direct     │     │  Exchange IDs    │
│  Resume       │     │  Discovery       │     │  + Public Keys   │
└──────────────┘     └──────────────────┘     └──────────────────┘
                                                      │
                                                      ▼
                                              ┌──────────────────┐
                                              │  Update Routing  │
                                              │  Table           │
                                              │  Notify UI       │
                                              └──────────────────┘
                                                      │
                            ┌─────────────────────────┼──────────────────┐
                            ▼                         ▼                  ▼
                     ┌──────────────┐     ┌──────────────┐     ┌──────────────┐
                     │ Direct Peer  │     │ Multi-hop    │     │ Peer Lost    │
                     │ (1 hop)      │     │ Peer (2+ hop)│     │ (out of range│
                     │ 🟢 Online    │     │ 🟡 Reachable │     │  🔴 Offline) │
                     └──────────────┘     └──────────────┘     └──────────────┘
```

**Key Requirements:**
- Discovery begins automatically — no user action needed
- Scan interval: every 10-30 seconds (configurable for battery)
- Peer list updates in real-time
- Stale peers removed after configurable timeout (default: 5 minutes)

### 6.4 Multi-Hop Message Relay Flow

```
┌─────────┐                ┌─────────┐                ┌─────────┐
│ Alice   │   BLE/WiFi     │  Bob    │   BLE/WiFi     │ Carol   │
│ (sender)│───────────────►│ (relay) │───────────────►│ (recip) │
└─────────┘                └─────────┘                └─────────┘

1. Alice sends message to Carol
2. Alice's device checks routing table → Carol not directly reachable
3. Message forwarded to Bob (intermediate node)
4. Bob's device checks routing table → Carol is reachable
5. Bob relays message to Carol
6. Carol sends delivery acknowledgment back (reverse path)
7. Alice sees "Delivered ✓✓"
```

**Key Requirements:**
- Relay is automatic and transparent to the user
- Maximum hop count: configurable (default: 5)
- Relay nodes cannot read message content (E2E encrypted)
- Deduplication prevents message loops
- Each hop adds latency — user sees "sending..." during relay

---

## 7. UI/UX Requirements

### 7.1 Design Principles

| Principle | Description |
|-----------|-------------|
| **Simplicity First** | UI should be immediately understandable by low-tech-literacy users |
| **Status Visibility** | Mesh status, peer connectivity, and message state always visible |
| **Offline Confidence** | User should always feel confident the app is working without internet |
| **Familiar Patterns** | Follow standard messaging app conventions (WhatsApp, Signal) |
| **Accessibility** | WCAG 2.1 AA compliance; screen reader support; high contrast mode |

### 7.2 Screen Inventory (MVP)

| Screen | Purpose | Key Elements |
|--------|---------|-------------|
| **Onboarding (3 steps)** | First-run setup | Welcome, name input, permissions |
| **Peer List (Home)** | Main screen — show discovered peers | Peer avatars/names, online status, last message preview, mesh status bar |
| **Chat Screen** | Conversation with a peer | Message bubbles, input field, send button, encryption indicator, peer status |
| **Settings** | App configuration | Display name, power mode, about, licenses |
| **Mesh Status** | Network information | Peer count, direct/relay peers, connection quality |

### 7.3 Wireframe Descriptions

#### Peer List (Home Screen)

```
┌─────────────────────────────────┐
│ 🟢 DM Mesh        ⚙️ Settings  │  ← App bar with mesh status
│ 3 peers connected               │
├─────────────────────────────────┤
│ ┌──┐                            │
│ │🟢│ Alice                 2m   │  ← Direct peer, last msg 2m ago
│ │  │ "See you at the camp"      │
│ └──┘                            │
│ ┌──┐                            │
│ │🟡│ Bob                  15m   │  ← Multi-hop peer
│ │  │ "Supplies received"        │
│ └──┘                            │
│ ┌──┐                            │
│ │🟢│ Carol                 5m   │  ← Direct peer
│ │  │ "On my way"                │
│ └──┘                            │
│                                 │
│                                 │
│                                 │
├─────────────────────────────────┤
│  [Peers]    [Mesh Status]       │  ← Bottom navigation
└─────────────────────────────────┘
```

#### Chat Screen

```
┌─────────────────────────────────┐
│ ← Alice           🟢 Direct    │  ← Peer name + connection type
│ 🔒 Encrypted                   │  ← Encryption indicator
├─────────────────────────────────┤
│                                 │
│         "Hey, are you at the    │
│          base camp?"       ✓✓   │  ← Sent by me, delivered
│                    14:32        │
│                                 │
│ "Yes, just arrived.            │
│  Setting up now."               │  ← Received from Alice
│ 14:33                           │
│                                 │
│         "Great, I'll head      │
│          over in 10 min"   ✓    │  ← Sent, not yet delivered
│                    14:35        │
│                                 │
├─────────────────────────────────┤
│ [  Type a message...    ] [➤]  │  ← Input field + send button
└─────────────────────────────────┘
```

### 7.4 Color & Status Indicators

| Indicator | Meaning | Color |
|-----------|---------|-------|
| 🟢 Green dot | Peer directly connected (1 hop) | `#4CAF50` |
| 🟡 Yellow dot | Peer reachable via relay (2+ hops) | `#FFC107` |
| 🔴 Red dot | Peer last seen, currently unreachable | `#F44336` |
| ⚫ Gray dot | Peer known but never connected this session | `#9E9E9E` |
| 🔒 Lock icon | Conversation is E2E encrypted | `#2196F3` |
| ✓ Single check | Message sent (left device) | Gray |
| ✓✓ Double check | Message delivered (received by peer) | Blue |
| 🔄 Spinner | Message sending / relaying in progress | Animated |
| ⚠️ Warning | Message failed to send | Red |

### 7.5 Theming

| Property | Value |
|----------|-------|
| Design system | Material Design 3 |
| Primary color | Deep Teal `#00695C` |
| Dark mode | Supported (system preference + manual toggle) |
| Typography | System default (Roboto on Android, SF Pro on iOS) |
| Minimum touch target | 48x48 dp |
| Animations | Minimal — prioritize performance on low-end devices |

---

## 8. Message Delivery Guarantees

### 8.1 Delivery Model

| Property | Specification |
|----------|--------------|
| **Delivery semantics** | At-least-once (with deduplication at recipient) |
| **Ordering** | Per-sender ordered (messages from A to B arrive in order) |
| **Persistence** | All messages stored locally on device |
| **Encryption** | All messages E2E encrypted (plaintext never leaves sender/recipient device) |
| **Relay privacy** | Intermediate nodes cannot read message content |
| **TTL** | Messages expire after configurable time (default: 24 hours for relay) |

### 8.2 Message States

```
┌──────────┐     ┌──────────┐     ┌──────────┐     ┌──────────┐
│ Queued   │────►│ Sending  │────►│  Sent    │────►│Delivered │
│ (local)  │     │ (in tx)  │     │ (ack'd   │     │ (recip   │
│          │     │          │     │  by relay)│     │  confirm)│
└──────────┘     └──────────┘     └──────────┘     └──────────┘
      │                │
      │                ▼
      │          ┌──────────┐
      └─────────►│  Failed  │──── [Retry]
                 │          │
                 └──────────┘
```

### 8.3 Failure Handling

| Scenario | Behavior |
|----------|----------|
| No peers available | Message queued locally; sent when peer discovered |
| Peer goes out of range mid-send | Automatic retry on reconnection |
| Relay node goes offline | Alternative route discovery; message re-routed |
| All routes fail | Message marked as failed; manual retry option |
| Message TTL expires (relay) | Relay nodes discard; sender notified if possible |
| Recipient storage full | Oldest messages archived; new messages accepted |

---

## 9. Non-Functional Requirements

### 9.1 Performance

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Message latency (1 hop) | < 500ms | BLE: ~200-400ms, WiFi Direct: ~100-200ms |
| Message latency (3 hops) | < 2 seconds | Includes routing + relay time |
| Peer discovery time | < 30 seconds | From app start to first peer visible |
| App cold start time | < 3 seconds | On mid-range Android device |
| Message throughput | ≥ 10 messages/minute | Per peer connection |
| Maximum message size | 4 KB (text) | ~2000 characters including metadata |
| Concurrent peers (direct) | ≥ 7 (BLE) / ≥ 5 (WiFi Direct) | Limited by radio hardware |

### 9.2 Battery

| Metric | Requirement | Notes |
|--------|-------------|-------|
| Idle mesh participation | < 5% battery/hour | Background scanning + advertising |
| Active messaging | < 10% battery/hour | During conversation |
| Power saving mode | < 2% battery/hour | Reduced scan frequency |
| Full day operation | ≥ 8 hours | On 3000mAh battery, mesh active |

### 9.3 Range

| Transport | Expected Range | Notes |
|-----------|---------------|-------|
| BLE (outdoor, line-of-sight) | 50-100m | Depends on device, BLE version |
| BLE (indoor) | 15-30m | Walls reduce range significantly |
| WiFi Direct (outdoor) | 100-200m | Higher power, better range |
| WiFi Direct (indoor) | 30-50m | |
| Multi-hop (5 hops, outdoor) | 250-500m | Theoretical; depends on node placement |

### 9.4 Reliability

| Metric | Requirement |
|--------|-------------|
| Message delivery rate (direct peer) | ≥ 99% |
| Message delivery rate (multi-hop) | ≥ 95% |
| App crash-free rate | ≥ 99% |
| Background mesh uptime | ≥ 95% (Android) |
| Data integrity | Zero message corruption (checksum verified) |

### 9.5 Security

| Requirement | Description |
|-------------|-------------|
| Encryption algorithm | AES-256-GCM for messages |
| Key exchange | X25519 Diffie-Hellman |
| Forward secrecy | Double Ratchet protocol (Signal Protocol) |
| Key storage | Android Keystore / encrypted local storage |
| Metadata protection | Minimal metadata in relay packets; no timestamps in relay |
| Authentication | Public key-based peer identity |

### 9.6 Compatibility

| Requirement | Specification |
|-------------|--------------|
| Minimum Android version | Android 8.0 (API 26) |
| Minimum BLE version | BLE 4.2 |
| Target Android version | Latest stable (API 35+) |
| Screen sizes | 4.5" to 7" phones; basic tablet support |
| Languages | English (MVP); i18n-ready architecture |
| Accessibility | Screen reader support, minimum contrast 4.5:1, scalable text |

---

## 10. Feature Priority Matrix

### MoSCoW Prioritization

| Priority | Features |
|----------|----------|
| **Must Have** (MVP) | Identity setup, BLE discovery, WiFi Direct discovery, 1:1 text messaging, E2E encryption, message persistence, message status, background mesh, peer status indicators |
| **Should Have** (MVP+) | Multi-hop relay, store-and-forward, identity verification (QR), mesh status dashboard, auto-reconnection, battery optimization |
| **Could Have** (Stage 2) | Group messaging, disappearing messages, power modes, mesh visualization, read receipts, message search |
| **Won't Have** (Future) | File sharing, voice messages, voice calls, location sharing, channels/broadcasts, custom themes |

### Feature Dependencies

```
Identity Setup ──► BLE Discovery ──► 1:1 Messaging
                   WiFi Discovery ──┘      │
                                           ▼
                                   E2E Encryption
                                           │
                                           ▼
                               Message Persistence
                                           │
                              ┌────────────┼────────────┐
                              ▼            ▼            ▼
                       Message Status  Multi-Hop   Background
                                       Relay       Mesh
                                           │
                                           ▼
                                   Store-and-Forward
                                           │
                                           ▼
                                   Group Messaging
```

---

*📎 Related Documents: [MRD](MRD.md) · [BRD](BRD.md) · [SRD](SRD.md) · [AGENTS](../AGENTS.md)*
