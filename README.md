[README.md](https://github.com/user-attachments/files/35595570/README.md)
# Classic Vehicle Dashboard

Classic Vehicle Dashboard is a production-oriented automotive dashboard for classic vehicles, built to run on Windows and Android while remaining extensible to Linux, web, and embedded hardware integrations.

## Why Flutter?

Flutter was chosen because it provides:
- fast UI rendering for full-screen dashboard views
- native support for Windows and Android
- custom canvas painting for analog gauges
- a single codebase for multi-platform expansion
- strong fit for custom automotive-style interfaces

## Architecture

The app follows a clean layered structure:

- Presentation: screens, widgets, dashboard views, settings UI
- Domain: business rules, calculations, validation, trip logic
- Data: SQLite repositories, local persistence, model mappings
- Hardware: USB serial, GPS, Bluetooth, demo sensor layer

## Folder Structure

```text
lib/
  core/
    constants/
    localization/
    theme/
  data/
    database/
    models/
    repositories/
  domain/
    calculations/
  features/
    dashboard/
    settings/
    vehicle_setup/
  main.dart
  app.dart
```

## Database Schema

The app starts with the following persistent tables:

- vehicles
- fuel_records
- trips
- settings
- calibration
- sensor_logs

## Default Behavior

- Default units: km, liters, L/100km
- Default fuel types: Octane 80, Octane 92, Octane 95, Octane 98
- Default currency: EGP
- Demo mode is enabled for testing without hardware

## Run

After Flutter is installed, run:

```bash
flutter pub get
flutter run
```

## Phase 1 Status

This repository currently includes the project skeleton, architecture baseline, base models, SQLite database layer, fuel calculations, and a starter dashboard + setup flow.
