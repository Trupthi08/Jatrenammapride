# Project Structure — Jatre-Namma

Repository layout and where to find **tourist**, **admin**, **events**, **announcements**, and **Firebase** code.

---

## Repository root

```
jatre-namma-ai/
├── README.md                 # Project overview (start here)
├── ARCHITECTURE.md           # System design
├── FEATURES.md               # Feature catalog
├── FIREBASE_SETUP.md         # Firebase configuration
├── PROJECT_STRUCTURE.md      # This file
├── FUTURE_SCOPE.md           # Roadmap
├── screenshots/              # UI capture placeholders
├── firebase/                 # Firestore & Storage security rules
│   ├── firestore.rules
│   └── storage.rules
└── android/                  # Android application (Gradle root)
    ├── app/                  # Application module
    ├── gradle/
    └── build.gradle.kts
```

> **Open `android/` in Android Studio** as the Gradle project root.

---

## Android module (`android/app/`)

```
android/app/
├── build.gradle.kts          # Dependencies, SDK versions, plugins
├── google-services.json      # Firebase config (not in VCS — add locally)
└── src/main/
    ├── AndroidManifest.xml
    ├── res/                  # Strings, drawables, themes
    └── java/com/jatre/namma/
```

---

## Source packages (`com.jatre.namma`)

The codebase uses **layered packages** rather than a strict `features/` folder. Use this map to navigate by concern:

### Presentation layer — UI & navigation

```
presentation/
├── navigation/           # NavHost, PublicGraph, AdminGraph, routes
├── home/                 # HomeViewModel (featured, live, announcements)
├── events/               # EventsViewModel (tourist event board)
├── schedule/             # Schedule tab
├── emergency/            # Emergency banner ViewModel
├── network/              # Connectivity banner
├── screens/
│   ├── gateway/          # Role selection (tourist vs admin)
│   ├── fair/             # Tourist: FairHomeScreen, FairEventsScreen, …
│   ├── tourist/          # Fair map, food street
│   ├── admin/            # Admin hub + feature screens
│   │   ├── event_management/
│   │   ├── announcement_management/   # ← announcements admin
│   │   ├── food_stall_management/
│   │   ├── map_management/
│   │   └── safety_management/
│   ├── dashboard/
│   └── feed/
└── …
```

| Concern | Primary paths |
|---------|----------------|
| **Tourist home** | `presentation/screens/fair/FairHomeScreen.kt`, `presentation/home/HomeViewModel.kt` |
| **Tourist events** | `presentation/screens/fair/FairEventsScreen.kt`, `presentation/events/` |
| **Admin dashboard** | `presentation/screens/admin/AdminPreviewScreen.kt` |
| **Admin events** | `presentation/screens/admin/event_management/` |
| **Admin announcements** | `presentation/screens/admin/announcement_management/` |
| **Navigation** | `presentation/navigation/JatreNavigation.kt`, `NavRoutes.kt`, `AdminNavGraph.kt`, `PublicNavGraph.kt` |

### Domain layer — business contracts

```
domain/
├── model/
│   ├── DomainModels.kt       # Event, EventStatus, JatreEvent, …
│   └── Announcement.kt       # Announcement, types, priorities
├── repository/               # Interfaces (EventRepository, AnnouncementRepository, …)
└── usecase/                  # ObserveProgramEvents, SaveAnnouncement, …
```

### Data layer — Firebase & local DB

```
data/
├── firebase/
│   ├── event/                # events collection
│   ├── announcement/         # announcements collection
│   ├── food_stall/
│   ├── map/                  # Storage upload + map_config
│   └── safety/
├── repository/               # Firestore*Repository, Room*Repository
├── local/
│   ├── bookmark/
│   ├── cache/
│   ├── incident/
│   ├── alert/
│   └── emergency/
├── network/
├── preferences/
└── map/
```

