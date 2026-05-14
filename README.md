# Escadrille Ops
> Finally, crop duster ops software that doesn't run on a 2003 Dell

Escadrille Ops is the full-stack flight operations platform that aerial application contractors have needed for thirty years and never got. It plans application routes around live FAA NOTAMs, auto-generates EPA pesticide drift reports, reconciles your chemical manifests per flight, and enforces pilot duty-hour compliance — all without a single clipboard. This is the software that makes the binder obsolete.

## Features
- Real-time application route planning with dynamic FAA NOTAM ingestion and airspace conflict resolution
- Chemical manifest reconciliation engine that cross-validates across 14 data points per flight leg
- Auto-generated EPA drift reports compliant with current 40 CFR Part 170 requirements
- Pilot duty-hour tracking with automated HOS alerts and logbook export
- Chemical ordering module with supplier price comparison, reorder thresholds, and purchase history audit trail. No more binders.

## Supported Integrations
DragonWave ATIS Feed, FAA NOTAM API, EPA ComplianceNet, Salesforce, AgroTrack Pro, ChemVault, Stripe, ForeFlight, AviationStack, USDA CropMapper, QuickBooks Online, FieldEdge

## Architecture
Escadrille Ops is built as a set of decoupled microservices behind a hardened API gateway, with each domain — flight planning, chemical tracking, compliance reporting — running as an independently deployable unit. The compliance and manifest engine runs on MongoDB, which handles the volume and document variability of mixed-fleet chemical records better than anything relational could. Session state and user presence are persisted in Redis, which keeps the multi-pilot dispatch view snappy across concurrent connections. The frontend is a React SPA talking directly to the service mesh via GraphQL subscriptions for real-time flight status updates.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.