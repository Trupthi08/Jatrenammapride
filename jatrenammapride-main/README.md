# Jatre-Namma

**Smart fairground & event-management for village fairs (Jatre)**

Jatre-Namma is an Android application that connects **committee administrators** with **tourists and visitors** at large cultural fairs and public events. The operational core of the platform is **Firebase-backed live events and fairground announcements**: when admins publish or change programme status, tourist screens update in near real time.

| | |
|---|---|
| **Platform** | Android (Kotlin, Jetpack Compose) |
| **Backend** | Firebase (Firestore, Storage, Cloud Messaging) |
| **Architecture** | MVVM · Repository pattern · Hilt DI |
| **Status** | MVP — production patterns, open security rules |

---

## Table of contents

- [Problem statement](#problem-statement)
- [What the app solves](#what-the-app-solves)
- [Target users](#target-users)
- [Core workflow](#core-workflow)
- [Features](#features)
- [Screenshots](#screenshots)
- [Tech stack](#tech-stack)
- [Firebase integration](#firebase-integration)
- [Architecture summary](#architecture-summary)
- [Installation](#installation)
- [Build instructions](#build-instructions)
- [APK & releases](#apk--releases)
- [Documentation](#documentation)
- [MVP limitations](#mvp-limitations)
- [Future roadmap](#future-roadmap)

---

## Problem statement

Village fairs and large public gatherings generate **high footfall, shifting schedules, and safety-critical information** spread across posters, loudspeakers, and informal channels. Visitors struggle to answer:

- What is happening **right now**?
- Where is the next programme, and is it **live or delayed**?
- Are there **traffic, weather, or safety** updates I should know?
- Where are food stalls, facilities, and help points on the **fair map**?

Organizers lack a single channel to push **structured programme data** and **broadcast announcements** that reach every phone instantly.

---

## What the app solves

Jatre-Namma provides a **unified digital fair guide** and **admin operations surface**:

1. **Tourists** see featured programmes, live events, and fairground announcements on the home screen—with realtime Firestore listeners.
2. **Admins** create and manage events, announcements, food stalls, maps, and safety configuration from a dedicated workspace.
3. **Firebase** synchronizes admin writes to all connected tourist clients without manual refresh.
4. **Local persistence** (Room, WorkManager) supports bookmarks, offline incident drafts, and cached map data where implemented.

---

## Target users

| Role | Description |
|------|-------------|
| **Tourists / visitors** | Browse schedule, live status, announcements, map, food street, and safety info as guests. |
| **Citizens** | Same public experience; report issues and view emergency banners when active. |
| **Event organizers / committee** | Publish programmes, set event status (e.g. LIVE), push announcements, upload fair maps, manage stalls. |
| **Admins (MVP)** | Access admin workspace via role gateway—**no Firebase Authentication yet**; suitable for controlled demo devices only. |

---

## Core workflow

```mermaid
flowchart LR
    subgraph Admin
        A1[Role: Admin] --> A2[Create / edit event]
        A2 --> A3[Set status LIVE]
        A1 --> A4[Publish announcement]
        A2 --> FS[(Firestore)]
        A3 --> FS
        A4 --> FS
    end

    subgraph Tourist
        T1[Role: Tourist] --> T2[Home screen listeners]
        FS --> T2
        T2 --> T3[Featured events]
        T2 --> T4[Live now]
        T2 --> T5[Fairground announcements]
    end
```

1. Admin opens **Admin workspace** from the role gateway.
2. Admin creates an **event** or sets **status = LIVE** in Firestore `events`.
3. Admin publishes an **announcement** (`isActive = true`) in Firestore `announcements`.
4. Tourist **Home** and **Events** screens receive snapshot updates via shared repository listeners.
5. Optional: **FCM** data messages trigger local notifications for reminders and safety alerts.

---

## Features

High-level capability list (see [FEATURES.md](FEATURES.md) for detail):

- Tourist home: **featured events**, **quick actions**, **live now**, **fairground announcements**
- Events & programmes listing with status chips and posters
- Admin: **event management**, **announcement management**, food stalls, map upload, safety dashboard
- Firebase realtime sync for events and announcements
- Fair map (Firebase Storage + Firestore config)
- Food street directory
- Safety helpline config, emergency mode banner, incident reporting (offline-capable)
- Push notifications via Firebase Cloud Messaging (FCM)
- Role-based navigation (tourist vs admin preview)

---

## Screenshots

UI captures live in the [`screenshots/`](screenshots/) folder.

| Screen | File |
|--------|------|
| Role gateway | `screenshots/01-role-gateway.png` |
| Tourist home | `screenshots/02-tourist-home.png` |
| Live events | `screenshots/03-live-events.png` |
| Announcements | `screenshots/04-announcements.png` |
| Events list | `screenshots/05-events-list.png` |
| Admin dashboard | `screenshots/06-admin-dashboard.png` |
| Event management | `screenshots/07-event-management.png` |
| Announcement editor | `screenshots/08-announcement-editor.png` |

> Add PNGs to `screenshots/` and they will render here in GitHub/GitLab markdown.

---

## Tech stack

| Layer | Technology |
|-------|------------|
| Language | Kotlin 1.9 |
| UI | Jetpack Compose, Material 3 |
| Architecture | MVVM, unidirectional UI state (`StateFlow`) |
| DI | Dagger Hilt |
| Async | Kotlin Coroutines, Flow |
| Navigation | Navigation Compose (nested graphs) |
| Remote | Firebase Firestore, Storage, Cloud Messaging |
| Local | Room, DataStore, WorkManager |
| Images | Coil |
| Maps | Google Maps Compose, Play Services Location |
| Build | Gradle 8.x, AGP 8.3, `compileSdk` 34 |

---

## Firebase integration

| Service | Usage |
|---------|--------|
| **Firestore** | Events, announcements, food stalls, map config, safety config, emergencies, help queries |
| **Storage** | Published fair map images (`maps/`) |
| **Cloud Messaging** | Event reminders, live event, safety alert payloads |

Setup guide: [FIREBASE_SETUP.md](FIREBASE_SETUP.md)

---

## Architecture summary

```
presentation/  →  ViewModels, Compose screens, navigation
domain/        →  models, repository interfaces, use cases
data/          →  Firestore datasources, Room, repository implementations
di/            →  Hilt modules
```

- **Single-activity** app with nested **Public** and **Admin** navigation graphs.
- **Repository pattern** isolates Firestore from UI; events stream is **shared** (`shareIn`) to avoid duplicate listeners.
- **Announcement pipeline**: `FirestoreAnnouncementDataSource` → `FirestoreAnnouncementRepository` → `ObserveAnnouncementsUseCase` → `HomeViewModel` / admin ViewModels.

Full detail: [ARCHITECTURE.md](ARCHITECTURE.md)

---

## Installation

### Prerequisites

- **Android Studio** Hedgehog or newer (recommended)
- **JDK 17** — set `JAVA_HOME` to the JDK root
- Android SDK with **API 34** platform
- A physical device or emulator (**API 24+**, `minSdk` 24)

### Clone and open

```bash
git clone <repository-url>
cd jatre-namma-ai/android
```

Open the **`android/`** directory as the project root in Android Studio (not the monorepo root unless your IDE supports it).

### Firebase config (required for cloud features)

1. Create a Firebase project and register Android app `com.jatre.namma`.
2. Download `google-services.json` → place in `android/app/`.
3. Deploy rules from `firebase/` (see [FIREBASE_SETUP.md](FIREBASE_SETUP.md)).

Without `google-services.json`, the app may build but Firebase calls will fail at runtime.

---

## Build instructions

From the `android/` directory:

```bash
# Debug APK
./gradlew assembleDebug

# Release APK (configure signing in app/build.gradle.kts first)
./gradlew assembleRelease

# Compile check only
./gradlew :app:compileDebugKotlin
```

**Output (debug):**  
`android/app/build/outputs/apk/debug/app-debug.apk`

On Windows PowerShell:

```powershell
cd android
.\gradlew assembleDebug
```

---

## APK & releases

| Artifact | Path | Notes |
|----------|------|--------|
| Debug APK | `app/build/outputs/apk/debug/app-debug.apk` | For development and demos |
| Release APK | `app/build/outputs/apk/release/app-release.apk` | Requires signing config |

### Suggested release process

1. Bump `versionCode` / `versionName` in `android/app/build.gradle.kts`.
2. Configure release signing (keystore via `signingConfigs` — do not commit secrets).
3. Run `./gradlew assembleRelease`.
4. Attach APK to GitHub **Releases** with release notes (events + announcements changelog).
5. Optional: distribute via Firebase App Distribution for committee testers.

> **MVP note:** There is no Play Store listing or CI release pipeline in-repo yet; add GitHub Actions when ready.

---

## Documentation

| Document | Description |
|----------|-------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Layers, navigation, admin→tourist pipeline, persistence |
| [FEATURES.md](FEATURES.md) | Implemented feature catalog |
| [FIREBASE_SETUP.md](FIREBASE_SETUP.md) | Firebase services, collections, FCM, security |
| [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) | Repository folder map |
| [FUTURE_SCOPE.md](FUTURE_SCOPE.md) | Roadmap and planned capabilities |

---

## MVP limitations

Honest scope boundaries for reviewers:

- **No Firebase Authentication** — role selection is client-side; Firestore rules are open (`allow read, write: if true`) for MVP demos.
- **Admin access is not secured** — anyone who selects “Admin” can manage content.
- **No multi-tenant / multi-fair** isolation in data model.
- **FCM** requires manual/console campaigns; no in-app topic subscription management UI.
- **Partial offline support** — incidents and some local caches; events/announcements need network for first load.
- **English-only** UI strings in current resources.

---

## Future roadmap

See [FUTURE_SCOPE.md](FUTURE_SCOPE.md) for the full roadmap. Highlights:

- Firebase Auth + role-based security rules  
- Multilingual (Kannada / English)  
- AI tourist assistant  
- QR entry and ticketing  
- Crowd analytics and emergency broadcast automation  

---

## License & contact

Add your license and maintainer contact here before public release.

**Repository layout:** `android/` (app), `firebase/` (rules), `screenshots/` (UI assets), documentation at root.
