# ArcGIS Map View Integration – POC (Ionic + Angular)

This repository contains a Proof of Concept (POC) Ionic + Angular application that integrates **ArcGIS Maps SDK for JavaScript** (`@arcgis/core`) to render assets as markers and navigate to related work orders.

## Prerequisites
- Node.js (LTS recommended)
- Android Studio (for emulator / device testing)

## Setup
From the app folder:

```bash
cd myApp
npm install
```

### ArcGIS SDK setup (already applied)
- **Package**: `@arcgis/core` (v4.34.8) - Official ES modules package
- **CSS Import**: `myApp/src/global.scss` imports:
  - `@arcgis/core/assets/esri/themes/light/main.css`
- **Note**: Migrated from deprecated `esri-loader` to `@arcgis/core` ES modules
- See `MIGRATION_TO_ARCGIS_CORE.md` for detailed migration documentation

## Run (web)

```bash
cd myApp
npm run start
```

The app redirects to `/map` on first launch.

## Run (Android)

```bash
cd myApp
npx cap add android
npx cap sync android
npx cap open android
```

In Android Studio, run on an emulator or real device.

## Features implemented (POC)
### Map
- Lazy-loaded **Map page** at `/map`
- ArcGIS map initializes on first launch and resizes correctly on:
  - page revisit
  - app background → foreground
  - container resize (rotation/layout changes)
- Loader during initialization and friendly error state with retry on SDK init failure

### Assets → markers
- Assets loaded from local mock JSON: `myApp/src/app/data/mock-data/assets.json`
- Rendering rules:
  - missing latitude/longitude → skipped
  - invalid coordinates → skipped
  - duplicate `assetId` → first wins
  - empty list after filtering → empty-state UI

### Marker interaction → work orders
- Tapping a marker opens an Ionic bottom sheet (`ion-modal` with breakpoints)
- Fetches related work orders via mock service:
  - file: `myApp/src/app/data/mock-data/work-orders.json`
  - service: `myApp/src/app/data/work-order-mock.service.ts`
- Edge cases handled:
  - no work orders / empty list
  - service failure (mock toggle) shows error + retry
  - rapid multi-taps are throttled

### Work order navigation
- Work Order Detail route: `/work-orders/:id`
- Selecting a work order navigates to the detail screen and displays the ID.

## Folder structure (high level)
- `myApp/src/app/map/`
  - `map.page.*`: map container + bottom sheet UI
  - `map-facade.service.ts`: provider-neutral API for UI/business components
  - `adapters/arcgis-map.adapter.ts`: ArcGIS-only implementation (SDK init, markers, click hit-testing)
  - `models/*`: `Asset`, `WorkOrder` models
- `myApp/src/app/data/`
  - `asset-mock.service.ts`, `work-order-mock.service.ts`
  - `mock-data/*.json`
- `myApp/src/app/work-orders/work-order-detail/`
  - minimal Work Order Detail page for end-to-end validation

## How to add new assets / work orders
### Add assets
Edit `myApp/src/app/data/mock-data/assets.json`:

- `assetId` (string, unique)
- `name` (string)
- `latitude` (number; -90..90)
- `longitude` (number; -180..180)

### Add work orders
Edit `myApp/src/app/data/mock-data/work-orders.json`:

- `workOrderId` (string)
- `assetId` (string; must match an asset)
- `title` (string)
- `status` (`OPEN` | `IN_PROGRESS` | `COMPLETE` | `UNKNOWN`)

## Replacing the map provider in the future
All UI/business code should call `MapFacadeService`.

To swap providers:
1. Implement a new adapter that matches `myApp/src/app/map/adapters/map-adapter.ts` (`MapAdapter` interface).
2. Update `MapFacadeService` to instantiate the new adapter instead of `ArcgisMapAdapter`.

This keeps ArcGIS-specific logic out of components like `MapPage`.

## Known limitations (POC)
- Uses **mock/local JSON** only (no production APIs)
- No offline-first support (to be evaluated later)
- No role-based access control
- Minimal work order detail screen (ID-only placeholder)
- Performance tuning for large datasets is out of scope

## Notes
- No Google Maps dependencies are used.







