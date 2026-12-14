# CHANGELOG проекта «Мобильная разработка» (Ксюша)

## 2026-12-13

- Firebase Realtime Database, Supabase и Firestore переведены на коллекцию `students_nastya`.
- Добавлена страница `firestore.html` и `js/firestore.js` с входом Google/GitHub и работой с Firestore после входа.
- Добавлены `firestore.rules` (три коллекции), `firebase.json`, `package.json`, тест `tests/firestore-data.test.js`.
- Flutter-приложение переведено на Firebase Auth + Firestore, добавлены `lib/models`, `lib/services`, `lib/config`, GIF-загрузка и виджет-тесты.
- Добавлена web-платформа Flutter и workflow `flutter-web-pages.yml` для GitHub Pages.
- Добавлено отдельное Java Android-приложение `Java_приложение_Ксюши` со счётчиком и unit-тестами.

## 2026-12-14

- Firestore Database создана в регионе `europe-west1`; правила для трёх коллекций опубликованы в общем Firebase-проекте `college-7ceff`.
- GlitchTip/Sentry подключён во всех трёх приложениях: web (`@sentry/browser`), Flutter (`sentry_flutter 10.8.0`), Java Android (`io.sentry:sentry-android:8.68.0`).
- Web: добавлен `js/monitoring.js` и локальный `js/sentry.bundle.min.js` (Sentry browser 8.47.0), подключены на всех страницах; environment `ksyusha`.
- Flutter: `SentryFlutter.init` в `main.dart`, DSN через `--dart-define=SENTRY_DSN`, environment `ksyusha`, `tracesSampleRate = 0.01`, `enableAutoSessionTracking = false`.
- Java: Sentry Android auto-init через `AndroidManifest.xml`; Flutter Web и Java debug собраны, `dart analyze` и `flutter test` проходят.
