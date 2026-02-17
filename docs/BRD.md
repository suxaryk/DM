# 📋 Business Requirements Document (BRD) — DM

> **DM** — Offline-first P2P mesh network messenger for emergency & disaster scenarios.

**Version:** 1.0
**Date:** 2026-02-17
**Status:** Draft

---

## Table of Contents

- [1. Project Vision & Mission](#1-project-vision--mission)
- [2. Business Goals](#2-business-goals)
- [3. Open-Source Strategy & Licensing](#3-open-source-strategy--licensing)
- [4. Stakeholder Analysis](#4-stakeholder-analysis)
- [5. Success Criteria & KPIs](#5-success-criteria--kpis)
- [6. Risk Analysis](#6-risk-analysis)
- [7. Roadmap & Phases](#7-roadmap--phases)
- [8. Resource Requirements](#8-resource-requirements)
- [9. Constraints & Assumptions](#9-constraints--assumptions)

---

## 1. Project Vision & Mission

### 🌟 Vision

> **A world where communication never fails — even when everything else does.**

### 🎯 Mission

> Build a free, open-source, offline-first mesh messenger that empowers anyone with a smartphone to communicate without internet infrastructure, ensuring privacy, resilience, and accessibility for all.

### Core Principles

| Principle | Description |
|-----------|-------------|
| **Offline-First** | The app must be fully functional with zero internet connectivity |
| **Privacy by Design** | E2E encryption is mandatory, not optional; no data leaves the mesh |
| **Open Source** | Complete transparency — every line of code is auditable |
| **Accessibility** | Must work on low-end devices, for low-tech-literacy users |
| **Resilience** | Must degrade gracefully under adverse conditions (low battery, few nodes, interference) |

---

## 2. Business Goals

### 2.1 Primary Goals

| # | Goal | Timeline | Measurement |
|---|------|----------|-------------|
| G1 | **Ship a working Android MVP** with text messaging over BLE/WiFi Direct mesh | 6 months | App published on F-Droid + GitHub releases |
| G2 | **Build an active open-source community** around the project | 12 months | 20+ contributors, 1000+ GitHub stars |
| G3 | **Prove real-world viability** through disaster response or field deployments | 12 months | ≥3 documented real-world deployments |
| G4 | **Launch iOS version** to achieve cross-platform coverage | 18 months | iOS app published on TestFlight / App Store |
| G5 | **Establish DM as the go-to open-source mesh messenger** | 24 months | Top search result for "open source mesh messenger" |

### 2.2 Secondary Goals

| # | Goal | Timeline |
|---|------|----------|
| G6 | Secure grant funding from humanitarian/tech-for-good organizations | 12 months |
| G7 | Partner with ≥2 NGOs for field testing and feedback | 9 months |
| G8 | Achieve independent security audit of the encryption implementation | 18 months |
| G9 | Build a mesh simulation/testing framework usable by the research community | 12 months |

---

## 3. Open-Source Strategy & Licensing

### 3.1 License Decision

| Option | License | Pros | Cons |
|--------|---------|------|------|
| **Option A** | **GPL-3.0** | Strong copyleft ensures derivatives stay open; aligns with Briar precedent | May deter corporate contributions; incompatible with some libraries |
| **Option B** | **Apache-2.0** | Permissive; attracts corporate contributors; patent grant included | Allows proprietary forks; less community protection |
| **Option C** | **MPL-2.0** | File-level copyleft; balances openness and corporate friendliness | Less well-known; complex compliance |
| ✅ **Recommended** | **GPL-3.0** | Best fit for a security/privacy tool — ensures all derivatives remain open source and auditable | — |

> **Rationale:** For a security-critical communication tool, code auditability is paramount. GPL-3.0 ensures that any fork or derivative must also be open source, maintaining the trust chain. This aligns with peer projects (Briar, Signal server components) and the values of the target user base.

### 3.2 Open-Source Community Strategy

| Phase | Activities |
|-------|-----------|
| **Foundation** (Months 1-3) | Public repository, CONTRIBUTING.md, Code of Conduct, issue templates, CI/CD |
| **Growth** (Months 3-9) | "Good first issue" labels, developer documentation, Discord/Matrix community, blog posts |
| **Maturity** (Months 9-18) | Governance model (benevolent dictator → maintainer council), plugin/extension API, regular releases |
| **Sustainability** (Months 18+) | Grant applications, sponsor programs, organizational adoption support |

### 3.3 Contribution Model

- **Core maintainers** — Project founders + trusted long-term contributors (merge rights)
- **Contributors** — Anyone who submits PRs (reviewed by maintainers)
- **Community** — Bug reporters, documentation writers, translators, testers
- **CLA:** Not required — GPL-3.0 inbound=outbound licensing

---

## 4. Stakeholder Analysis

### 4.1 Internal Stakeholders

| Stakeholder | Role | Interest | Influence |
|------------|------|----------|-----------|
| **Project Founder(s)** | Vision, architecture, lead development | 🔴 High | 🔴 High |
| **Core Contributors** | Development, code review, mentoring | 🔴 High | 🟠 Medium |
| **Community Contributors** | Feature PRs, bug fixes, translations | 🟡 Medium | 🟢 Low |

### 4.2 External Stakeholders

| Stakeholder | Role | Interest | Influence |
|------------|------|----------|-----------|
| **End Users (Disaster Responders)** | Primary users in the field | 🔴 High | 🟠 Medium |
| **End Users (General Public)** | Daily or situational use | 🟡 Medium | 🟢 Low |
| **NGOs & Humanitarian Orgs** | Deployment partners, funding sources | 🔴 High | 🔴 High |
| **Security Researchers** | Audit, vulnerability disclosure, trust | 🟠 Medium | 🟠 Medium |
| **Academic Researchers** | Mesh networking research, citations | 🟡 Medium | 🟢 Low |
| **Grant Organizations** | Funding (e.g., NLnet, OTF, Mozilla) | 🟠 Medium | 🔴 High |
| **App Stores (Google Play, F-Droid)** | Distribution, policy compliance | 🟢 Low | 🔴 High |

### 4.3 Stakeholder Communication Plan

| Stakeholder | Channel | Frequency |
|------------|---------|-----------|
| Core team | Discord/Matrix + GitHub | Daily |
| Contributors | GitHub issues/PRs + Discord | As needed |
| NGO partners | Email + quarterly calls | Monthly |
| End users | In-app feedback + community forum | Ongoing |
| Security researchers | security@dm-mesh.org + advisories | As needed |
| Public | Blog + social media | Bi-weekly |

---

## 5. Success Criteria & KPIs

### 5.1 MVP Success Criteria (Must achieve ALL)

| # | Criterion | Measurement |
|---|-----------|-------------|
| SC1 | Two Android devices can exchange text messages via BLE with no internet | Functional test pass |
| SC2 | Messages are E2E encrypted and keys are exchanged securely | Security review pass |
| SC3 | Multi-hop relay works across ≥3 devices | Integration test pass |
| SC4 | App functions on Android API 26+ (Android 8.0 Oreo and above) | Device compatibility test |
| SC5 | App is published and installable from F-Droid or GitHub releases | Distribution verification |

### 5.2 Key Performance Indicators

| Category | KPI | Target | Cadence |
|----------|-----|--------|---------|
| **Adoption** | Monthly Active Users | 10K (Y1) | Monthly |
| **Adoption** | GitHub Stars | 1K (Y1) | Monthly |
| **Quality** | Crash-free rate | ≥99% | Weekly |
| **Quality** | Message delivery rate (in-mesh) | ≥95% | Weekly |
| **Performance** | Message latency (single hop) | <500ms | Per release |
| **Performance** | Battery drain (idle mesh mode) | <5%/hr | Per release |
| **Community** | Open PRs from external contributors | ≥5/month | Monthly |
| **Community** | Issue response time (median) | <48 hours | Monthly |
| **Impact** | Real-world deployments documented | ≥3 (Y1) | Quarterly |

---

## 6. Risk Analysis

### 6.1 Risk Register

| # | Risk | Probability | Impact | Severity | Mitigation |
|---|------|------------|--------|----------|------------|
| R1 | **iOS BLE/WiFi Direct restrictions** prevent full functionality | 🟠 High | 🔴 High | 🔴 Critical | Research iOS limitations early; design protocol to work within constraints; engage Apple developer forums |
| R2 | **BLE range too short** for practical mesh in disaster zones | 🟠 High | 🟠 High | 🔴 Critical | WiFi Direct fallback for longer range; dense relay strategy; explore BLE 5.x long-range mode |
| R3 | **Encryption implementation vulnerability** | 🟡 Medium | 🔴 High | 🔴 Critical | Use well-vetted libraries (libsignal); pursue independent security audit; bug bounty program |
| R4 | **Low adoption / chicken-and-egg problem** | 🟠 High | 🟠 High | 🟠 High | Partner with NGOs for group deployments; pre-disaster training; offline-capable single device utility |
| R5 | **Battery drain too high** for field use | 🟡 Medium | 🟠 High | 🟠 High | Aggressive power optimization; adaptive duty cycling; user-configurable power modes |
| R6 | **App store rejection** due to mesh networking capabilities | 🟢 Low | 🟠 High | 🟡 Medium | F-Droid as primary distribution; comply with Google Play policies; sideloading instructions |
| R7 | **Contributor burnout / project abandonment** | 🟡 Medium | 🟠 High | 🟠 High | Sustainable pace; multiple maintainers; governance model; grant funding for core developers |
| R8 | **Fragmented Android BLE implementations** across manufacturers | 🟠 High | 🟡 Medium | 🟡 Medium | Extensive device testing matrix; graceful degradation; community-reported compatibility database |
| R9 | **Protocol scalability issues** at 100+ nodes | 🟡 Medium | 🟡 Medium | 🟡 Medium | Simulation testing before field deployment; hierarchical routing; cluster-based topology |
| R10 | **Legal/regulatory issues** in certain countries | 🟢 Low | 🟡 Medium | 🟢 Low | Legal review; transparent operation (not trying to hide); comply with local regulations |

### 6.2 Risk Response Matrix

| Response Type | Risks |
|--------------|-------|
| **Mitigate** | R1, R2, R3, R5, R8, R9 |
| **Transfer** | R3 (independent audit), R6 (F-Droid distribution) |
| **Accept** | R4 (inherent to new product), R10 (low probability) |
| **Avoid** | R7 (governance + funding strategy) |

---

## 7. Roadmap & Phases

### 📍 Phase 0: Foundation (Months 1-2)

| Deliverable | Description |
|-------------|-------------|
| Project setup | Repository, CI/CD, contributing guidelines, code of conduct |
| Architecture design | System architecture, protocol specification, security design |
| Technology validation | BLE/WiFi Direct proof-of-concept on Android |
| Documentation | MRD, BRD, PRD, SRD completed and reviewed |

### 📍 Phase 1: Android MVP (Months 2-6)

| Deliverable | Description |
|-------------|-------------|
| BLE transport layer | Device discovery, connection management, data transfer |
| WiFi Direct transport layer | Peer discovery, group formation, data transfer |
| Mesh routing | Multi-hop message relay, route discovery, deduplication |
| E2E encryption | Key exchange, message encryption/decryption, key management |
| Core messaging | 1:1 text messaging, message status (sent/delivered/read) |
| Local storage | Message persistence, contact management, offline-first sync |
| Basic UI | Chat screen, contact list, mesh status indicator, onboarding flow |
| Testing | Unit tests, integration tests, 3-device mesh test |
| Distribution | F-Droid package, GitHub releases, APK sideloading |

### 📍 Phase 2: Hardening & Growth (Months 6-12)

| Deliverable | Description |
|-------------|-------------|
| Group messaging | Multi-party chats with group E2E encryption |
| Store-and-forward | Relay messages for offline nodes, TTL-based expiry |
| Battery optimization | Adaptive duty cycling, power profiles |
| Network resilience | Partition handling, node churn recovery, route repair |
| Field testing | NGO partnership deployments, user feedback collection |
| Community building | Contributor onboarding, documentation, Discord community |
| Security audit | Independent review of encryption and protocol |

### 📍 Phase 3: iOS & Cross-Platform (Months 12-18)

| Deliverable | Description |
|-------------|-------------|
| iOS BLE implementation | CoreBluetooth integration, background mode handling |
| iOS WiFi Direct / MPC | MultipeerConnectivity framework integration |
| Cross-platform mesh | Android ↔ iOS interoperability testing |
| iOS UI polish | Platform-specific UX adjustments |
| App Store submission | Apple review process, compliance |

### 📍 Phase 4: Advanced Features (Months 18-24+)

| Deliverable | Description |
|-------------|-------------|
| File/image sharing | Media transfer over mesh (compressed, chunked) |
| Voice messages | Audio recording and mesh-optimized transmission |
| Location sharing | GPS-based position sharing for SAR scenarios |
| Emergency broadcast | One-to-many emergency alerts with priority routing |
| Mesh visualization | Real-time network topology view |
| Plugin system | Extension API for custom functionality |

---

## 8. Resource Requirements

### 8.1 Development Resources

| Role | Count | Phase | Notes |
|------|-------|-------|-------|
| Lead Developer (Flutter/Dart) | 1 | All | Project founder; full-time equivalent |
| Native Android Developer (Kotlin) | 1 | Phase 1+ | BLE/WiFi Direct platform channels |
| Native iOS Developer (Swift) | 1 | Phase 3+ | CoreBluetooth/MPC platform channels |
| Security/Crypto Specialist | 0.5 | Phase 1-2 | Protocol review, encryption implementation |
| UX/UI Designer | 0.5 | Phase 1+ | Wireframes, design system, user testing |
| Community Contributors | 5-20 | Phase 2+ | Bug fixes, features, translations |

### 8.2 Infrastructure Resources

| Resource | Cost | Notes |
|----------|------|-------|
| GitHub (repo, CI/CD, issues) | Free | Open source tier |
| CI/CD (GitHub Actions) | Free | Open source tier |
| Test devices (Android) | ~$500-1000 | 5-10 devices across manufacturers |
| Test devices (iOS) | ~$500-1000 | iPhone SE, iPhone 12+, iPad |
| Apple Developer Program | $99/year | Required for iOS distribution |
| Domain + hosting (docs/blog) | ~$50/year | GitHub Pages or similar |
| Discord / Matrix server | Free | Community communication |

### 8.3 Funding Strategy

| Source | Target Amount | Timeline |
|--------|-------------|----------|
| Self-funded / volunteer | $0 | Months 1-6 |
| NLnet Foundation grant | €50K-100K | Months 3-6 (application) |
| Open Technology Fund | $50K-200K | Months 6-12 (application) |
| GitHub Sponsors | Variable | Months 6+ |
| Mozilla MOSS grant | $10K-50K | Months 6-12 |

---

## 9. Constraints & Assumptions

### 9.1 Constraints

| # | Constraint | Impact |
|---|-----------|--------|
| C1 | **No internet dependency** — Core functionality must work completely offline | Eliminates server-based solutions, push notifications, cloud sync |
| C2 | **BLE range: 30-100m practical** | Requires dense node deployment or WiFi Direct supplement |
| C3 | **iOS background BLE limitations** | iOS may not support continuous background mesh participation |
| C4 | **No budget initially** | Must leverage free tools, volunteer effort, and grants |
| C5 | **Single developer initially** | Scope must be realistic for one full-time developer + community |
| C6 | **Must support Android 8.0+** (API 26) | Cannot use the latest Android APIs exclusively |

### 9.2 Assumptions

| # | Assumption | Risk if Invalid |
|---|-----------|----------------|
| A1 | Target users have BLE 4.2+ capable Android phones | App won't function on older devices |
| A2 | Flutter platform channels can efficiently bridge to native BLE/WiFi APIs | Performance bottleneck; may need fully native implementation |
| A3 | Open-source community will contribute after MVP launch | Slower development; higher maintainer burden |
| A4 | NGOs will be willing to pilot-test with their teams | Harder to validate real-world viability |
| A5 | BLE + WiFi Direct is sufficient for practical mesh (no custom hardware needed) | May need hardware accessory strategy |
| A6 | GPL-3.0 license won't deter key contributors | May need to reconsider licensing |

---

*📎 Related Documents: [MRD](MRD.md) · [PRD](PRD.md) · [SRD](SRD.md) · [AGENTS](../AGENTS.md)*
