# Gala-Nanaman Technical Wiki

This source-controlled wiki documents the current implementation for developers.
The [README](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/blob/main/README.md) is the high-level product and implementation
overview; these pages describe code boundaries, data flow, and operational
behavior. Update the relevant page when changing the behavior it documents.

## Pages

- [Architecture](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Architecture) — app startup, repository selection, and module boundaries.
- [Data Model and Validation](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Data-Model-and-Validation) — trip records, Firestore layout, and validation layers.
- [Authentication and Security](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Authentication-and-Security) — identity, authorization, secrets, and trust boundaries.
- [Offline and Local Storage](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Offline-and-Local-Storage) — PWA shell, trip snapshots, map cache, and device-local data.
- [Maps and External Integrations](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Maps-and-External-Integrations) — provider calls, map lookup caching, limits, and outbound links.
- [Photos, Expenses, and Currency](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Photos-Expenses-and-Currency) — local image lifecycle, integer money representation, splits, and conversion.
- [Development, Tests, and Deployment](https://github.com/Barbatos-Tirpitz/Gala-Nanaman/wiki/Development-Tests-and-Deployment) — local checks, emulator tests, and deployment configuration.

## Scope and implementation status

These pages describe code present in the repository, not a future architecture.
In particular, collaboration roles and suggestion approval remain design-only;
Firestore access is currently owner-only. Offline trip copies are optional,
read-only, and not a substitute for server data or backups. Consult
[Release Gates](../RELEASE_GATES.md) for known validation and production-readiness
gaps.
