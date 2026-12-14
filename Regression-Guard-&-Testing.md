# Regression Guard & Testing

- **4-Decimal Precision:** Never truncate rates, meters, mm, quantities, or amounts to 2 decimals.
- **Full 19-Table Backup/Restore:** Every table (including `activity_logs` and `settings.app_logo_path`) must be exported and restored.
- **Strict Operator Filtering:** Only operators explicitly assigned to the selected `(Khata, Machine)` appear in dropdowns.
- **High-Contrast Selected States:** Selected tabs, sidebar items, language cards, and chips use `AppTheme.boldHighlight` so selections never appear dimmed in Dark Mode.
- **Verification:** `flutter analyze --no-fatal-infos` (0 errors/warnings) and `flutter test -j 1` (**187 tests passing**).