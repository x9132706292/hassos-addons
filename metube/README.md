# Home Assistant Add-on: MeTube

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Веб-интерфейс для скачивания видео и аудио с YouTube и десятков других сайтов с использованием [yt-dlp](https://github.com/yt-dlp/yt-dlp). Аддон основан на оригинальном проекте [alexta69/metube](https://github.com/alexta69/metube).

![MeTube Logo](https://github.com/x9132706292/hassos-addons/raw/main/metube/logo.png)

## ✨ Возможности

- **Удобный веб-интерфейс**: Добавляйте ссылки, выбирайте качество видео или формат аудио (MP3, M4A и др.) прямо из браузера.
- **Поддержка плейлистов**: Скачивание целых плейлистов и каналов с возможностью выбора отдельных элементов.
- **Гибкая настройка**: Передача пользовательских аргументов напрямую в `yt-dlp`.
- **Интеграция с Home Assistant**: Сохранение файлов напрямую в общую директорию `/share` (доступную по Samba/NFS или для других аддонов, например, Plex/Jellyfin).

## 🚀 Установка

1. Перейдите в ваш Home Assistant: **Настройки** -> **Дополнения** -> **Магазин дополнений**.
2. Нажмите на иконку с тремя точками в правом верхнем углу и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу, найдите **MeTube** в списке доступных дополнений и нажмите **Установить**.

## ⚙️ Конфигурация

Пример базовой конфигурации аддона:

```yaml
DOWNLOAD_DIR: "/share/downloads"
puid: 1000
pgid: 1000
max_concurrent_downloads: 2
yt_dlp_args: ""
```

### Описание параметров

| Параметр | По умолчанию | Описание |
| :--- | :--- | :--- |
| `DOWNLOAD_DIR` | `/share/downloads` | Путь внутри контейнера, куда будут сохраняться загруженные файлы. По умолчанию директория `/share` смонтирована в систему. |
| `puid` | `1000` | ID пользователя (User ID), от имени которого будут создаваться файлы. |
| `pgid` | `1000` | ID группы (Group ID), от имени которой будут создаваться файлы. |
| `max_concurrent_downloads` | `2` | Максимальное количество одновременных загрузок (от `1` до `10`). |
| `yt_dlp_args` | `""` | Дополнительные аргументы командной строки для `yt-dlp` (необязательно). |

## 🌐 Использование

1. Запустите аддон и убедитесь, что в журнале (Log) нет ошибок.
2. Откройте веб-интерфейс, нажав кнопку **Открыть веб-интерфейс** на странице аддона, или перейдите по адресу `http://<IP_ВАШЕГО_HOME_ASSISTANT>:8081`.
3. Вставьте ссылку на видео, выберите желаемое качество/формат и нажмите **Download**.
4. Скачанные файлы появятся в папке `downloads` вашей общей директории `share` в Home Assistant.

## 🔗 Полезные ссылки

- [Оригинальный репозиторий MeTube](https://github.com/alexta69/metube)
- [Документация yt-dlp (поддерживаемые сайты и параметры)](https://github.com/yt-dlp/yt-dlp)
- [Репозиторий аддонов](https://github.com/x9132706292/hassos-addons)

[releases-shield]: https://img.shields.io/badge/version-2026.10.27-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/metube
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-no-red.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-no-red.svg