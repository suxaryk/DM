# 📊 Market Requirements Document (MRD) — DM

> **DM** — Offline-first P2P mesh network messenger for emergency & disaster scenarios.

**Version:** 1.0
**Date:** 2026-02-17
**Status:** Draft

---

## Table of Contents

- [1. Executive Summary](#1-executive-summary)
- [2. Market Opportunity](#2-market-opportunity)
- [3. Target Customer Segments](#3-target-customer-segments)
- [4. Customer Personas](#4-customer-personas)
- [5. Competitive Landscape](#5-competitive-landscape)
- [6. Customer Pain Points & Needs](#6-customer-pain-points--needs)
- [7. Market Size Estimation](#7-market-size-estimation)
- [8. Market Trends](#8-market-trends)
- [9. Success Metrics](#9-success-metrics)

---

## 1. Executive Summary

Communication infrastructure is the first casualty of disasters. Cell towers fail, internet links go down, and centralized messaging platforms become unreachable precisely when communication is most critical. **DM** addresses this gap by providing a **fully offline, peer-to-peer mesh messaging** application that requires zero internet infrastructure.

DM uses **Bluetooth Low Energy (BLE)** and **WiFi Direct** to form ad-hoc mesh networks between nearby devices, enabling multi-hop message relay across distances far beyond a single device's radio range. With **end-to-end encryption** and **open-source transparency**, DM serves disaster responders, remote communities, privacy-conscious users, and anyone operating in connectivity-challenged environments.

---

## 2. Market Opportunity

### 2.1 Disaster Response & Emergency Communication

- **363 natural disasters** recorded globally per year on average (CRED/EM-DAT)
- Cellular infrastructure failure occurs in **60-80%** of major disasters
- First responders consistently cite communication failure as a top operational challenge
- Government agencies increasingly mandate redundant communication capabilities

### 2.2 Remote & Off-Grid Areas

- **2.6 billion people** lack reliable internet access (ITU 2025)
- Rural and frontier communities, mining operations, maritime, and expedition teams need peer-to-peer communication
- Emerging markets with unreliable infrastructure represent massive adoption potential

### 2.3 Privacy & Sovereignty Market

- Growing demand for communication tools free from centralized surveillance
- **Post-Snowden, post-Pegasus** awareness drives adoption of decentralized tools
- Activists, journalists, and human rights workers in authoritarian regions need censorship-resistant messaging
- Open-source + E2E encryption + no server = strong privacy proposition

### 2.4 Event & Venue Communication

- Large events (festivals, conferences, protests) overwhelm cellular capacity
- Temporary mesh networks provide reliable local communication without infrastructure
- Indoor venues (stadiums, convention centers) have poor cellular coverage

---

## 3. Target Customer Segments

| Segment | Priority | Size | Willingness to Adopt |
|---------|----------|------|---------------------|
| **Disaster Response Organizations** | 🔴 High | Medium | High — critical need, budget available |
| **Remote/Off-Grid Communities** | 🔴 High | Large | Medium — need is clear, tech literacy varies |
| **Privacy-Conscious Users** | 🟡 Medium | Large | High — actively seeking alternatives |
| **Outdoor & Adventure** | 🟡 Medium | Medium | Medium — existing hardware solutions compete |
| **Event Organizers & Attendees** | 🟢 Low | Large | Low — temporary need, high convenience bar |
| **Military & Government** | 🟢 Low | Small | Low — strict procurement, certification required |

### Primary Segments (MVP Focus)

1. **Disaster Responders** — NGOs, Red Cross/Crescent, FEMA teams, volunteer SAR groups
2. **Remote Communities** — Villages, field research stations, expedition teams

### Secondary Segments (Post-MVP)

3. **Privacy Advocates** — Activists, journalists, security researchers
4. **Outdoor Enthusiasts** — Hikers, climbers, off-road groups

---

## 4. Customer Personas

### 🧑‍🚒 Persona 1: Sarah — Disaster Response Coordinator

| Attribute | Detail |
|-----------|--------|
| **Age** | 38 |
| **Role** | Field Coordinator, International NGO |
| **Tech Level** | Moderate — uses standard apps, not a developer |
| **Devices** | Android phone (mid-range), sometimes a tablet |
| **Context** | Deployed to disaster zones 4-6 times per year |
| **Pain Points** | Cell towers down for days; current radios are bulky, expensive, and voice-only; no way to send text updates or coordinate via phone |
| **Need** | Reliable text messaging between team members within a 1-2 km radius, works immediately without setup, encrypted for beneficiary data |
| **Quote** | *"When the earthquake hit, we had 30 people on the ground and no way to coordinate except shouting distance. Our sat phone had one channel."* |

### 🌍 Persona 2: Miguel — Remote Village Teacher

| Attribute | Detail |
|-----------|--------|
| **Age** | 29 |
| **Role** | Teacher and community liaison in a rural village |
| **Tech Level** | Basic — uses WhatsApp when he visits town |
| **Devices** | Budget Android phone (2-3 years old) |
| **Context** | Village has no cell coverage; nearest tower is 15 km away |
| **Pain Points** | Cannot communicate with neighboring villages or health clinic except by walking; SMS doesn't work |
| **Need** | Simple messaging that works between phones in the village and potentially reaches the next village via relay |
| **Quote** | *"If someone is sick, I have to walk two hours to reach the clinic. If I could send a message…"* |

### 🔒 Persona 3: Aisha — Investigative Journalist

| Attribute | Detail |
|-----------|--------|
| **Age** | 34 |
| **Role** | Journalist covering sensitive political topics |
| **Tech Level** | High — uses Signal, Tor, VPNs |
| **Devices** | Recent Android flagship |
| **Context** | Works in a country with internet shutdowns during protests |
| **Pain Points** | During shutdowns, Signal/Telegram stop working; needs to communicate with sources and editors |
| **Need** | Messaging that works during internet blackouts, E2E encrypted, leaves no server-side trace, open source for trust |
| **Quote** | *"When they shut down the internet, we go dark. My sources can't reach me and I can't file stories."* |

---

## 5. Competitive Landscape

### 5.1 Direct Competitors

| Product | Type | Mesh Tech | Encryption | Open Source | Platforms | Strengths | Weaknesses |
|---------|------|-----------|------------|-------------|-----------|-----------|------------|
| **Briar** | App | WiFi/BLE/Tor | E2E (Bramble) | ✅ Yes (GPL) | Android only | Strong privacy, Tor integration | No iOS, poor UX, limited range, small mesh |
| **Bridgefy** | App/SDK | BLE mesh | E2E (Signal) | ❌ No | Android, iOS | Cross-platform, SDK for developers | Proprietary, past security vulnerabilities, reliability issues |
| **GoTenna** | Hardware + App | Radio (900MHz) | E2E | ❌ Partial | Android, iOS | Long range (6+ km), proven in field | Requires separate hardware ($), proprietary, limited messaging |
| **Meshtastic** | Hardware + App | LoRa radio | Encrypted | ✅ Yes | Android, iOS, Web | Very long range (km+), active community | Requires LoRa hardware, very low bandwidth, not phone-native |
| **Serval Mesh** | App | WiFi | Partial | ✅ Yes | Android | Academic research backing | Abandoned/inactive, poor UX, WiFi only |

### 5.2 Indirect Competitors

| Product | Overlap | Differentiation from DM |
|---------|---------|------------------------|
| **Signal** | E2E encrypted messaging | Requires internet; no mesh capability |
| **FireChat** | Mesh messaging concept | Discontinued; was proprietary; poor encryption |
| **Two-way Radios** | Off-grid communication | Voice only; no text; expensive; licensed spectrum |
| **Satellite Messengers (Garmin inReach)** | Off-grid text | Subscription fees; single device; no mesh; slow |

### 5.3 DM's Competitive Positioning

```
                    High Range
                        │
          GoTenna ◆     │     ◆ Meshtastic
       (hardware req.)  │   (hardware req.)
                        │
  ──────────────────────┼────────────────────── Phone-Native
                        │
              Briar ◆   │   ◆ DM (target position)
         (Android only) │  (cross-platform, better UX,
                        │   larger mesh, open source)
                        │
             Bridgefy ◆ │
          (proprietary) │
                        │
                    Low Range
```

**DM's differentiators:**

1. **Phone-native** — No additional hardware required
2. **Cross-platform** — Android first, iOS second (Briar is Android-only)
3. **Open source** — Full transparency (Bridgefy is proprietary)
4. **Large-scale mesh** — Designed for 100-1000 nodes (Briar struggles beyond ~10)
5. **Modern UX** — Clean, intuitive interface (Briar's UX is dated)
6. **Dual transport** — BLE + WiFi Direct for range and throughput flexibility

---

## 6. Customer Pain Points & Needs

### 6.1 Critical Pain Points

| # | Pain Point | Severity | Segments Affected |
|---|-----------|----------|-------------------|
| P1 | **No communication when infrastructure fails** | 🔴 Critical | Disaster, Remote, Journalist |
| P2 | **Existing mesh solutions require extra hardware** | 🟠 High | All |
| P3 | **Briar/alternatives are Android-only or proprietary** | 🟠 High | All cross-platform users |
| P4 | **Current mesh apps don't scale beyond small groups** | 🟠 High | Disaster (large teams) |
| P5 | **Complex setup/pairing processes** | 🟡 Medium | Remote (low tech literacy) |
| P6 | **No encryption or broken encryption in alternatives** | 🟡 Medium | Privacy, Journalist |
| P7 | **Poor battery life in always-on mesh mode** | 🟡 Medium | All (field conditions) |

### 6.2 Core Needs

| # | Need | Priority | Derived From |
|---|------|----------|-------------|
| N1 | Send/receive text messages with zero internet | 🔴 Must Have | P1 |
| N2 | Works on existing smartphones (no hardware) | 🔴 Must Have | P2 |
| N3 | Automatic peer discovery and mesh formation | 🔴 Must Have | P5 |
| N4 | End-to-end encryption by default | 🔴 Must Have | P6 |
| N5 | Multi-hop message relay (extend range) | 🟠 Should Have | P1, P4 |
| N6 | Scale to 100+ nodes in a single mesh | 🟠 Should Have | P4 |
| N7 | Cross-platform (Android + iOS) | 🟠 Should Have | P3 |
| N8 | Battery-efficient operation | 🟡 Nice to Have (MVP) | P7 |
| N9 | Store-and-forward for offline recipients | 🟡 Nice to Have (MVP) | P1 |

---

## 7. Market Size Estimation

### 7.1 Total Addressable Market (TAM)

| Segment | Population | Est. Smartphone Penetration | Addressable Users |
|---------|-----------|---------------------------|-------------------|
| Disaster-affected populations (annual) | ~160M | 60% | ~96M |
| People without reliable internet | ~2.6B | 35% | ~910M |
| Privacy-conscious messenger users | ~500M | 95% | ~475M |
| **Total (deduplicated estimate)** | | | **~1.0B users** |

### 7.2 Serviceable Addressable Market (SAM)

Filtered by: Android users + awareness + willingness to install a new app

| Segment | SAM Estimate |
|---------|-------------|
| Disaster response teams & affected communities | ~5M |
| Remote communities actively seeking solutions | ~20M |
| Privacy users open to mesh alternatives | ~10M |
| **Total SAM** | **~35M users** |

### 7.3 Serviceable Obtainable Market (SOM) — 3 Year Target

| Year | Target Users | Basis |
|------|-------------|-------|
| Year 1 | 10,000 | Early adopters, OSS community, disaster response pilots |
| Year 2 | 100,000 | NGO partnerships, word-of-mouth, community growth |
| Year 3 | 500,000 | iOS launch, media coverage, organic growth |

> **Note:** As a free, open-source project, "market size" reflects **adoption potential** rather than revenue opportunity. Monetization (if any) would come through enterprise support, custom deployments, or grants.

---

## 8. Market Trends

### 📈 Favorable Trends

1. **Increasing disaster frequency** — Climate change drives more frequent and severe natural disasters
2. **BLE 5.x improvements** — Longer range, higher throughput, better mesh support in modern chipsets
3. **WiFi Direct maturity** — Better OS-level support and stability
4. **Decentralization movement** — Growing distrust of centralized platforms (post-Twitter/X, Telegram bans)
5. **Internet shutdown frequency** — 283 internet shutdowns in 39 countries (2023), trending upward
6. **Open-source trust** — Increasing preference for auditable, open-source security tools
7. **Smartphone ubiquity** — Even low-income populations increasingly have BLE-capable smartphones

### 📉 Challenges

1. **Platform restrictions** — iOS limits background BLE/WiFi Direct capabilities
2. **BLE range limitations** — Practical range of 30-100m requires dense node population
3. **User education** — Mesh networking concept is unfamiliar to most users
4. **Chicken-and-egg problem** — Mesh value increases with users, but early adoption is low-value
5. **App store policies** — Potential scrutiny for tools that bypass internet infrastructure

---

## 9. Success Metrics

### 9.1 Adoption Metrics

| Metric | Year 1 Target | Year 3 Target |
|--------|--------------|--------------|
| Total installs | 25,000 | 1,000,000 |
| Monthly active users (MAU) | 10,000 | 500,000 |
| GitHub stars | 1,000 | 10,000 |
| Contributing developers | 20 | 100 |

### 9.2 Product Metrics

| Metric | Target |
|--------|--------|
| Message delivery rate (within mesh) | ≥95% |
| Time to first message (onboarding → send) | <2 minutes |
| App crash rate | <1% |
| Average mesh join time | <30 seconds |

### 9.3 Impact Metrics

| Metric | Target |
|--------|--------|
| Disaster deployments (real-world use) | ≥3 in Year 1 |
| NGO/organization partnerships | ≥5 in Year 1 |
| Countries with active users | ≥10 in Year 1 |
| Academic citations / research usage | ≥5 in Year 2 |

### 9.4 Community Metrics

| Metric | Target |
|--------|--------|
| Open issues resolution time (median) | <7 days |
| PR review turnaround | <48 hours |
| Community forum / Discord members | 500+ Year 1 |
| Documentation completeness | 100% public API coverage |

---

*📎 Related Documents: [BRD](BRD.md) · [PRD](PRD.md) · [SRD](SRD.md) · [AGENTS](../AGENTS.md)*
