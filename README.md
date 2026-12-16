# Репозиторий дополнений (Add-ons) для Home Assistant

[![GitHub Release][releases-shield]][releases]
[![License][license-shield]](LICENSE)
![Project Maintenance][maintenance-shield]

Коллекция пользовательских дополнений (add-ons) для **Home Assistant OS / Supervised**.

## 🚀 Как добавить репозиторий в Home Assistant

### Автоматически (в один клик)

Нажмите на кнопку ниже, чтобы открыть окно добавления репозитория в вашем экземпляре **My Home Assistant**:

[![Add Repository to Home Assistant][add-repo-shield]][add-repo]

### Вручную

1. Перейдите в ваш Home Assistant: **Настройки** -> **Дополнения** -> **Магазин дополнений**.
2. Нажмите на иконку с тремя точками (`⋮`) в правом верхнем углу и выберите **Репозитории**.
3. Вставьте ссылку на этот репозиторий и нажмите **Добавить**:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу магазина дополнений — дополнения появятся в списке доступных для установки.

---

## 📦 Доступные дополнения

В репозитории собраны следующие дополнения:

| Аддон | Краткое описание | Документация |
| :--- | :--- | :--- |
| **[MeTube](./metube)** | Веб-интерфейс для скачивания видео и аудио с YouTube и других сайтов через `yt-dlp`. | [Открыть](./metube/README.md) |
| **[IT-Tools](./it-tools)** | Набор из более чем 80 локальных утилит для разработчиков и IT-специалистов. | [Открыть](./it-tools/README.md) |
| **[Dashy](./dashy)** | Персональный дашборд с проверкой статуса сервисов, виджетами, темами и UI-редактором. | [Открыть](./dashy/README.md) |
| **[ByeDPI](./byeDPI)** | Локальный SOCKS5-прокси на базе `ciadpi` для обхода DPI без использования VPN. | [Открыть](./byeDPI/README.md) |
| **[Networking Toolbox](./networking-toolbox)** | Набор сетевых инструментов и утилит для диагностики и работы с сетью. | [Открыть](./networking-toolbox/README.md) |
| **[NocoDB](./nocodb)** | Платформа с открытым исходным кодом для создания баз данных в виде удобных таблиц. | [Открыть](./nocodb/README.md) |
| **[ONLYOFFICE](./onlyoffice)** | Офисный пакет для работы с документами, таблицами и презентациями. | [Открыть](./onlyoffice/README.md) |
| **[Redis](./redis)** | Высокопроизводительное хранилище данных в оперативной памяти (key-value / кэш). | [Открыть](./redis/README.md) |
| **[ScribeOCR](./scribeOCR)** | Инструмент оптического распознавания текста (OCR) для извлечения текста из изображений и документов. | [Открыть](./scribeOCR/README.md) |
| **[Shlink](./shlink)** | Самостоятельный сервис сокращения ссылок с аналитикой и управлением переходами. | [Открыть](./shlink/README.md) |
| **[Slash](./slash)** | Сервис для быстрых заметок, закладок и фрагментов текста с удобным доступом. | [Открыть](./slash/README.md) |
| **[SSH Tunnel Manager](./ssh-tunnel-manager)** | Менеджер управления SSH-туннелями для проброса портов и безопасного доступа к сервисам. | [Открыть](./ssh-tunnel-manager/README.md) |
| **[Teable](./teable)** | Современная база данных на базе PostgreSQL с интерфейсом электронных таблиц. | [Открыть](./teable/README.md) |
| **[Web-Check](./web-check)** | Инструмент для комплексного анализа и проверки веб-сайтов и сетевых ресурсов. | [Открыть](./web-check/README.md) |
| **[Xray VLESS](./xray-vless)** | Прокси-клиент/сервер на базе Xray с поддержкой протокола VLESS. | [Открыть](./xray-vless/README.md) |

---

## 💬 Обратная связь и поддержка

Если у вас возникли вопросы, предложения по добавлению новых дополнений или вы нашли ошибку:

* Создайте обращение в разделе [Issues](https://github.com/x9132706292/hassos-addons/issues).
* При описании проблемы приложите журнал работы аддона (**Log**) и укажите вашу аппаратную платформу и архитектуру.

[releases-shield]: https://img.shields.io/github/release/x9132706292/hassos-addons.svg
[releases]: https://github.com/x9132706292/hassos-addons/releases
[license-shield]: https://img.shields.io/github/license/x9132706292/hassos-addons.svg
[maintenance-shield]: https://img.shields.io/maintenance/yes/2026.svg
[add-repo-shield]: https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg
[add-repo]: https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fx9132706292%2Fhassos-addons
