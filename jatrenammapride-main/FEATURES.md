# Features — Jatre-Namma

Catalog of **implemented** capabilities in the current MVP. Features marked *(local)* use Room or on-device storage; others are **Firebase-backed** unless noted.

---

## Tourist experience (public graph)

### Home dashboard (`FairHomeScreen`)

| Capability | Description |
|------------|-------------|
| **Featured events & programmes** | Horizontal carousel from Firestore `events`; poster (optional), title, venue, time, description snippet, category/status chips. Excludes completed/cancelled; sorted by upcoming start time with LIVE/DELAYED prioritized. |
| **Quick actions** | Shortcuts to Map, Events, Food street, Safety, Report issue. |
| **Live now** | Only events with `status == LIVE`; empty state when none. |
| **Fairground announcements** | Active Firestore `announcements`; CRITICAL priority first; type and priority chips; relative time. |
| **Realtime sync** | Firestore snapshot listeners via `HomeViewModel`. |
| **Loading / empty / retry** | Per-section states; retry acknowledges listener errors. |

### Events & programmes (`FairEventsScreen`)

- Full event board grouped by Live / Upcoming / Completed.
- Poster cards with category color chips and status badges.
- Optional bookmark + local event reminders *(local)* via `EventBookmarkRepository` and WorkManager.
- Pull-to-refresh acknowledges errors; data stays warm via shared listener.

### Schedule (`ScheduleScreen`)

- Schedule-oriented view of programme timing (complements Events tab).

### Fair map (`FairMapScreen`)

- Displays committee-published map image from Firebase Storage.
- Loading, empty, and error states with retry.
- Firestore `map_config` determines active map metadata.

### Food street (`FoodStreetScreen`)

- Tourist list of published food stalls from Firestore `food_stalls`.
- Stall image (Coil), category, location, open/closed status.

### Safety (`SafetyScreen`)

- Helpline and safety information driven by Firestore `safety_config` where configured.
- Integrates with emergency mode banner at app root.

### Settings

- App preferences including notification toggles *(DataStore)*.

### Issue reporting / feedback

- Incident report flow with category, description, optional location.
- **Offline-first** draft storage and background sync *(Room + WorkManager)*.

### Emergency awareness

- Global emergency banner when committee activates emergency state.
- Interaction lock on non-critical UI during lockdown-style states.

### Network awareness

- Connectivity banner when device is offline.

---

## Admin experience (admin graph)

Accessed via **Role gateway → Admin / Committee**. *No server-side auth in MVP.*

### Admin preview hub (`AdminPreviewScreen`)

Entry point to:

- Map management  
- Food stall management  
- Event management  
- **Fairground announcements**  
- Safety & emergencies  

### Event management

| Screen | Capabilities |
|--------|----------------|
| **EventManagementScreen** | Realtime list; delete with confirmation; navigate to editor; error/empty/loading. |
| **EventEditorScreen** | Create/edit title, category, venue, description, start/end times, status, poster URL, map zone; validation; Firestore save. |

**Operational impact:** Changing status to **LIVE** surfaces the event in tourist **Live now** within seconds.

### Fairground announcements

| Screen | Capabilities |
|--------|----------------|
| **AnnouncementManagementScreen** | Realtime list; priority/type badges; publish toggle (`isActive`); delete; snackbars. |
| **AnnouncementEditorScreen** | Title, message, type, priority, optional expiry, publish toggle; validation. |

**Operational impact:** Published announcements appear on tourist Home without app restart.

### Map management

- Pick JPG/PNG, compress, upload to Firebase Storage.
- Publish metadata to Firestore; tourists see new map immediately.

### Food stall management

- CRUD for stalls (name, category, location, description, image URL, status, map zone).
- Tourist Food street updates in realtime.

### Safety operations

- Safety dashboard and configuration screens.
- Emergency reports and helpline config backed by Firestore / local repositories.

---

## Cross-cutting platform features

### Firebase-backed live updates

| Collection | Tourist surfaces | Admin surfaces |
|------------|------------------|----------------|
| `events` | Home featured, Live now, Events tab | Event management |
| `announcements` | Home announcements | Announcement management |
| `food_stalls` | Food street | Stall management |
| `map_config` | Fair map | Map management |
| `safety_config` | Safety | Safety config |
| `emergencies` | Emergency banner | Safety dashboard |
| `help_queries` | *(ingest)* | Safety / ops |

### Role-based workflows

- **Role gateway** after splash: Tourist/Citizen vs Admin/Committee.
- Separate navigation graphs prevent accidental admin UI in tourist tabs.
- *MVP limitation:* role is not verified server-side.

### Media / image support

- **Coil** loads remote poster and stall images from URLs.
- **Map upload** uses Storage + local compression pipeline before upload.

### Notifications (FCM)

- `JatreFirebaseMessagingService` routes data messages to `NotificationHelper`.
- Channels: event reminders, live updates, safety alerts, emergency.
- Android 13+ requires `POST_NOTIFICATIONS` permission.

### Local persistence *(where applicable)*

| Feature | Storage |
|---------|---------|
| Bookmarked events | Room |
| Incident reports (offline queue) | Room + WorkManager sync |
| Safety alert cache | Room |
| Emergency config cache | Room |
| Map POI cache | Room |
| Notification preferences | DataStore |

### Analytics *(local MVP)*

- Room-backed analytics repository for dashboard-style counts on admin/analytics screens where present.

---

## Feature ↔ documentation map

| Topic | Document |
|-------|----------|
| Data flow admin → tourist | [ARCHITECTURE.md](ARCHITECTURE.md) |
| Firebase collections | [FIREBASE_SETUP.md](FIREBASE_SETUP.md) |
| Package layout | [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md) |
| Planned features | [FUTURE_SCOPE.md](FUTURE_SCOPE.md) |

---

## Explicitly out of scope (MVP)

- User accounts and login (Firebase Auth not integrated).
- Payments, ticketing, QR entry.
- Multilingual UI.
- In-app chat between tourists and committee.
- Automated crowd density / AI assistant.

See [FUTURE_SCOPE.md](FUTURE_SCOPE.md) for the roadmap toward these capabilities.
