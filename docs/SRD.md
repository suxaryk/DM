# 🔧 Software Requirements Document (SRD) — DM

> **DM** — Offline-first P2P mesh network messenger for emergency & disaster scenarios.

**Version:** 1.0
**Date:** 2026-02-17
**Status:** Draft

---

## Table of Contents

- [1. System Architecture](#1-system-architecture)
- [2. Mesh Networking Protocol](#2-mesh-networking-protocol)
- [3. E2E Encryption Specification](#3-e2e-encryption-specification)
- [4. BLE Transport Layer](#4-ble-transport-layer)
- [5. WiFi Direct Transport Layer](#5-wifi-direct-transport-layer)
- [6. Data Models & Message Formats](#6-data-models--message-formats)
- [7. Storage Architecture](#7-storage-architecture)
- [8. Platform Channel API Specifications](#8-platform-channel-api-specifications)
- [9. Performance Requirements](#9-performance-requirements)
- [10. Security Threat Model](#10-security-threat-model)

---

## 1. System Architecture

### 1.1 High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        Flutter / Dart                           │
│  ┌───────────┐  ┌────────────┐  ┌───────────┐  ┌───────────┐  │
│  │    UI      │  │   State    │  │  Crypto   │  │  Storage  │  │
│  │  Layer     │  │  Managmt   │  │  Service  │  │  Service  │  │
│  │ (Widgets)  │  │ (Riverpod) │  │           │  │           │  │
│  └─────┬─────┘  └─────┬──────┘  └─────┬─────┘  └─────┬─────┘  │
│        │              │               │               │        │
│  ┌─────┴──────────────┴───────────────┴───────────────┴─────┐  │
│  │                   Core Services Layer                     │  │
│  │  ┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐ │  │
│  │  │ Message  │  │  Mesh    │  │  Peer    │  │  Key     │ │  │
│  │  │ Service  │  │  Router  │  │  Manager │  │  Manager │ │  │
│  │  └──────────┘  └──────────┘  └──────────┘  └──────────┘ │  │
│  └──────────────────────┬───────────────────────────────────┘  │
│                         │                                      │
│  ┌──────────────────────┴───────────────────────────────────┐  │
│  │                Transport Abstraction Layer                │  │
│  │               (Unified transport interface)               │  │
│  └──────────┬───────────────────────────────┬───────────────┘  │
│             │         Platform Channels      │                 │
├─────────────┼────────────────────────────────┼─────────────────┤
│             ▼                                ▼                 │
│  ┌──────────────────┐            ┌──────────────────┐          │
│  │   BLE Transport  │            │ WiFi Direct      │          │
│  │   (Native)       │            │ Transport        │          │
│  │                  │            │ (Native)         │          │
│  │  Android: Kotlin │            │ Android: Kotlin  │          │
│  │  iOS: Swift      │            │ iOS: Swift       │          │
│  └──────────────────┘            └──────────────────┘          │
│                        Native Layer                            │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 Layer Responsibilities

| Layer | Language | Responsibility |
|-------|----------|----------------|
| **UI Layer** | Dart (Flutter) | Widgets, screens, user interaction, theming |
| **State Management** | Dart (Riverpod) | Application state, reactive updates, dependency injection |
| **Core Services** | Dart | Business logic: messaging, routing, peer management, key management |
| **Crypto Service** | Dart + FFI | Encryption/decryption, key generation, Signal Protocol operations |
| **Storage Service** | Dart | Local persistence, message store, contact store, key store |
| **Transport Abstraction** | Dart | Unified interface for BLE and WiFi Direct transports |
| **Platform Channels** | Dart ↔ Kotlin/Swift | Bridge between Flutter and native platform APIs |
| **BLE Transport** | Kotlin / Swift | Native BLE scanning, advertising, GATT server/client |
| **WiFi Direct Transport** | Kotlin / Swift | Native WiFi P2P discovery, connection, socket communication |

### 1.3 Component Diagram

```
┌─────────────────────────────────────────────────┐
│                  Core Services                   │
│                                                  │
│  MessageService ──► MeshRouter ──► TransportMgr │
│       │                │               │         │
│       ▼                ▼               ▼         │
│  CryptoService    PeerManager    BleTransport    │
│       │                │         WifiTransport   │
│       ▼                ▼                         │
│  KeyManager       PeerStore                      │
│       │                │                         │
│       ▼                ▼                         │
│  ┌──────────────────────────┐                   │
│  │    StorageService         │                   │
│  │  (SQLite / Hive)         │                   │
│  └──────────────────────────┘                   │
└─────────────────────────────────────────────────┘
```

### 1.4 Key Design Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Framework** | Flutter + Dart | Cross-platform UI, single codebase, strong ecosystem |
| **State management** | Riverpod | Compile-safe, testable, no BuildContext dependency for services |
| **Native bridge** | Platform Channels (MethodChannel + EventChannel) | Flutter's standard mechanism; stable, well-documented |
| **Serialization** | Protocol Buffers (protobuf) | Compact binary format; schema evolution; language-agnostic |
| **Local storage** | SQLite via Drift | Relational queries, mature, reliable, good Flutter support |
| **Crypto library** | libsignal-protocol-dart (or FFI to libsignal-client) | Proven Signal Protocol implementation; well-audited |
| **Dependency injection** | Riverpod providers | Already using Riverpod for state; consistent DI approach |

---

## 2. Mesh Networking Protocol

### 2.1 Protocol Overview

DM uses a custom lightweight mesh protocol called **DMP (DM Protocol)** designed for resource-constrained mobile devices communicating over BLE and WiFi Direct.

```
┌─────────────────────────────────────────────┐
│            DMP Protocol Stack               │
├─────────────────────────────────────────────┤
│  Application Layer   │ Messages, Acks, Keys │
├──────────────────────┼──────────────────────┤
│  Routing Layer       │ Route Discovery,     │
│                      │ Forwarding, TTL      │
├──────────────────────┼──────────────────────┤
│  Mesh Layer          │ Peer Discovery,      │
│                      │ Link Management      │
├──────────────────────┼──────────────────────┤
│  Transport Layer     │ BLE GATT / WiFi      │
│                      │ Direct Sockets       │
└──────────────────────┴──────────────────────┘
```

### 2.2 Node Discovery

#### Discovery Process

```
  Node A                    Node B
    │                          │
    │  BLE Advertisement       │
    │  (DM Service UUID)       │
    ├─────────────────────────►│
    │                          │
    │  BLE Scan Response       │
    │◄─────────────────────────┤
    │                          │
    │  GATT Connect            │
    ├─────────────────────────►│
    │                          │
    │  Exchange NodeInfo       │
    │◄────────────────────────►│
    │                          │
    │  Established Peer Link   │
    │◄═══════════════════════►│
```

#### NodeInfo Exchange

```protobuf
message NodeInfo {
  bytes   node_id    = 1;  // 32-byte unique node identifier (public key hash)
  string  display_name = 2;  // Human-readable name
  bytes   public_key = 3;  // X25519 public key for key exchange
  uint32  protocol_version = 4;  // DMP version number
  uint32  capabilities = 5;  // Bitfield: BLE, WiFi Direct, relay-willing
  uint64  timestamp  = 6;  // Local clock timestamp
}
```

#### Discovery Parameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| BLE scan interval | 10 seconds (normal) / 30 seconds (power-save) | Configurable |
| BLE advertising interval | 100ms (discoverable) / 1000ms (background) | OS-dependent |
| Peer timeout | 5 minutes without heartbeat | Configurable |
| Heartbeat interval | 60 seconds | Lightweight keepalive |
| Max direct peers (BLE) | 7 | BLE peripheral connection limit |
| Max direct peers (WiFi) | 5 | WiFi Direct group limit |

### 2.3 Routing Algorithm

DMP uses a **reactive distance-vector routing** approach inspired by AODV (Ad hoc On-Demand Distance Vector), adapted for mobile mesh:

#### Route Discovery

```
Source (A) wants to reach Destination (D), no known route:

A ──RREQ──► B ──RREQ──► C ──RREQ──► D
                                       │
A ◄──RREP── B ◄──RREP── C ◄──RREP───┘

RREQ = Route Request (flooded)
RREP = Route Reply (unicast back along reverse path)
```

#### Route Request (RREQ) Message

```protobuf
message RouteRequest {
  bytes   request_id   = 1;  // Unique ID to prevent duplicate processing
  bytes   source_id    = 2;  // Originating node
  bytes   dest_id      = 3;  // Target node
  uint32  hop_count    = 4;  // Incremented at each hop
  uint32  max_hops     = 5;  // TTL (default: 5)
  uint64  sequence_num = 6;  // Source's sequence number (freshness)
}
```

#### Route Reply (RREP) Message

```protobuf
message RouteReply {
  bytes   request_id   = 1;  // Matches the RREQ
  bytes   source_id    = 2;  // Original requester
  bytes   dest_id      = 3;  // Responding node (destination)
  uint32  hop_count    = 4;  // Hops from dest back to source
  uint64  sequence_num = 5;  // Destination's sequence number
  uint32  route_lifetime = 6;  // Seconds until route expires
}
```

#### Routing Table Entry

```protobuf
message RouteEntry {
  bytes   dest_id       = 1;  // Destination node
  bytes   next_hop_id   = 2;  // Next hop to reach destination
  uint32  hop_count     = 3;  // Distance in hops
  uint64  sequence_num  = 4;  // Latest known sequence number
  uint64  expiry_time   = 5;  // When this route expires
  bool    is_valid      = 6;  // Route validity flag
}
```

#### Routing Parameters

| Parameter | Value | Notes |
|-----------|-------|-------|
| Max hop count | 5 | Prevents excessive flooding |
| Route lifetime | 300 seconds | Routes expire and must be re-discovered |
| RREQ retry interval | 2 seconds | Exponential backoff, max 3 retries |
| RREQ dedup window | 30 seconds | Ignore duplicate RREQs within window |
| Sequence number | Monotonically increasing per node | Ensures route freshness |

### 2.4 Message Forwarding

```
┌───────────────────────────────────────────────────────┐
│                 Message Forwarding Logic               │
│                                                        │
│  receive(packet):                                      │
│    if packet.dest_id == my_id:                        │
│      deliver_to_application(packet)                    │
│      send_ack(packet)                                  │
│    else if packet.ttl > 0:                            │
│      route = lookup_route(packet.dest_id)             │
│      if route exists and route.is_valid:              │
│        packet.ttl -= 1                                │
│        forward(packet, route.next_hop_id)             │
│      else:                                            │
│        initiate_route_discovery(packet.dest_id)       │
│        buffer_packet(packet)  // send after discovery │
│    else:                                              │
│      drop(packet)  // TTL expired                     │
└───────────────────────────────────────────────────────┘
```

### 2.5 Message Deduplication

Every message carries a unique `message_id` (UUIDv4). Each node maintains a **seen-message cache** (bounded LRU, max 10,000 entries, 1-hour TTL). Messages already in the cache are silently dropped.

```protobuf
message SeenCacheEntry {
  bytes   message_id = 1;
  uint64  first_seen = 2;  // Timestamp
}
```

### 2.6 Network Scalability (100-1000 Nodes)

| Strategy | Description |
|----------|-------------|
| **Scoped flooding** | RREQ flood limited by max_hops (5); prevents network-wide storms |
| **Route caching** | Intermediate nodes cache routes learned from forwarded RREPs |
| **Jitter** | Random delay (0-100ms) before rebroadcasting to reduce collisions |
| **Passive listening** | Nodes learn routes by overhearing forwarded traffic |
| **Cluster hints** | Future: hierarchical routing for very large meshes (500+) |

---

## 3. E2E Encryption Specification

### 3.1 Cryptographic Primitives

| Function | Algorithm | Library |
|----------|-----------|---------|
| Key agreement | X25519 (Curve25519 ECDH) | libsignal / cryptography |
| Message encryption | AES-256-GCM | dart:crypto / BoringSSL (FFI) |
| Message authentication | HMAC-SHA256 (within GCM) | Included in AES-GCM |
| Key derivation | HKDF-SHA256 | libsignal |
| Digital signatures | Ed25519 | libsignal |
| Hashing | SHA-256 | dart:crypto |
| Random generation | OS CSPRNG | dart:math (secure) / platform |

### 3.2 Signal Protocol Adaptation

DM adapts the **Signal Protocol** (Double Ratchet + X3DH) for mesh networking:

#### Key Exchange — Extended Triple Diffie-Hellman (X3DH)

**Standard X3DH** requires a server to store pre-keys. In DM's mesh context, pre-keys are exchanged **directly during peer discovery** or **stored-and-forwarded** via relay nodes.

```
Alice (initiator)                    Bob (responder)
─────────────────                    ────────────────
Identity Key (IK_A)                  Identity Key (IK_B)
Ephemeral Key (EK_A)                 Signed Pre-Key (SPK_B)
                                     One-Time Pre-Key (OPK_B) [optional]

Alice computes:
  DH1 = DH(IK_A, SPK_B)
  DH2 = DH(EK_A, IK_B)
  DH3 = DH(EK_A, SPK_B)
  DH4 = DH(EK_A, OPK_B)  [if available]

  SK = HKDF(DH1 || DH2 || DH3 || DH4)

Bob computes the same SK using his private keys.
```

**Mesh Adaptation:**
- Pre-keys are exchanged during the **NodeInfo exchange** at discovery time
- If Bob is not directly reachable, Alice can request Bob's pre-key bundle via multi-hop relay
- Pre-key bundles are **signed** by the identity key to prevent tampering during relay

#### Double Ratchet

After X3DH establishes a shared secret, all subsequent messages use the **Double Ratchet** algorithm:

```
Message N:
  ┌─────────────────────────────────────┐
  │  Symmetric Ratchet Step             │
  │  Chain Key(N) → Message Key(N)      │
  │              → Chain Key(N+1)       │
  │                                     │
  │  Every new DH exchange:             │
  │  DH Ratchet Step                    │
  │  New root key + new chain key       │
  └─────────────────────────────────────┘
```

| Property | Guarantee |
|----------|-----------|
| **Forward secrecy** | Compromised keys cannot decrypt past messages |
| **Post-compromise security** | New DH ratchet restores security after key compromise |
| **Message key derivation** | Each message uses a unique key |
| **Out-of-order tolerance** | Skipped message keys are cached (max 1000) for late arrival |

### 3.3 Key Storage

| Key Type | Storage Location | Protection |
|----------|-----------------|------------|
| Identity key pair | Android Keystore / iOS Keychain | Hardware-backed where available |
| Session keys (ratchet state) | Encrypted SQLite | AES-256 with key from Keystore |
| Pre-key bundles | Encrypted SQLite | Same as session keys |
| Message keys (skipped) | Encrypted SQLite, auto-expiring | Deleted after use or 7-day TTL |

### 3.4 Encrypted Message Format

```protobuf
message EncryptedEnvelope {
  bytes   sender_id       = 1;  // Public node ID (not encrypted — needed for routing)
  bytes   recipient_id    = 2;  // Public node ID (not encrypted — needed for routing)
  bytes   message_id      = 3;  // UUIDv4 (not encrypted — needed for dedup)
  uint32  protocol_version = 4;

  // Signal Protocol header (needed by recipient to decrypt)
  bytes   ratchet_public_key = 5;  // Current DH ratchet public key
  uint32  previous_chain_length = 6;
  uint32  message_number   = 7;

  // Encrypted payload (AES-256-GCM)
  bytes   ciphertext       = 8;  // Encrypted MessagePayload
  bytes   nonce            = 9;  // 12-byte GCM nonce
  bytes   auth_tag         = 10; // 16-byte GCM authentication tag

  // Routing metadata
  uint32  ttl              = 11; // Remaining hop count
  uint64  timestamp        = 12; // Send timestamp (for TTL expiry)
}

message MessagePayload {
  // This is what gets encrypted inside ciphertext
  string  text             = 1;  // Message text content
  uint64  sent_at          = 2;  // Sender's local timestamp
  bytes   reply_to_id      = 3;  // Optional: message ID being replied to
  MessageType type         = 4;  // TEXT, ACK, DELIVERY_RECEIPT, KEY_REQUEST, etc.
}

enum MessageType {
  TEXT              = 0;
  DELIVERY_ACK      = 1;
  READ_RECEIPT      = 2;
  KEY_EXCHANGE      = 3;
  KEY_REQUEST       = 4;
  PEER_HEARTBEAT    = 5;
}
```

### 3.5 Metadata Minimization

| Field | Visible to Relays? | Purpose |
|-------|-------------------|---------|
| sender_id | ✅ Yes | Routing |
| recipient_id | ✅ Yes | Routing |
| message_id | ✅ Yes | Deduplication |
| ttl | ✅ Yes | Hop limit |
| ciphertext | ❌ No | Encrypted content |
| text | ❌ No | Inside ciphertext |
| sent_at | ❌ No | Inside ciphertext |

> ⚠️ **Known limitation:** Relay nodes can observe sender/recipient IDs and message timing. This is inherent to mesh routing. Future versions may explore onion-routing-style layered encryption to mitigate traffic analysis.

---

## 4. BLE Transport Layer

### 4.1 BLE Architecture

```
┌──────────────────────────────────────────────────────┐
│                  DM BLE Transport                     │
│                                                       │
│  ┌─────────────┐        ┌─────────────────────────┐  │
│  │  Scanner     │        │  GATT Server             │  │
│  │  (Central)   │        │  (Peripheral)            │  │
│  │              │        │                          │  │
│  │  Discovers   │        │  DM Service              │  │
│  │  peers       │        │  ├─ NodeInfo Char (R)    │  │
│  │              │        │  ├─ TX Char (W)          │  │
│  └──────┬──────┘        │  ├─ RX Char (N)          │  │
│         │               │  └─ MTU Char (R)         │  │
│         ▼               └─────────────────────────┘  │
│  ┌─────────────┐                                     │
│  │  GATT Client │                                     │
│  │  (connects   │                                     │
│  │   to peers)  │                                     │
│  └─────────────┘                                     │
└──────────────────────────────────────────────────────┘
```

### 4.2 BLE Service Definition

| Component | UUID | Description |
|-----------|------|-------------|
| **DM Service** | `0000dm01-0000-1000-8000-00805f9b34fb` | Primary service for DM mesh |
| **NodeInfo Characteristic** | `0000dm02-...` | Read: returns this node's NodeInfo (protobuf) |
| **TX Characteristic** | `0000dm03-...` | Write: send data TO this node |
| **RX Characteristic** | `0000dm04-...` | Notify: receive data FROM this node |
| **MTU Characteristic** | `0000dm05-...` | Read: negotiated MTU size |

### 4.3 BLE Connection Flow

```
Scanner (Central)                    Advertiser (Peripheral)
─────────────────                    ───────────────────────
     │                                        │
     │  ◄── BLE Advertisement (DM Service UUID)│
     │       Scan Response (node_id prefix)    │
     │                                        │
     │  GATT Connect ──────────────────────►  │
     │                                        │
     │  Discover Services ─────────────────►  │
     │  ◄── Service List (DM Service found)   │
     │                                        │
     │  Read NodeInfo Char ────────────────►  │
     │  ◄── NodeInfo (protobuf bytes)         │
     │                                        │
     │  Request MTU (512) ─────────────────►  │
     │  ◄── MTU Response (negotiated)         │
     │                                        │
     │  Enable Notifications (RX Char) ────►  │
     │  ◄── Confirmation                      │
     │                                        │
     │  ══════ Connection Established ══════  │
     │                                        │
     │  Write TX Char (send message) ──────►  │
     │  ◄── Notification on RX Char (reply)   │
```

### 4.4 BLE Data Chunking

BLE has limited MTU (typically 20-512 bytes after negotiation). Large messages must be chunked:

```protobuf
message BleChunk {
  bytes   transfer_id = 1;  // Groups chunks for one logical message
  uint32  chunk_index = 2;  // 0-based chunk sequence number
  uint32  total_chunks = 3; // Total number of chunks
  bytes   data        = 4;  // Chunk payload (max MTU - overhead)
  bytes   checksum    = 5;  // CRC32 of this chunk's data
}
```

| Parameter | Value |
|-----------|-------|
| Default MTU request | 512 bytes |
| Minimum supported MTU | 23 bytes (BLE default) |
| Chunk overhead | ~20 bytes (protobuf headers) |
| Max payload per chunk | MTU - 3 (ATT header) - overhead |
| Transfer timeout | 30 seconds |
| Missing chunk retry | 3 attempts, 2-second interval |

### 4.5 BLE Platform Constraints

| Constraint | Android | iOS |
|-----------|---------|-----|
| Max connections (central) | ~7 (device-dependent) | ~7 |
| Max connections (peripheral) | ~7 | ~7 |
| Background scanning | Allowed (with foreground service) | Limited (opportunistic) |
| Background advertising | Allowed | Allowed (reduced rate) |
| MTU negotiation | Up to 517 | Up to 512 |
| BLE 5.x Long Range (Coded PHY) | Supported on some devices | iPhone 14+ |
| Simultaneous central + peripheral | ✅ Yes | ✅ Yes |

---

## 5. WiFi Direct Transport Layer

### 5.1 WiFi Direct Architecture

```
┌──────────────────────────────────────────────────────┐
│               DM WiFi Direct Transport                │
│                                                       │
│  ┌───────────────┐       ┌───────────────────────┐   │
│  │  Service       │       │  Group Owner (GO)     │   │
│  │  Discovery     │       │  ┌─────────────────┐  │   │
│  │  (DNS-SD)      │       │  │  TCP Server     │  │   │
│  │                │       │  │  Port: 42069    │  │   │
│  │  Discovers     │       │  │                 │  │   │
│  │  DM peers      │       │  │  Handles peer   │  │   │
│  └───────┬───────┘       │  │  connections    │  │   │
│          │               │  └─────────────────┘  │   │
│          ▼               └───────────────────────┘   │
│  ┌───────────────┐                                    │
│  │  Group Client  │                                    │
│  │  (connects to  │                                    │
│  │   GO's TCP)    │                                    │
│  └───────────────┘                                    │
└──────────────────────────────────────────────────────┘
```

### 5.2 WiFi Direct Service Discovery

| Parameter | Value |
|-----------|-------|
| Service type | `_dm_mesh._tcp` |
| Service name | Node's `node_id` (hex-encoded, first 16 chars) |
| TXT record: `proto_ver` | DMP protocol version |
| TXT record: `pub_key` | First 32 bytes of public key (Base64) |
| TXT record: `name` | Display name (truncated to 63 chars) |
| Discovery interval | 15 seconds |

### 5.3 WiFi Direct Connection Flow

```
Device A (Client)                    Device B (Group Owner)
─────────────────                    ──────────────────────
     │                                        │
     │  ◄── DNS-SD Service Broadcast          │
     │       (_dm_mesh._tcp)                  │
     │                                        │
     │  WiFi Direct Connect Request ───────►  │
     │  ◄── Group Formed (GO negotiation)     │
     │                                        │
     │  TCP Connect (GO_IP:42069) ──────────► │
     │  ◄── TCP Accept                        │
     │                                        │
     │  NodeInfo Exchange (protobuf) ────────►│
     │  ◄── NodeInfo Response                 │
     │                                        │
     │  ══════ Connection Established ══════  │
     │                                        │
     │  Send Message (length-prefixed) ─────► │
     │  ◄── Receive Message                   │
```

### 5.4 WiFi Direct Data Framing

WiFi Direct uses TCP sockets, so a simple length-prefixed framing protocol is used:

```
┌──────────┬──────────┬─────────────────────┐
│ Length   │ Type     │ Payload             │
│ (4 bytes)│ (1 byte) │ (variable)          │
│ uint32   │ uint8    │ protobuf bytes      │
└──────────┴──────────┴─────────────────────┘

Type values:
  0x01 = NodeInfo
  0x02 = MeshMessage (EncryptedEnvelope)
  0x03 = RouteRequest
  0x04 = RouteReply
  0x05 = Heartbeat
  0x06 = Disconnect
```

### 5.5 WiFi Direct Platform Constraints

| Constraint | Android | iOS |
|-----------|---------|-----|
| API | WifiP2pManager | MultipeerConnectivity (not true WiFi Direct) |
| Group size | Up to ~8 peers | Up to ~8 peers |
| Background operation | Limited (requires foreground service) | Very limited |
| GO negotiation | Automatic or forced | Abstracted by MPC |
| IP assignment | DHCP by GO (192.168.49.x) | Abstracted |
| Requires WiFi off? | No (concurrent WiFi since Android 10) | No |

### 5.6 Transport Selection Strategy

```
┌─────────────────────────────────────────────┐
│        Transport Manager Decision Logic      │
│                                              │
│  For each peer connection:                   │
│                                              │
│  1. Try BLE first (lower power, ubiquitous) │
│  2. If data > 4KB or latency-sensitive:     │
│     → Establish WiFi Direct alongside BLE   │
│  3. Use BLE for:                            │
│     - Discovery & heartbeats                │
│     - Small messages (< 4KB)                │
│     - Background mesh maintenance           │
│  4. Use WiFi Direct for:                    │
│     - Large data transfers                  │
│     - High-throughput scenarios             │
│     - When BLE is congested                 │
│  5. Both transports active simultaneously   │
│     where possible                          │
└─────────────────────────────────────────────┘
```

---

## 6. Data Models & Message Formats

### 6.1 Core Data Models

#### Peer

```dart
class Peer {
  final String nodeId;         // 32-byte hex string (SHA-256 of public key)
  final String displayName;
  final Uint8List publicKey;   // X25519 public key
  final PeerStatus status;     // online, reachable, offline, unknown
  final TransportType transport; // ble, wifiDirect, both
  final int hopCount;          // 0 = direct, 1+ = relay
  final DateTime lastSeen;
  final DateTime firstSeen;
}

enum PeerStatus { online, reachable, offline, unknown }
enum TransportType { ble, wifiDirect, both }
```

#### Message

```dart
class Message {
  final String messageId;      // UUIDv4
  final String senderId;       // Sender's nodeId
  final String recipientId;    // Recipient's nodeId
  final String text;           // Plaintext content (decrypted)
  final DateTime sentAt;       // Sender's local timestamp
  final DateTime? receivedAt;  // Recipient's local timestamp
  final MessageStatus status;  // queued, sending, sent, delivered, failed
  final MessageType type;      // text, ack, receipt, keyExchange
  final String? replyToId;     // Optional reply reference
}

enum MessageStatus { queued, sending, sent, delivered, read, failed }
```

#### Conversation

```dart
class Conversation {
  final String peerId;         // The other peer's nodeId
  final Message? lastMessage;  // Most recent message
  final int unreadCount;
  final DateTime updatedAt;
  final EncryptionState encryptionState; // pending, established, error
}

enum EncryptionState { pending, established, error }
```

### 6.2 Wire Protocol Message Format

All over-the-wire messages use protobuf for serialization:

```protobuf
syntax = "proto3";

package dm.protocol;

// Top-level mesh packet — everything on the wire is this
message MeshPacket {
  PacketType type = 1;
  bytes      payload = 2;  // Serialized inner message based on type

  enum PacketType {
    ENCRYPTED_MESSAGE = 0;
    ROUTE_REQUEST     = 1;
    ROUTE_REPLY       = 2;
    NODE_INFO         = 3;
    HEARTBEAT         = 4;
    ACK               = 5;
  }
}

// Heartbeat — lightweight keepalive
message Heartbeat {
  bytes   node_id     = 1;
  uint64  timestamp   = 2;
  uint32  peer_count  = 3;  // Number of known peers (helps gauge mesh size)
  uint32  battery_pct = 4;  // Battery percentage (for relay priority decisions)
}

// Delivery acknowledgment
message DeliveryAck {
  bytes  message_id     = 1;  // ID of the message being acknowledged
  bytes  recipient_id   = 2;  // Node confirming delivery
  uint64 received_at    = 3;
}
```

---

## 7. Storage Architecture

### 7.1 Storage Overview

```
┌──────────────────────────────────────────────────┐
│                 Storage Layer                     │
│                                                   │
│  ┌─────────────────┐   ┌──────────────────────┐  │
│  │  SQLite (Drift)  │   │  Secure Storage      │  │
│  │                  │   │                      │  │
│  │  • Messages      │   │  • Identity keys     │  │
│  │  • Peers         │   │  • Session keys      │  │
│  │  • Conversations │   │  • Pre-key bundles   │  │
│  │  • Routing cache │   │                      │  │
│  │  • Seen messages │   │  (Android Keystore / │  │
│  │                  │   │   iOS Keychain)       │  │
│  └─────────────────┘   └──────────────────────┘  │
│                                                   │
│  ┌──────────────────────────────────────────────┐ │
│  │  In-Memory Caches                            │ │
│  │                                              │ │
│  │  • Routing table (active routes)             │ │
│  │  • Seen-message dedup cache (LRU, 10K)       │ │
│  │  • Pending message queue                     │ │
│  │  • Active peer connections                   │ │
│  └──────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### 7.2 SQLite Schema

```sql
-- Peers table
CREATE TABLE peers (
  node_id       TEXT PRIMARY KEY,       -- 32-byte hex
  display_name  TEXT NOT NULL,
  public_key    BLOB NOT NULL,          -- X25519 public key
  status        INTEGER NOT NULL DEFAULT 3, -- PeerStatus enum
  transport     INTEGER NOT NULL DEFAULT 0,
  hop_count     INTEGER NOT NULL DEFAULT 0,
  first_seen    INTEGER NOT NULL,       -- Unix timestamp ms
  last_seen     INTEGER NOT NULL,       -- Unix timestamp ms
  is_blocked    INTEGER NOT NULL DEFAULT 0
);

-- Messages table
CREATE TABLE messages (
  message_id    TEXT PRIMARY KEY,       -- UUIDv4
  sender_id     TEXT NOT NULL,
  recipient_id  TEXT NOT NULL,
  text          TEXT,                   -- Decrypted plaintext (NULL for non-text types)
  type          INTEGER NOT NULL DEFAULT 0, -- MessageType enum
  status        INTEGER NOT NULL DEFAULT 0, -- MessageStatus enum
  sent_at       INTEGER NOT NULL,       -- Unix timestamp ms
  received_at   INTEGER,                -- Unix timestamp ms
  reply_to_id   TEXT,                   -- Optional reply reference
  created_at    INTEGER NOT NULL,       -- Local insert time

  FOREIGN KEY (sender_id) REFERENCES peers(node_id),
  FOREIGN KEY (recipient_id) REFERENCES peers(node_id)
);

CREATE INDEX idx_messages_conversation
  ON messages(sender_id, recipient_id, sent_at DESC);

CREATE INDEX idx_messages_status
  ON messages(status) WHERE status < 3; -- Index only unsettled messages

-- Conversations (materialized view / denormalized)
CREATE TABLE conversations (
  peer_id        TEXT PRIMARY KEY,
  last_message_id TEXT,
  last_message_at INTEGER,
  unread_count   INTEGER NOT NULL DEFAULT 0,
  encryption_state INTEGER NOT NULL DEFAULT 0,
  updated_at     INTEGER NOT NULL,

  FOREIGN KEY (peer_id) REFERENCES peers(node_id),
  FOREIGN KEY (last_message_id) REFERENCES messages(message_id)
);

-- Seen message cache (deduplication, persisted for crash recovery)
CREATE TABLE seen_messages (
  message_id    TEXT PRIMARY KEY,
  first_seen    INTEGER NOT NULL       -- Unix timestamp ms
);

-- Auto-cleanup: delete seen_messages older than 1 hour
-- (Triggered by application on startup and periodically)

-- Route cache (optional persistence for faster cold start)
CREATE TABLE route_cache (
  dest_id       TEXT PRIMARY KEY,
  next_hop_id   TEXT NOT NULL,
  hop_count     INTEGER NOT NULL,
  sequence_num  INTEGER NOT NULL,
  expiry_time   INTEGER NOT NULL,

  FOREIGN KEY (dest_id) REFERENCES peers(node_id),
  FOREIGN KEY (next_hop_id) REFERENCES peers(node_id)
);
```

### 7.3 Storage Constraints

| Constraint | Limit | Action When Exceeded |
|-----------|-------|---------------------|
| Max messages per conversation | 10,000 | Archive oldest to compressed blob |
| Max total messages | 100,000 | Archive oldest conversations |
| Seen-message cache (in-memory) | 10,000 entries | LRU eviction |
| Seen-message cache (SQLite) | 1-hour TTL | Periodic cleanup |
| Route cache entries | 1,000 | LRU eviction |
| Database size target | < 50 MB | Compression + archival |

### 7.4 Offline-First Principles

| Principle | Implementation |
|-----------|---------------|
| **Local-first writes** | All messages written to SQLite immediately, then sent over mesh |
| **Optimistic UI** | Message appears in chat instantly with "sending" status |
| **Conflict resolution** | Last-write-wins with vector clocks for multi-path delivery |
| **No server sync** | Data exists only on device; no cloud backup (by design) |
| **Crash recovery** | SQLite WAL mode ensures no data loss on unexpected termination |
| **Export/import** | Future: encrypted backup to file for device migration |

---

## 8. Platform Channel API Specifications

### 8.1 Channel Architecture

```
Flutter (Dart)                        Native (Kotlin/Swift)
──────────────                        ────────────────────
                    MethodChannel
BleTransport  ◄──────────────────►  BleNativePlugin
                  'dm/ble'

                    MethodChannel
WifiTransport ◄──────────────────►  WifiDirectNativePlugin
                  'dm/wifi_direct'

                    EventChannel
BleEvents     ◄──────────────────   BleEventStream
                  'dm/ble/events'

                    EventChannel
WifiEvents    ◄──────────────────   WifiDirectEventStream
                  'dm/wifi_direct/events'
```

### 8.2 BLE MethodChannel API (`dm/ble`)

| Method | Arguments | Returns | Description |
|--------|-----------|---------|-------------|
| `initialize` | `{}` | `bool` | Initialize BLE adapter, check permissions |
| `startScanning` | `{interval: int}` | `bool` | Begin BLE scan for DM service UUID |
| `stopScanning` | `{}` | `bool` | Stop BLE scan |
| `startAdvertising` | `{nodeInfo: bytes}` | `bool` | Begin advertising as peripheral |
| `stopAdvertising` | `{}` | `bool` | Stop advertising |
| `connectToPeer` | `{deviceId: string}` | `bool` | Establish GATT connection |
| `disconnectPeer` | `{deviceId: string}` | `bool` | Close GATT connection |
| `sendData` | `{deviceId: string, data: bytes}` | `bool` | Write data to peer's TX characteristic |
| `readNodeInfo` | `{deviceId: string}` | `bytes` | Read peer's NodeInfo characteristic |
| `requestMtu` | `{deviceId: string, mtu: int}` | `int` | Negotiate MTU, returns actual MTU |
| `getConnectedPeers` | `{}` | `List<string>` | List currently connected device IDs |
| `isAvailable` | `{}` | `bool` | Check if BLE hardware is available |
| `getState` | `{}` | `string` | BLE adapter state (on/off/unauthorized) |

### 8.3 BLE EventChannel API (`dm/ble/events`)

```dart
// Events streamed from native to Dart
sealed class BleEvent {
  factory BleEvent.fromMap(Map<String, dynamic> map);
}

class PeerDiscovered extends BleEvent {
  final String deviceId;
  final String deviceName;
  final int rssi;
  final Uint8List serviceData;
}

class PeerConnected extends BleEvent {
  final String deviceId;
  final int mtu;
}

class PeerDisconnected extends BleEvent {
  final String deviceId;
  final int reason;  // Disconnect reason code
}

class DataReceived extends BleEvent {
  final String deviceId;
  final Uint8List data;
}

class BleStateChanged extends BleEvent {
  final String state;  // 'on', 'off', 'unauthorized', 'unsupported'
}

class BleError extends BleEvent {
  final String code;
  final String message;
}
```

### 8.4 WiFi Direct MethodChannel API (`dm/wifi_direct`)

| Method | Arguments | Returns | Description |
|--------|-----------|---------|-------------|
| `initialize` | `{}` | `bool` | Initialize WiFi P2P framework |
| `startDiscovery` | `{serviceType: string}` | `bool` | Begin DNS-SD service discovery |
| `stopDiscovery` | `{}` | `bool` | Stop service discovery |
| `registerService` | `{name: string, port: int, txtRecords: map}` | `bool` | Register DNS-SD service |
| `unregisterService` | `{}` | `bool` | Unregister service |
| `connectToPeer` | `{deviceAddress: string}` | `bool` | Initiate WiFi Direct connection |
| `disconnectPeer` | `{deviceAddress: string}` | `bool` | Disconnect from peer |
| `sendData` | `{address: string, port: int, data: bytes}` | `bool` | Send data over TCP socket |
| `getGroupInfo` | `{}` | `Map` | Current WiFi Direct group info |
| `isAvailable` | `{}` | `bool` | Check WiFi Direct support |

### 8.5 WiFi Direct EventChannel API (`dm/wifi_direct/events`)

```dart
sealed class WifiDirectEvent {
  factory WifiDirectEvent.fromMap(Map<String, dynamic> map);
}

class ServiceDiscovered extends WifiDirectEvent {
  final String deviceAddress;
  final String serviceName;
  final Map<String, String> txtRecords;
}

class ConnectionChanged extends WifiDirectEvent {
  final bool isConnected;
  final bool isGroupOwner;
  final String? groupOwnerAddress;
}

class PeerConnected extends WifiDirectEvent {
  final String deviceAddress;
  final String ipAddress;
  final int port;
}

class PeerDisconnected extends WifiDirectEvent {
  final String deviceAddress;
}

class DataReceived extends WifiDirectEvent {
  final String fromAddress;
  final Uint8List data;
}

class WifiDirectError extends WifiDirectEvent {
  final String code;
  final String message;
}
```

---

## 9. Performance Requirements

### 9.1 Latency Budgets

| Operation | Budget | Breakdown |
|-----------|--------|-----------|
| **1-hop message (BLE)** | < 500ms | Encrypt: 5ms, Serialize: 2ms, BLE TX: 200-400ms, Deserialize: 2ms, Decrypt: 5ms |
| **1-hop message (WiFi Direct)** | < 200ms | Encrypt: 5ms, Serialize: 2ms, TCP TX: 50-100ms, Deserialize: 2ms, Decrypt: 5ms |
| **3-hop message** | < 2s | 3× single-hop + routing decisions |
| **5-hop message** | < 5s | 5× single-hop + routing decisions |
| **Peer discovery** | < 30s | BLE scan cycle + service discovery |
| **Key exchange (X3DH)** | < 100ms | Crypto operations only |
| **App cold start** | < 3s | DB init + BLE init + first scan |

### 9.2 Throughput

| Metric | Target |
|--------|--------|
| Messages per minute (single peer, BLE) | ≥ 10 |
| Messages per minute (single peer, WiFi Direct) | ≥ 60 |
| Concurrent conversations | ≥ 20 |
| Total mesh message throughput | ≥ 50 msg/min (whole mesh) |

### 9.3 Memory

| Component | Budget |
|-----------|--------|
| App total RAM (foreground) | < 100 MB |
| App total RAM (background) | < 50 MB |
| Routing table (1000 nodes) | < 1 MB |
| Seen-message cache | < 2 MB |
| Message queue (pending) | < 5 MB |

### 9.4 Battery

| Mode | Drain Rate | Mechanism |
|------|-----------|-----------|
| **Active messaging** | < 10%/hr | Full BLE + WiFi Direct active |
| **Normal mesh participation** | < 5%/hr | Periodic scan (10s) + advertising |
| **Power saving** | < 2%/hr | Reduced scan (30s) + low-duty advertising |
| **Background (Android)** | < 3%/hr | Foreground service + periodic scan |

### 9.5 Storage

| Data Type | Growth Rate | Retention |
|-----------|------------|-----------|
| Messages (text) | ~1 KB/message | Indefinite (local) |
| Routing cache | ~100 bytes/route | 5-minute expiry |
| Seen-message cache | ~40 bytes/entry | 1-hour expiry |
| Session keys | ~2 KB/peer | Until session reset |
| Database total | ~50 MB target | Archival at threshold |

### 9.6 Scalability Targets

| Metric | Target | Notes |
|--------|--------|-------|
| Mesh size (tested) | 100 nodes | Simulation-validated |
| Mesh size (designed for) | 1,000 nodes | Protocol supports, needs field validation |
| Messages in-flight (mesh) | 500 concurrent | Across all relay paths |
| Route table entries per node | 1,000 | Maximum routes cached |
| Peer churn rate | 10 nodes/minute join/leave | Without mesh instability |

---

## 10. Security Threat Model

### 10.1 Threat Actors

| Actor | Capability | Motivation |
|-------|-----------|------------|
| **Passive Eavesdropper** | Sniffs BLE/WiFi radio traffic within range | Surveillance, intelligence gathering |
| **Malicious Relay Node** | Runs modified DM app; participates in mesh | Read messages, disrupt communication, track users |
| **Physical Device Access** | Has temporary or permanent access to a device | Extract messages, keys, contacts |
| **Network-Level Attacker** | Controls multiple nodes in the mesh | Traffic analysis, Sybil attacks, routing manipulation |
| **Platform-Level Attacker** | Exploits OS or hardware vulnerabilities | Key extraction, app data access |

### 10.2 STRIDE Threat Analysis

| Threat | Category | Target | Severity | Mitigation |
|--------|----------|--------|----------|------------|
| **T1: Message interception** | Information Disclosure | Messages in transit | 🔴 Critical | E2E encryption (AES-256-GCM); relay nodes see only ciphertext |
| **T2: Message tampering** | Tampering | Messages in transit | 🔴 Critical | GCM authentication tag; any modification detected and rejected |
| **T3: Identity spoofing** | Spoofing | Peer identity | 🔴 Critical | Ed25519 signed NodeInfo; identity = public key hash |
| **T4: Message replay** | Replay/Spoofing | Mesh protocol | 🟠 High | Sequence numbers + seen-message dedup cache |
| **T5: Key compromise** | Information Disclosure | Encryption keys | 🟠 High | Forward secrecy (Double Ratchet); Android Keystore for long-term keys |
| **T6: Traffic analysis** | Information Disclosure | Communication patterns | 🟡 Medium | Limited by mesh architecture; future: padding, timing obfuscation |
| **T7: Sybil attack** | Elevation of Privilege | Routing | 🟡 Medium | Proof-of-proximity (BLE RSSI); rate limiting on route announcements |
| **T8: Routing manipulation** | Tampering | Route tables | 🟡 Medium | Sequence numbers prevent stale routes; route validation |
| **T9: Denial of service** | Denial of Service | Mesh availability | 🟡 Medium | Rate limiting per peer; connection limits; blacklisting |
| **T10: Physical extraction** | Information Disclosure | Local data | 🟡 Medium | Encrypted database; Android Keystore; panic wipe feature (future) |

### 10.3 Security Controls

| Control | Protects Against | Implementation |
|---------|-----------------|----------------|
| **E2E Encryption** | T1, T2 | Signal Protocol (X3DH + Double Ratchet + AES-256-GCM) |
| **Identity Binding** | T3 | node_id = SHA-256(public_key); Ed25519 signed announcements |
| **Forward Secrecy** | T5 | DH ratchet step on every message exchange |
| **Message Authentication** | T2, T4 | GCM auth tag + sequence numbers |
| **Deduplication** | T4, T9 | Seen-message LRU cache with message_id |
| **Rate Limiting** | T9 | Max messages per peer per minute; max connections |
| **Key Storage** | T10 | Android Keystore (hardware-backed) / iOS Secure Enclave |
| **Database Encryption** | T10 | SQLCipher or application-layer encryption of sensitive fields |
| **Peer Verification** | T3, T7 | QR code / safety number comparison (out-of-band verification) |
| **Route Validation** | T8 | Sequence number freshness checks; max hop limit |

### 10.4 Security Boundaries

```
┌─────────────────────────────────────────────────────────┐
│                    Trust Boundary 1                       │
│                  (Device / App Sandbox)                   │
│                                                          │
│  ┌──────────────────────────────────────────────────┐   │
│  │              Trust Boundary 2                     │   │
│  │            (Encrypted Storage)                    │   │
│  │                                                   │   │
│  │  Identity Keys │ Session Keys │ Decrypted Msgs   │   │
│  └──────────────────────────────────────────────────┘   │
│                                                          │
│  App Logic │ Routing │ UI                                │
│                                                          │
├──────────────────────────────────────────────────────────┤
│                    Trust Boundary 3                       │
│                (Radio Interface / Air)                    │
│                                                          │
│  Only EncryptedEnvelope + routing metadata crosses this  │
│  Relay nodes are UNTRUSTED                               │
└──────────────────────────────────────────────────────────┘
```

### 10.5 Cryptographic Assumptions

| Assumption | Risk if Broken |
|-----------|----------------|
| X25519 ECDH is secure | Key agreement compromise → all sessions compromised |
| AES-256-GCM is secure | Message confidentiality and integrity lost |
| SHA-256 is collision-resistant | node_id collisions → identity confusion |
| Ed25519 signatures are unforgeable | Identity spoofing possible |
| OS CSPRNG provides sufficient entropy | Weak keys → cryptographic failure |
| Android Keystore / iOS Keychain is secure | Long-term key extraction |

### 10.6 Known Limitations & Accepted Risks

| Limitation | Risk Level | Justification |
|-----------|-----------|---------------|
| **Metadata visible to relays** (sender_id, recipient_id) | 🟡 Medium | Required for routing; onion routing too complex for MVP |
| **No perfect forward secrecy for first message** | 🟢 Low | X3DH provides partial FS; full FS after first reply |
| **BLE RSSI-based proximity is spoofable** | 🟡 Medium | Used as heuristic, not security guarantee |
| **No protection against compromised OS** | 🟡 Medium | Out of scope; standard for all mobile apps |
| **Clock skew affects TTL accuracy** | 🟢 Low | TTL is best-effort; no security dependency on timestamps |
| **No anonymity guarantees** | 🟡 Medium | DM provides encryption, not anonymity; future consideration |

---

*📎 Related Documents: [MRD](MRD.md) · [BRD](BRD.md) · [PRD](PRD.md) · [AGENTS](../AGENTS.md)*
