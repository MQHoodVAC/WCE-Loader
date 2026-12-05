# WCE Loader

Публичный репозиторий обновлений WCE Loader.

## Манифест

Лоадер v0.1.4 читает текущую версию DLL из:

`https://raw.githubusercontent.com/MQHoodVAC/WCE-Loader/main/manifest.txt`

Сейчас опубликована встроенная версия DLL `0.11.0`. Пока в манифесте достаточно строки `version=0.11.0`: это означает, что обновление не требуется.

## Публикация обновления DLL

1. Соберите и протестируйте новую DLL.
2. Создайте GitHub Release, например с тегом `v0.11.1`.
3. Прикрепите файл с именем `WCE_Native_ESP.dll`.
4. Получите SHA-256 в PowerShell:

   ```powershell
   Get-FileHash .\WCE_Native_ESP.dll -Algorithm SHA256
   ```

5. Обновите `manifest.txt` в ветке `main`:

   ```ini
   version=0.11.1
   dll_url=https://github.com/MQHoodVAC/WCE-Loader/releases/latest/download/WCE_Native_ESP.dll
   dll_sha256=ВСТАВЬТЕ_64_СИМВОЛА_SHA256
   ```

Лоадер обнаружит более новую версию, скачает DLL по HTTPS, проверит SHA-256 и формат PE x64, затем заменит активную DLL.

## Важно

- Сейчас механизм обновляет DLL, но не сам `WCE_Loader.exe`.
- SHA-256 обнаруживает повреждение или несовпадение файла, но не заменяет цифровую подпись издателя.
- До загрузки проверенной новой DLL не публикуйте фиктивный номер версии.
