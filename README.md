[![Flutter Build](https://github.com/USERNAME/rss_evaluation_app/actions/workflows/flutter_build.yml/badge.svg)](https://github.com/USERNAME/rss_evaluation_app/actions)

# RSS Evaluation

Bilingual (English & Arabic) Teacher Evaluation Flutter app.  
Generates a PDF report and opens the native email composer with the PDF attached.

## What's included
- `lib/main.dart` - the full Flutter app (bilingual UI, PDF generation, email sending)
- `assets/logo.png` - RSS logo used in-app and (optionally) for app icon
- `pubspec.yaml` - dependencies and `flutter_launcher_icons` config
- `LICENSE` - MIT license

## Quick start

1. Install Flutter: https://flutter.dev/docs/get-started/install
2. Clone or unzip this project
3. From the project root run:
   ```bash
   flutter pub get
   ```
4. To replace the app icon on both Android & iOS, run:
   ```bash
   flutter pub run flutter_launcher_icons:main
   ```
   (This uses the `assets/logo.png` as the app icon.)

5. Run the app:
   ```bash
   flutter run
   ```

## Notes
- The app opens the native email composer with a PDF attached (it does not send automatically).
- The `flutter_launcher_icons` step updates native icons; you must run it locally.
- iOS: open `ios/Runner.xcworkspace` in Xcode for release builds/signing.

## License
MIT
