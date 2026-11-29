# Architecture

## Initial shape

DL PLANNER is a new Android application. The first commit establishes the application shell only; feature modules are added in vertical slices.

### Layers

- **Presentation:** Jetpack Compose screens and UI state.
- **Domain:** use cases and domain models, independent of Android UI.
- **Data:** Room repositories, DataStore preferences, and remote data sources.
- **Core:** navigation, design system, security, files, sync, notifications, and diagnostics.

### Feature boundaries

Each feature should own its UI, domain rules, and repository interface. Cross-feature workflows use explicit domain contracts rather than reaching into another feature's database implementation.

### Local-first and sync

Room is the local source of truth. Remote sync is asynchronous and conflict-aware. Every mutation should have a stable ID, updated timestamp, and sync state. Conflict resolution must preserve recoverable versions and never silently discard user edits.

### Backend boundary

The Android app may use only Supabase publishable client configuration. Privileged operations belong in Edge Functions or another trusted backend. All user-owned rows must enforce Row Level Security.
