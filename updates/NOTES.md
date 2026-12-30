Uvelis 0.1.5 для Windows x64. Для работы нужны [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) и [Microsoft Visual C++ Redistributable x64](https://learn.microsoft.com/cpp/windows/latest-supported-vc-redist).

### Установка

Скачайте **Uvelis-Setup.exe** в отдельную папку с правом записи. Сохраните исходное имя файла. После подтверждения откройте **Uvelis/Uvelis.exe**. Профили, история, закладки и загрузки хранятся рядом с браузером.

### Что изменилось в 0.1.5

- Uvelis проверяет обновления в публичном [канале сборок](https://github.com/MrFernOff/Uvelis-Updates/tree/main/updates). Вход в GitHub и личный токен для этого не нужны.
- Для запуска через «Пуск» с внешним EXE обновлятор хранит файлы рядом с приложением, сохраняя прежний каталог профиля.
- В настройках можно открыть папку Updates для установки локального пакета.

### Переход с 0.1.4

Скачайте [установщик](https://raw.githubusercontent.com/MrFernOff/Uvelis-Updates/main/updates/Uvelis-Setup.exe) и [манифест](https://raw.githubusercontent.com/MrFernOff/Uvelis-Updates/main/updates/Uvelis-update.json) одной версии в папку Updates рядом с установленным Uvelis.exe. Откройте «Настройки → Система и сброс → Проверить локальный пакет», затем «Установить и перезапустить». С версии 0.1.5 новые сборки можно получать напрямую из публичного канала.

Браузер проверяет подпись манифеста и контрольную сумму обновления. Установщик не имеет подписи Windows Authenticode. Экспериментальный MSIX с группировкой процессов в эту поставку не входит.
