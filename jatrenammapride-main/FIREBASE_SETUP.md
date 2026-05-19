# Firebase Setup — Jatre-Namma

Guide for connecting the Android app to Firebase and understanding how **events**, **announcements**, and other fair data synchronize between admin and tourist clients.

---

## Overview

```mermaid
flowchart LR
    APP[Jatre-Namma Android]
    APP --> FS[Cloud Firestore]
    APP --> ST[Cloud Storage]
    APP --> FCM[Cloud Messaging]
    ADMIN[Firebase Console] --> FS
    ADMIN --> ST
    ADMIN --> FCM
```

| Service | Required for MVP | Role |
|---------|------------------|------|
| **Firebase project** | Yes | Container for all services |
| **Android app registration** | Yes | Package `com.jatre.namma` |
| **Cloud Firestore** | Yes | Events, announcements, stalls, config |
| **Cloud Storage** | Yes | Fair map images |
| **Cloud Messaging (FCM)** | Recommended | Push notifications |
| **Firebase Authentication** | **Not used yet** | Planned for production |

---

## Android app configuration

### 1. Create Firebase project

1. Open [Firebase Console](https://console.firebase.google.com/).
2. Create a project (e.g. `jatre-namma`).
3. Add an **Android** app with package name: **`com.jatre.namma`**.

### 2. Download `google-services.json`

Place the file at:

```
android/app/google-services.json
```

The Google Services Gradle plugin (`com.google.gms.google-services`) merges this at build time.

> **Do not commit production secrets** to public repos if your organization policy forbids it. Use CI secrets or `.gitignore` for production configs.

### 3. Enable APIs in console

- **Firestore** — Create database (start in **test mode** for dev, then deploy rules from this repo).
- **Storage** — Enable default bucket.
- **Cloud Messaging** — Enabled by default with Firebase Android SDK.

---

## Firestore usage

### Collections (MVP)

| Collection | Document ID | Written by | Read by |
|------------|-------------|------------|---------|
| `events` | Auto / explicit `id` field | Admin event editor | Tourist home, events, admin list |
| `announcements` | Auto / explicit `id` | Admin announcement editor | Tourist home, admin list |
| `food_stalls` | Stall id | Admin stall editor | Food street, admin list |
| `map_config` | Config doc id | Map management | Fair map |
| `safety_config` | Config doc id | Safety config screen | Safety tab |
| `emergencies` | Emergency id | Safety ops | Emergency banner pipeline |
| `help_queries` | Query id | Tourist / ops | Safety dashboard |

### Event document shape

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | Document id |
| `title` | string | Required |
| `category` | string | Chip label |
| `venue` | string | Required |
| `description` | string | |
| `status` | string | `UPCOMING`, `LIVE`, `DELAYED`, `COMPLETED`, `CANCELLED` |
| `startTime` | timestamp | |
| `endTime` | timestamp | |
| `imageUrl` | string | Optional poster URL |
| `mapZone` | string | Optional |
| `createdAt` | timestamp | server timestamp on create |
| `updatedAt` | timestamp | server timestamp on update |

**Listener query:** `events` ordered by `updatedAt` descending.

### Announcement document shape

| Field | Type | Notes |
|-------|------|-------|
| `id` | string | |
| `title` | string | Required |
| `message` | string | Required |
| `type` | string | `GENERAL`, `SAFETY`, `WEATHER`, `TRAFFIC`, `LOST_FOUND`, `EVENT_UPDATE` |
| `priority` | string | `LOW`, `MEDIUM`, `HIGH`, `CRITICAL` |
| `isActive` | boolean | Publish flag |
| `expiresAt` | timestamp | Optional |
| `createdAt` | timestamp | |
| `updatedAt` | timestamp | |

**Listener query:** `announcements` ordered by `updatedAt` descending.  
**Tourist filter:** active + unexpired, sorted by priority in app code.

### Synchronization model

1. Admin writes document → Firestore commits.
2. All clients with `addSnapshotListener` receive `onSnapshot`.
3. Repository maps documents → domain models → `StateFlow` UI state.
4. Tourist UI recomposes automatically (Compose).

No manual refresh required for events/announcements after initial subscription.

### Deploy Firestore rules

Rules live in:

```
firebase/firestore.rules
```

**Current MVP rules** (open access — **not production-safe**):

```javascript
match /announcements/{document=**} {
  allow read, write: if true;
}
// Similarly open for events, food_stalls, map_config, etc.
```

Deploy with Firebase CLI:

```bash
firebase deploy --only firestore:rules
```

### Indexes

If the console reports a missing index for:

- `announcements` + `orderBy(updatedAt)`
- `events` + `orderBy(updatedAt)`

Create the suggested composite index via the link in the log or Firebase Console → Firestore → Indexes.

---

## Firebase Storage usage

### Path convention

```
maps/{fileName}
```

Admin map upload compresses images locally, uploads bytes, then stores download URL / path reference in Firestore `map_config`.

### Storage rules

File: `firebase/storage.rules`

```javascript
match /maps/{fileName} {
  allow read: if true;
  allow write: if true;  // MVP — restrict with Auth in production
}
```

Deploy:

```bash
firebase deploy --only storage
```

---

## Firebase Cloud Messaging (notifications)

### Client setup

- Dependency: `firebase-messaging` (via Firebase BOM in `android/app/build.gradle.kts`).
- Service: `notifications/JatreFirebaseMessagingService` registered in `AndroidManifest.xml`.
- Channels: created in `JatreApplication.onCreate()`.

### Data payload contract

Send **data** messages (not only notification payload) for in-app routing:

| `type` | Required data keys | Behavior |
|--------|-------------------|----------|
| `event_reminder` | `eventId`, `title`, `location` | Event reminder notification |
| `live_event` | `eventId`, `title` | Live event notification |
| *(default / safety)* | `message`, optional `priority` | Safety alert (`NORMAL`, `HIGH`, `CRITICAL`) |

Example (Firebase Console → Messaging → custom data):

```
type: live_event
eventId: abc123
title: Yakshagana — main stage
```

### Android 13+

Request `POST_NOTIFICATIONS` at runtime where implemented; otherwise notifications may not appear.

### Relationship to Firestore

| Mechanism | Use case |
|-----------|----------|
| **Firestore listeners** | In-app UI always up to date when app is open |
| **FCM** | Alert user when app is backgrounded / killed |

For a full ops platform, consider **Cloud Functions** on `events` / `announcements` writes to fan out FCM (not in-repo yet).

---

## Authentication

**Status: not integrated in MVP.**

- Role selection is **client-side only**.
- Firestore rules allow unauthenticated read/write.

### Production recommendation

1. Enable **Firebase Authentication** (email/link, phone OTP, or custom claims for committee).
2. Replace open rules with:

```javascript
match /events/{id} {
  allow read: if true;
  allow write: if request.auth != null && request.auth.token.admin == true;
}
```

3. Remove admin entry from public builds or gate behind signed-in committee accounts.

---

## How Firebase connects to the app (code map)

| Concern | Class / module |
|---------|----------------|
| Firestore instance | `di/FirebaseModule.kt` |
| Events listener | `data/firebase/event/FirestoreProgramEventDataSource.kt` |
| Announcements listener | `data/firebase/announcement/FirestoreAnnouncementDataSource.kt` |
| Event repository | `data/repository/FirestoreProgramEventRepository.kt` |
| Announcement repository | `data/repository/FirestoreAnnouncementRepository.kt` |
| Tourist home | `presentation/home/HomeViewModel.kt` |
| FCM | `notifications/JatreFirebaseMessagingService.kt` |
| Map storage | `data/firebase/map/StorageMapImageDataSource.kt` |

---

## Security considerations

| Risk (MVP) | Mitigation (production) |
|------------|-------------------------|
| Open Firestore writes | Auth + role claims + strict rules |
| Open Storage writes | Auth + path validation + size limits |
| Admin role on device only | Server-verified committee accounts |
| Poster URLs arbitrary | Allowlist domains or Storage-hosted media only |
| FCM topic spam | Server-side send only via Functions |
| PII in help_queries | Retention policy + encrypted fields |

---

## Environment checklist

- [ ] Firebase project created  
- [ ] Android app registered (`com.jatre.namma`)  
- [ ] `google-services.json` in `android/app/`  
- [ ] Firestore database created  
- [ ] Rules deployed from `firebase/firestore.rules`  
- [ ] Storage rules deployed from `firebase/storage.rules`  
- [ ] Test event created in Console → appears on tourist Home  
- [ ] Test announcement `isActive: true` → appears on tourist Home  
- [ ] FCM test message received on physical device  

---

## Related docs

- [ARCHITECTURE.md](ARCHITECTURE.md) — listener sharing, admin→tourist pipeline  
- [README.md](README.md) — build and install  
- [FEATURES.md](FEATURES.md) — user-facing feature list  
