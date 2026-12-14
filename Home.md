# 🪡 OM MAVTAR GROUP — Embroidery ERP & Production Calculator

> **100% Offline Desktop ERP** for Embroidery Factories & Jobwork Units (**macOS & Windows**) built with **Flutter** and local **SQLite**.

## 📚 Wiki Pages
- [[Architecture & Database]]
- [[Features & Workflows]]
- [[Regression Guard & Testing]]
- [[Roadmap]]

## 📁 Project Structure
```text
emb_cal/
├── assets/
│   ├── icons/                   # Vector SVG icons
│   └── images/                  # Classic OM (default) & MAVTAR (White) logos
├── docs/                        # Organized Markdown docs
├── lib/
│   ├── core/                    # Theme, DecimalUtils (4 decimals), CalculationEngine, localization
│   ├── data/                    # SQLite DatabaseHelper, PDF & Excel exporters
│   ├── models/                  # Production, Material, Supplier, Employee, Customer, Settings
│   ├── providers/               # ProductionProvider (state & business logic)
│   ├── screens/                 # Production, Materials, Demo Grid, Customers, Employees, Expenses, Settings
│   └── widgets/                 # AppLogoImage, AppAutocompleteField, AppSnackBar, etc.
├── macos/                       # macOS runner, AppIcon & live Dock/Desktop icon channel
├── windows/                     # Windows runner & app_icon.ico
└── test/                        # 187 automated unit & widget tests
```

## 🛠️ Build & Test Commands
```bash
flutter analyze --no-fatal-infos
flutter test -j 1
flutter build macos --release
flutter build windows --release
```