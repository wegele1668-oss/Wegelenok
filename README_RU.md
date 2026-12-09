# Produktionsrechner

## Schnellstart (Android ohne APK-Build)
1. Распакуйте архив на компьютер или разместите папку `produktionsrechner` на HTTPS-хостинге.
2. Откройте ссылку на `index.html` в Chrome на Android.
3. Меню Chrome → «Установить приложение» / «Добавить на главный экран».
4. Приложение работает офлайн после первого открытия. Данные и история сохраняются локально на устройстве.

## APK через Android Studio
В Android Studio откройте папку `android-wrapper`, дождитесь Gradle Sync и выберите Build → Build Bundle(s) / APK(s) → Build APK(s).
APK появится в `android-wrapper/app/build/outputs/apk/debug/app-debug.apk`.

## Расчёт
Базовая норма за 7,25 часа на человека:
- Festwasser: 9
- Schwenkbare Schalterfront: 9
- Camera Geräte: 8
- SR Gerät: 10

Норма пропорциональна времени: норма × часы / 7,25 × число сотрудников.

## Umstellung (смена типа устройства в течение смены)
Включите «Umstellung», выберите тип устройства до и после перехода и укажите, сколько часов производили первый тип. Остаток времени автоматически относится ко второму типу. Например, 3,5 часа Festwasser + 3,75 часа Camera Geräte при 7,25-часовой смене.
