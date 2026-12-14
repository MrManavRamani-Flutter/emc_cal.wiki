# Architecture & Database

## 1. Tech Stack
- **Framework:** Flutter Desktop (macOS & Windows)
- **State Management:** `Provider` (`ProductionProvider`)
- **Database:** 100% Offline SQLite (`sqflite_common_ffi`)
- **Exports:** Native PDF (`pdf` / `printing`) & Excel (`excel`)

## 2. 4-Decimal Precision (`DecimalUtils` & `CalculationEngine`)
Every rate, meter, millimeter, quantity, and amount supports up to **4 decimal places (`0.0001`)**:
- `DecimalUtils.round4(double)` / `parse4(String?)` / `format(...)` / `formatInput(...)`
- `DecimalUtils.formatCurrency(...)` using Indian grouping (`#,##,##0.00##`)
- Supported calculation modes:
  - **Stitch Calc:** `(Total Stitch × Effective Head) ÷ Stitch Divider × Rate`
  - **Rate × Meter:** `Rate × Meter`
  - **Rate × Pieces:** `Rate × Pieces`

## 3. Full Backup & Restore (All 19 SQLite Tables)
Readable underscore-separated filenames with App Name, Date, and Time:
- Manual Backup: `OM_MAVTAR_GROUP_Backup_<dd-MMM-yyyy>_<hh-mm-ss-a>.json`
- Auto Daily Backup: `OM_MAVTAR_GROUP_AutoBackup_<dd-MMM-yyyy>_<hh-mm-ss-a>.json`
- Pre-Restore Safety Backup: `OM_MAVTAR_GROUP_BeforeRestore_<dd-MMM-yyyy>_<hh-mm-ss-a>.json`

All 19 tables are exported and restored/merged atomically: `accounts`, `machines`, `production_records`, `material_items`, `material_products`, `suppliers`, `supplier_products`, `deleted_records`, `employees`, `employee_upads`, `whatsapp_logs`, `expenses`, `customers`, `customer_orders`, `customer_bills`, `customer_payments`, `bank_accounts`, `activity_logs`, and `settings`.

## 4. Custom App Logo Vault
- Switch between **Classic OM (Default)**, **MAVTAR (White)**, or any custom uploaded logos in **Settings → Appearance & Theme**.
- Automatically updates the sidebar header, splash screen, macOS Dock icon, and Desktop `.app` icon.