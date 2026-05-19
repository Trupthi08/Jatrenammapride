# Future Scope — Jatre-Namma

Roadmap for evolving the MVP into a **production-grade smart tourism and event-operations platform**. Items are ordered roughly by dependency and impact.

---

## Near term (stabilize MVP)

| Initiative | Description | Depends on |
|------------|-------------|------------|
| **Firebase Authentication** | Committee login; tourist optional anonymous auth | Firebase Auth |
| **Security rules** | Role-based Firestore/Storage rules; remove open writes | Auth + custom claims |
| **CI build & release** | GitHub Actions: `assembleDebug`, lint, signed release artifact | Keystore secrets |
| **Firestore indexes & monitoring** | Composite indexes, Crashlytics, Performance | Firebase console |
| **Cloud Functions fan-out** | On `events`/`announcements` write → FCM to topics | Functions, FCM topics |

---

## Multilingual support

- **Kannada + English** (primary fair regions) via `strings.xml` locales (`values-kn`).
- Runtime language toggle in Settings.
- Admin content: optional localized `title_kn` / `message_kn` fields or separate documents.
- **Impact:** Broader accessibility for rural fair visitors.

---

## AI tourist assistant

- On-device or cloud **Gemini** integration for natural-language questions:
  - “What is live now?”
  - “Where is the nearest food stall?”
  - “Is there a weather alert?”
- Ground responses in **Firestore events/announcements** (RAG-style) to reduce hallucination.
- **Guardrails:** emergency queries escalate to helpline UI.

---

## Navigation & map integration

- **Turn-by-turn** or “you are here” on fair map using Google Maps SDK.
- GeoJSON zones matching `mapZone` on events and stalls.
- BLE beacons or QR waypoints for dense crowds (optional).
- Indoor/outdoor hybrid for temple fair layouts.

---

## QR-based entry management

- Committee-generated **QR passes** per gate or per event session.
- Scanner app mode for volunteers (validate against Firestore ticket doc).
- Fraud-resistant signed payloads or short-lived tokens.

---

## Ticketing integration

- Free RSVP or paid tiers (UPI / Razorpay).
- Capacity limits per programme.
- Waitlist and check-in counts synced to admin dashboard.

---

## Crowd analytics

- Aggregate anonymous **check-in pings** or gate counters.
- Heatmaps by zone and time window.
- Admin alerts when density exceeds threshold (linked to announcement system).

---

## Emergency broadcast system

- One-tap **committee broadcast** → CRITICAL announcement + full-screen tourist banner + FCM high priority.
- Templates: weather, stampede risk, lost child, medical emergency.
- Audit log of who activated broadcast and when.
- *Builds on existing* `EmergencyState`, safety channels, and announcement priority.

---

## Live vendor discovery

- Real-time stall status: queue length, “sold out”, flash specials.
- Vendor self-service portal (subset of admin) for stall holders.
- Push “nearby open stalls” based on user location opt-in.

---

## Digital payments

- UPI deep links for donations, paid events, or stall orders.
- Receipt storage and dispute-free settlement reports for committee.

---

## Recommendation engine

- “Because you bookmarked drama” → suggest similar programmes.
- Time-aware: recommend next event starting within 30 minutes near user zone.
- Uses bookmark Room data + Firestore event metadata.

---

## Cloud sync improvements

| Area | Enhancement |
|------|-------------|
| **Offline cache** | Persist last-known events/announcements snapshot in Room for read-only offline |
| **Conflict resolution** | Version field on documents for concurrent admin edits |
| **Multi-fair** | `fairId` partition on all collections |
| **Backup & export** | Scheduled Firestore export to BigQuery for analytics |
| **Real-time presence** | Optional tourist count per zone (privacy-preserving) |

---

## Platform expansion (longer horizon)

- **iOS** client sharing Firebase backend.
- **Web admin console** for committee without Android devices.
- **WhatsApp / SMS** fallback for announcements when data is unavailable.
- **Integration APIs** for government tourism boards and sponsors.

---

## Roadmap diagram

```mermaid
timeline
    title Jatre-Namma evolution
    section MVP (current)
        Events & announcements : Firestore realtime
        Role gateway : Client-side only
        Open security rules : Demo only
    section Phase 2
        Firebase Auth : Committee accounts
        Secure rules : Production deploy
        FCM automation : Cloud Functions
    section Phase 3
        Multilingual : KN + EN
        QR & ticketing : Entry control
        Crowd analytics : Zone density
    section Phase 4
        AI assistant : Gemini + fair data
        Payments : UPI integration
        iOS & web admin : Multi-platform
```

---

## How to prioritize

1. **Auth + rules** — blocks public abuse.  
2. **FCM automation** — matches user expectation of “broadcast”.  
3. **Multilingual** — high impact for Jatre audience.  
4. **QR / ticketing** — revenue and capacity control.  
5. **AI assistant** — differentiator after data layer is trustworthy.

---

## Contributing to the roadmap

When proposing features, specify:

- **Tourist vs admin** primary beneficiary  
- **Firestore schema** changes required  
- **Offline** requirements  
- **Security / privacy** implications  

---

## Related documentation

- [README.md](README.md) — current capabilities  
- [FEATURES.md](FEATURES.md) — what exists today  
- [ARCHITECTURE.md](ARCHITECTURE.md) — extension points  