| Concern | Primary paths |
|---------|----------------|
| **Events Firestore** | `data/firebase/event/FirestoreProgramEventDataSource.kt` |
| **Announcements Firestore** | `data/firebase/announcement/FirestoreAnnouncementDataSource.kt` |
| **Event repo impl** | `data/repository/FirestoreProgramEventRepository.kt` |
| **Announcement repo impl** | `data/repository/FirestoreAnnouncementRepository.kt` |
| **Room database** | `data/local/bookmark/JatreDatabase.kt` |

### Dependency injection

```
di/
├── FirebaseModule.kt
├── EventProgramModule.kt
├── AnnouncementModule.kt
├── FoodStallModule.kt
├── LocalDataModule.kt
├── ApplicationCoroutineModule.kt
└── …
```

### UI toolkit (shared Compose)

```
ui/
├── theme/                    # Material theme, fair colors, typography
├── components/               # Shared cards, chips, banners
├── components/fair/          # FairPosterEventCard, FairRangoliDivider, …
├── splash/
├── map/                      # Legacy/rich map screen
├── feedback/
└── emergency/                # LocalEmergency composition locals
```

### Notifications & background work

```
notifications/
├── JatreFirebaseMessagingService.kt
├── NotificationHelper.kt
├── EventReminderScheduler.kt
└── EventReminderWorker.kt

workers/
└── IncidentSyncWorker.kt
```

### Application entry

```
JatreApplication.kt           # Hilt app, notification channels
MainActivity.kt               # Single activity, Compose host
```

---

## Conceptual mapping: requested folders → actual location

| You asked about | Where it lives in this repo |
|-----------------|----------------------------|
| `app/` | `android/app/` |
| `features/` | Split across `presentation/screens/*` by feature |
| `admin/` | `presentation/screens/admin/*` |
| `tourist/` | `presentation/screens/fair/`, `presentation/screens/tourist/` |
| `announcements/` | `domain/model/Announcement.kt`, `data/firebase/announcement/`, `presentation/screens/admin/announcement_management/` |
| `events/` | `domain/model` (Event), `data/firebase/event/`, `presentation/screens/admin/event_management/` |
| `data/` | `com.jatre.namma.data` |
| `domain/` | `com.jatre.namma.domain` |
| `presentation/` | `com.jatre.namma.presentation` |
| Firebase packages | `com.jatre.namma.data.firebase.*` |

---

## Resources (`android/app/src/main/res/`)

| Path | Contents |
|------|----------|
| `values/strings.xml` | All user-visible copy (fair home, admin, events, announcements) |
| `drawable/` | Brand icon, chips |
| `values/themes.xml` | App theme including splash |

---

## Firebase config (`firebase/`)

| File | Purpose |
|------|---------|
| `firestore.rules` | Database security (MVP: open) |
| `storage.rules` | Map upload security (MVP: open) |

Deploy from repo root with Firebase CLI after `firebase init` (if not already linked).

---

## Build outputs

| Artifact | Path |
|----------|------|
| Debug APK | `android/app/build/outputs/apk/debug/app-debug.apk` |
| Release APK | `android/app/build/outputs/apk/release/app-release.apk` |

---

## Where to start coding

| Task | Start here |
|------|------------|
| Change tourist home layout | `FairHomeScreen.kt`, `HomeViewModel.kt` |
| Add announcement field | `Announcement.kt`, `FirestoreAnnouncementDataSource.kt`, editor screen |
| Add event field | `DomainModels.kt` (Event), `FirestoreProgramEventDataSource.kt` |
| New admin screen | `AdminNavGraph.kt`, `AdminGraph` routes in `NavRoutes.kt` |
| Tighten security | `firebase/firestore.rules`, `firebase/storage.rules` |

---

## Related documentation

- [README.md](README.md)  
- [ARCHITECTURE.md](ARCHITECTURE.md)  
- [FEATURES.md](FEATURES.md)  
