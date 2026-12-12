ПИТБАЙК — РУСЯ СЭМЭНЭ (Android-проект)

Это готовая оболочка Android WebView с последней HTML-версией игры внутри.
Игра работает локально, интернет для запуска не требуется. Ориентация — альбомная.

КАК СОБРАТЬ APK:
1. Установите Android Studio на компьютер.
2. Откройте в Android Studio папку PitbikeAndroid (эту папку после распаковки ZIP).
3. Дождитесь синхронизации Gradle и установки Android SDK Platform 35 (если IDE попросит).
4. Выберите Build -> Build Bundle(s) / APK(s) -> Build APK(s).
5. Готовый APK появится в app/build/outputs/apk/debug/app-debug.apk.

Для публикации/распространения используйте Build -> Generate Signed Bundle / APK.

Примечание: этот архив — исходный Android-проект, не готовый APK. В среде создания
файла отсутствуют Android SDK и Gradle, поэтому скомпилировать и проверить APK здесь
не удалось. Версия игры включена в app/src/main/assets/index.html.
