# Architecture — Jatre-Namma

This document describes how the Jatre-Namma Android application is structured, how data flows from admin operations to tourist screens, and how Firebase and local persistence fit together.

---

## Design goals

1. **Admin-driven content** — Events and announcements are the operational core; tourists consume Firestore-backed streams.
2. **Realtime UX** — Snapshot listeners push updates without pull-to-refresh for core feeds.
3. **Testable boundaries** — Domain interfaces and use cases keep Compose UI thin.
4. **MVP velocity** — Open Firestore rules and gateway-based roles until Auth ships.

---

## High-level system view

```mermaid
flowchart TB
    subgraph Presentation
        UI[Jetpack Compose Screens]
        VM[ViewModels StateFlow]
    end

    subgraph Domain
        UC[Use Cases]
        REPO_INT[Repository Interfaces]
        MODEL[Domain Models]
    end

    subgraph Data
        FS_DS[Firestore DataSources]
        FS_REPO[Firestore Repositories]
        ROOM[Room DAOs]
        LOCAL_REPO[Offline-first Repositories]
    end

    subgraph Firebase
        FIRESTORE[(Firestore)]
        STORAGE[(Storage)]
        FCM[Cloud Messaging]
    end

    UI --> VM
    VM --> UC
    VM --> REPO_INT
    UC --> REPO_INT
    REPO_INT --> FS_REPO
    REPO_INT --> LOCAL_REPO
    FS_REPO --> FS_DS
    FS_DS --> FIRESTORE
    FS_REPO --> STORAGE
    FCM --> UI
    LOCAL_REPO --> ROOM
```

---

## Layered architecture (MVVM + Repository)

| Layer | Package root | Responsibility |
|-------|----------------|----------------|
| **Presentation** | `com.jatre.namma.presentation` | Compose UI, `ViewModel`, navigation graphs |
| **Domain** | `com.jatre.namma.domain` | Models, repository contracts, use cases |
| **Data** | `com.jatre.namma.data` | Firestore/Room implementations, DTO mapping |
| **DI** | `com.jatre.namma.di` | Hilt modules (`@Binds`, `@Provides`) |
| **UI helpers** | `com.jatre.namma.ui` | Theme, shared components, legacy map/feedback screens |

ViewModels expose **`StateFlow`** / **`UiState`** data classes. Screens collect state with `collectAsStateWithLifecycle()`.

---

## Jetpack Compose UI flow

1. **`MainActivity`** — Hosts theme, emergency banner, network banner, and `JatreNavigation()`.
2. **Splash** → **Role gateway** (tourist vs admin).
3. **Nested graphs:**
   - `PublicGraph` — tabbed tourist experience (`MainTabContainer`).
   - `AdminGraph` — stack of management screens (map, stalls, events, announcements, safety).

Compose screens are **stateless** where possible: they receive `UiState` and callbacks; business logic stays in ViewModels.

---

## Navigation architecture

```mermaid
flowchart TD
    SPLASH[Splash] --> GATEWAY[Role Gateway]
    GATEWAY -->|Tourist| PUBLIC[PublicGraph / Main Tabs]
    GATEWAY -->|Admin| ADMIN[AdminGraph / Preview Hub]

  PUBLIC --> HOME[Home]
  PUBLIC --> EVENTS[Events]
  PUBLIC --> SCHEDULE[Schedule]
  PUBLIC --> MAP[Fair Map]
  PUBLIC --> FOOD[Food Street]
  PUBLIC --> SAFETY[Safety]
  PUBLIC --> SETTINGS[Settings]

  ADMIN --> MAP_MGT[Map Management]
  ADMIN --> STALLS[Food Stall Management]
  ADMIN --> EVT_MGT[Event Management]
  ADMIN --> ANN_MGT[Announcement Management]
  ADMIN --> SAFETY_OPS[Safety Dashboard]
```

**Key files:**

- `presentation/navigation/JatreNavigation.kt` — root `NavHost`
- `presentation/navigation/PublicNavGraph.kt` — public routes
- `presentation/navigation/AdminNavGraph.kt` — admin routes
- `presentation/navigation/NavRoutes.kt` — route constants

---

## Dependency injection (Hilt)

`JatreApplication` is annotated with `@HiltAndroidApp`.

| Module | Binds / Provides |
|--------|------------------|
| `FirebaseModule` | `FirebaseFirestore`, `FirebaseStorage` |
| `EventProgramModule` | `EventRepository` → `FirestoreProgramEventRepository` |
| `AnnouncementModule` | `AnnouncementRepository` → `FirestoreAnnouncementRepository` |
| `FoodStallModule` | Food stall repository |
| `LocalDataModule` | Room database, DAOs, offline repositories |
| `ApplicationCoroutineModule` | `@ApplicationScope` `CoroutineScope` for shared flows |

---

## Repository pattern

**Interface (domain)** → **Implementation (data)** → **DataSource (Firestore/Room)**

Example — programme events:

```
EventRepository
  └── FirestoreProgramEventRepository
        └── FirestoreProgramEventDataSource
              └── Firestore collection: events
```

Example — announcements:

```
AnnouncementRepository
  └── FirestoreAnnouncementRepository
        └── FirestoreAnnouncementDataSource
              └── Firestore collection: announcements
```

### Shared event stream (no duplicate listeners)

`FirestoreProgramEventRepository` uses Kotlin `shareIn` on an application-scoped coroutine scope so **Home**, **Events**, and **Admin event management** subscribe to the **same** Firestore snapshot pipeline.

