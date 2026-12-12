# GarajPro — Personal Vehicle & Motorcycle Maintenance Tracker

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev)
[![SQLite](https://img.shields.io/badge/SQLite_FFI-003B57?style=for-the-badge&logo=sqlite&logoColor=white)](https://www.sqlite.org)
[![MS SQL Server](https://img.shields.io/badge/MS_SQL_Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)](https://www.microsoft.com/sql-server)

> Cross-platform offline-first vehicle and motorcycle maintenance, expense, fuel, service order, and document reminder application built with **Flutter**, **Dart**, and **SQLite FFI** (plus Windows MS SQL Server script support).

---

## Key Features

- **Persistent Relational SQLite Architecture (`sqflite_common_ffi`)**
  - Structured schema (`vehicles`, `maintenance_records`, `reminders`, `users`, `spare_parts`, `service_orders`, `marketplace_listings`) with foreign keys, cascading deletes, and schema migrations.
  - Runs natively offline across **Windows Desktop**, **Android**, and **iOS**.
- **Interactive Analytics (`fl_chart`)**
  - Expense category breakdown (Pie Chart), cost-per-kilometer calculation, and fuel consumption summaries.
- **KM & Date-Based Reminders**
  - Automated status tracking for periodic maintenance, chain lubrication, brake fluid, inspection (`Muayene`), and insurance (`Sigorta` / `Kasko`).
- **Vector PDF Service Report Generation (`pdf` & `printing`)**
  - Generates printable, shareable vehicle expertise and service history PDF reports with full Turkish character support, plus CSV export.
- **Material 3 Automotive UI**
  - Custom Turkish license plate card widget, dark/light themes, live text search, and category chip filtering.

---

## Project Structure

```text
lib/
├── database/
│   └── db_helper.dart                  # SQLite schema, migrations & CRUD queries
├── models/
│   ├── vehicle_model.dart              # Vehicle profile & document expiration logic
│   ├── maintenance_record_model.dart   # Maintenance/expense records & categories
│   ├── reminder_model.dart             # Date & odometer reminder model
│   ├── service_order_model.dart        # Service order workflow
│   ├── spare_part_model.dart           # Spare parts catalog model
│   ├── marketplace_listing_model.dart  # Listing model
│   └── user_model.dart                 # User role & profile model
├── screens/                            # Home, analytics, reminders, PDF preview, forms
├── services/
│   ├── pdf_service.dart                # Vector PDF report engine
│   ├── csv_service.dart                # CSV export helper
│   └── mssql_service.dart              # Optional Windows SQL Server sync script runner
├── theme/app_theme.dart                # Light & Dark Material 3 palettes
├── widgets/                            # Vehicle card, document badge, calculators
└── main.dart                           # App entry point & SQLite FFI initialization
sql/
└── GarajPro_MSSQL.sql                  # Optional MS SQL Server database schema
test/
├── database_test.dart                  # SQLite CRUD & migration tests
└── widget_test.dart                    # UI widget tests
```

---

## Getting Started

```bash
# 1. Install dependencies
flutter pub get

# 2. Run unit & database tests
flutter test

# 3. Launch on Windows Desktop or mobile emulator
flutter run -d windows
```

---

## Author

**Fatih Akın** · [GitHub](https://github.com/FatihAkin759)
