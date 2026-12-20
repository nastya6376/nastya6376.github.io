# Java Android App (Nastya)

Простое нативное Android-приложение на Java (отдельно от Flutter-проекта).

- Поле `EditText` принимает текст.
- Кнопка `FloatingActionButton` увеличивает счётчик нажатий.
- Если поле пустое, приложение показывает `Нажатий: N`.
- Если текст введён, приложение показывает `Текст (N)`.
- Ссылка «Политика конфиденциальности» открывает
  https://nastya6376.github.io/privacy.html.
- Ошибки отправляются в GlitchTip/Sentry с окружением `ksyusha`.
- Кнопка «Получить FCM-токен» и `CollegeMessagingService` для push-уведомлений.
  Для полноценной работы FCM нужен зарегистрированный Android-пакет и
  `google-services.json`; сейчас используется ручная инициализация `FirebaseOptions`.
- `minSdk = 24` (требование `firebase-messaging 26.0.3`).

Сборка и тесты из этой папки:

```sh
./gradlew testDebugUnitTest
./gradlew assembleDebug
```

APK: `app/build/outputs/apk/debug/app-debug.apk`.