Announcements use a **singleton** `FirestoreAnnouncementDataSource` that registers **one** `addSnapshotListener` in `init`.

---

## Admin-to-tourist update pipeline

### Events

```mermaid
sequenceDiagram
    participant Admin as Admin Event Editor
    participant FS as Firestore events
    participant Repo as EventRepository
    participant Home as HomeViewModel
    participant UI as FairHomeScreen

    Admin->>FS: set / update document
    FS-->>Repo: snapshot listener
    Repo-->>Home: Flow List Event
    Home-->>UI: featured + liveNow UiState
```

**Tourist filtering (Home):**

- **Featured:** excludes `COMPLETED` and `CANCELLED`; sorts LIVE/DELAYED first, then by start time.
- **Live now:** `status == LIVE` only.

**Admin:** full list via `ObserveProgramEventsUseCase`; create/edit/delete via `SaveProgramEventUseCase` / `DeleteProgramEventUseCase`.

### Announcements

```mermaid
sequenceDiagram
    participant Admin as Announcement Editor
    participant FS as Firestore announcements
    participant Repo as AnnouncementRepository
    participant Home as HomeViewModel
    participant UI as FairHomeScreen

    Admin->>FS: save isActive priority type
    FS-->>Repo: snapshot listener
    Repo-->>Home: observePublicAnnouncements
    Home-->>UI: sorted list CRITICAL first
```

**Public list rules** (`FirestoreAnnouncementRepository`):

- `isActive == true`
- `expiresAt` null or in the future
- Sort: priority (CRITICAL → LOW), then `createdAt` descending

---

## Event management architecture

| Concept | Implementation |
|---------|----------------|
| Domain model | `Event`, `EventStatus`, `ProgramEventDraft` |
| Persistence | Firestore `events/{id}` |
| Realtime | `observeEventsOrdered()` ordered by `updatedAt` |
| Admin UI | `EventManagementScreen`, `EventEditorScreen` |
| Tourist UI | `FairHomeScreen`, `FairEventsScreen`, `EventsViewModel` |
| Media | Optional `imageUrl` (poster URL string; Coil loads remote image) |

**Status enum:** `UPCOMING`, `LIVE`, `DELAYED`, `COMPLETED`, `CANCELLED` — stored as uppercase strings in Firestore.

---

## Announcement broadcasting system

| Field | Purpose |
|-------|---------|
| `title`, `message` | Tourist-visible content |
| `type` | GENERAL, SAFETY, WEATHER, TRAFFIC, LOST_FOUND, EVENT_UPDATE |
| `priority` | LOW → CRITICAL (CRITICAL pinned first on Home) |
| `isActive` | Publish toggle |
| `expiresAt` | Optional auto-hide |
| `createdAt`, `updatedAt` | Timestamps / relative time labels |

**Admin:** `AnnouncementManagementScreen` (list, delete, activate/deactivate), `AnnouncementEditorScreen` (create/edit, validation).

**Tourist:** `FairHomeScreen` “Fairground announcements” section with type/priority chips and relative time.

---

## Local persistence

Room database: `jatre_local.db` (`JatreDatabase`)

| DAO / area | Purpose |
|------------|---------|
| `BookmarkedEventDao` | Saved events for reminders |
| `EventDao` | Legacy/cache event entities |
| `MapLocationDao` | Cached map POIs |
| `IncidentReportDao` | Offline-first incident drafts |
| `SafetyAlertDao` | Local safety alert history |
| `EmergencyDao` | Emergency config cache |

**WorkManager:** `IncidentSyncWorker` syncs pending incidents when connectivity returns.

**DataStore:** Notification preference toggles.

Not all tourist feeds are offline-cached; **events and announcements require network** for Firestore listeners.

---

## Firebase Storage + Firestore interaction (maps)

1. Admin uploads map image via **Map Management** → compressed → **Firebase Storage** `maps/{file}`.
2. Metadata (title, storage path, active flag) written to Firestore **`map_config`**.
3. Tourist **Fair Map** screen reads active config and loads image URL via Coil.

See [FIREBASE_SETUP.md](FIREBASE_SETUP.md) for paths and rules.

---

## Push notifications (FCM)

`JatreFirebaseMessagingService` handles data payloads:

| `type` (data) | Action |
|---------------|--------|
| `event_reminder` | Local notification via `NotificationHelper` |
| `live_event` | Live event notification |
| default / `safety` | Safety alert with `priority` |

Channels created at app start in `JatreApplication`.

> FCM complements but does not replace Firestore realtime UI updates.

---

## Release APK workflow

1. Configure `signingConfigs` for release (keystore outside VCS).
2. `./gradlew assembleRelease` from `android/`.
3. Test on device: tourist flow, admin publish event → home updates, announcement publish → home updates.
4. Tag Git release; attach `app-release.apk` and note Firestore rules version.

Debug builds use `assembleDebug` and require no signing setup.

---

## Error handling & UX patterns

- **Loading:** `CircularProgressIndicator` on first empty snapshot.
- **Empty:** copy per section (“No live events right now”, “No announcements”).
- **Error:** inline error card + Retry (acknowledges listener error state).
- **Snackbar:** admin save/delete feedback.

---

## Related documentation

- [FEATURES.md](FEATURES.md) — feature catalog  
- [FIREBASE_SETUP.md](FIREBASE_SETUP.md) — Firebase configuration  
- [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) — folder reference  
