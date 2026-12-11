# UniFind — Android Flutter source

This is a Firebase-connected Flutter MVP source project for the UniFind campus lost-and-found app.

## Implemented in source
- UniFind color palette and branded splash/auth experience
- Email/password sign-up and login through Firebase Authentication
- Home, Search, Report, My Reports and Profile tabs
- Create Lost / Found reports
- Item category, building, room/location and public description
- Optional item photo upload to Firebase Storage
- Firestore-backed report feed and basic text/type filtering
- Private ownership clue stored in a separate Firestore subcollection
- Starter Firestore and Storage security rules

## Important limitations
This is an MVP source project, not a verified production release. It has not been compiled or tested against your Firebase project in this environment. The private clue is only collected and stored separately; a complete claimant verification and handover workflow still needs to be implemented and tested. Matching is currently a basic search/filter foundation, not a fully automated matching/notification service. Push notifications, moderation/admin review, report resolution workflow, and university email-domain restrictions are not yet implemented.

## Required setup before running/building APK
1. Install Flutter SDK and Android Studio (or use a trusted cloud build service).
2. Create a Firebase project.
3. In Firebase Console, add an Android app with package name `com.unifind.app`.
4. Enable Authentication > Email/Password.
5. Create a Cloud Firestore database.
6. Enable Firebase Storage.
7. From a terminal in this project folder run:
   - `flutter pub get`
   - `dart pub global activate flutterfire_cli`
   - `flutterfire configure`
   Select your Firebase project and Android app. This generates `lib/firebase_options.dart`.
8. Change `main.dart` initialization to:
   `await Firebase.initializeApp(options: DefaultFirebaseOptions.currentPlatform);`
   and add `import 'firebase_options.dart';`
9. Publish `firestore.rules` and `storage.rules` in Firebase Console.
10. Build:
   - `flutter build apk --release`
   Output: `build/app/outputs/flutter-apk/app-release.apk`

## Brand
Palette: navy `#102A56`, blue `#2378B9`, sky `#33AFFF`.
The BrandMark in this source is a temporary icon placeholder. Replace it with the exact previously approved UniFind logo image asset when available.
