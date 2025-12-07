Short description
The repository is a small Flutter app (Royal Honey) implemented primarily inside `lib/main.dart`. The app is single-package Flutter project using stable Flutter and Dart SDK definitions in `pubspec.yaml`.

What I should know to be helpful
- Project type: Flutter mobile app (Android/iOS) scaffolded by `flutter create`.
- Single-entry UI: most UI logic is in `lib/main.dart`. Key widgets: `MainLayout` (navigation wrapper), `Page1_Home`, `Page2_Shop`, `Page3_Details`, `Page4_Cart`, `Page5_Checkout`, `Page6_Profile`, and reusable widgets `ProductItemCard` and `ProfileTile`.
- Data flow: app uses an in-memory list `allProducts` (defined in `main.dart`) as the product data source. Navigation uses `Navigator.push` with `MaterialPageRoute` and passes `Product` instances to `Page3_Details`.
- Assets: `pubspec.yaml` registers the `images/` folder but `main.dart` references assets under `assets/` (e.g. `assets/p1.png`). This mismatch must be resolved (either move images to `assets/` or update `pubspec.yaml`).

How to run locally (PowerShell-ready)
- Install Flutter and ensure `flutter` is on PATH and a compatible SDK (pubspec requests Dart SDK ^3.9.0). Use `flutter --version` to confirm.
- Fetch deps: `flutter pub get`
- Run on connected device or emulator: `flutter run -d <device-id>` or just `flutter run`.
- Run tests: `flutter test` (project currently contains a `test/widget_test.dart`).
- Build release APK: `flutter build apk --release`.

Files and conventions to pay attention to
- `lib/main.dart`: single-file app. If you edit UI, keep mobile layout constraints (many hard-coded sizes) in mind. Example patterns:
  - Navigation: `Navigator.push(context, MaterialPageRoute(builder: (_) => Page3_Details(product: product)))`
  - Product data: `final List<Product> allProducts = [...]` (global in-memory list)
  - Bottom navigation state held inside `MainLayout`'s `_currentIndex` and a `_pages` list of widgets.
- `pubspec.yaml`: dependencies are minimal (only `flutter` and `cupertino_icons`), dev deps include `flutter_test` and `flutter_lints`. Assets are configured for `images/`.

Common quick edits and patterns
- To add a new product: append to `allProducts` and the UI will pick it up automatically (pages read the list directly). For category filtering, `Page2_Shop` compares `product.category` to `selectedCategory`.
- To add screens, append the widget to `_pages` in `MainLayout` and add a corresponding `BottomNavigationBarItem`.
- To persist cart or user data, introduce a provider or state management solution (ChangeNotifier/Provider, Riverpod, Bloc). Currently the app uses stateless global variables; avoid adding async data flows without introducing proper state management.

Integration and external dependencies
- There are no third-party network integrations or platform channels in the code. Native folders (android/, ios/, windows/, macos/, linux/) exist because this is a multi-platform Flutter template.
- If adding native plugins, update `pubspec.yaml` and run `flutter pub get` and platform-specific setup (AndroidManifest, Info.plist).

Project-specific pitfalls and rules for editors/agents
- Avoid moving logic out of `main.dart` without updating imports—most of the app is in that file; splitting into multiple files is encouraged but must preserve public class names used in `MainLayout`.
- Fix the asset path mismatch before running on device to avoid runtime asset load errors:
  - Option A: Move images to `images/` and update `main.dart` to reference `images/p1.png`.
  - Option B: Update `pubspec.yaml` to include `assets/` (for example `- assets/`).
- Small UI tests exist in `test/widget_test.dart` — run them to ensure refactors don't break basic widget behavior.

Examples from the codebase
- Product navigation:
  - `ProductItemCard` uses `GestureDetector` and navigates with `Navigator.push(... Page3_Details(product: product))`.
- Filtering logic in `Page2_Shop`:
  - `List<Product> filteredProducts = selectedCategory == "الكل" ? allProducts : allProducts.where((p) => p.category == selectedCategory).toList();`

If you change behavior
- Run `flutter analyze` and `flutter test` before opening a PR. The repo includes `flutter_lints` — keep lints green.

When to ask the human
- If you plan to add persistent storage or networking, ask which packages and where to store secrets (don't commit keys).
- If you split `main.dart` into modules, ask for preferred package structure (e.g., `lib/src/` + `lib/widgets/`).

Next steps I can take on request
- Fix the assets mismatch and update `pubspec.yaml`.
- Split `lib/main.dart` into smaller files (routes, widgets, models) and add simple provider-based cart state with tests.
