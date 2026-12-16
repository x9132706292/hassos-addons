# Home Assistant Add-on: IT-Tools

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Коллекция полезных онлайн-инструментов для разработчиков и IT-специалистов с удобным интерфейсом, работающая локально в вашем Home Assistant. Аддон основан на оригинальном проекте [CorentinTh/it-tools](https://github.com/CorentinTh/it-tools).

![Logo](https://github.com/x9132706292/hassos-addons/raw/main/it-tools/logo.png)

## ✨ Возможности

В набор входит более 80 инструментов, разделенных по категориям:

* **Криптография и безопасность**: генераторы токенов, хешей (MD5, SHA256 и др.), паролей, UUID, парсер JWT, шифрование/дешифрование текста.
* **Конвертеры**: перевод между форматами JSON, YAML, XML, TOML, Markdown в HTML, конвертер систем счисления и цветов (HEX, RGB, HSL).
* **Сеть**: калькулятор IPv4/IPv6 подсетей, парсер URL, генератор MAC-адресов, справочник HTTP-статусов.
* **Веб и разработка**: форматирование и минификация JSON/SQL/XML/HTML/CSS/JS, тестер регулярных выражений (Regex), парсер Cron-выражений.
* **Текст и медиа**: генератор QR-кодов и Wi-Fi QR-кодов, сравнение текстов (Diff), транслитерация, статистика текста.

## 🚀 Установка

1. Перейдите в ваш Home Assistant: **Настройки** -> **Дополнения** -> **Магазин дополнений**.
2. Нажмите на иконку с тремя точками в правом верхнем углу и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу, найдите **it-tools** в списке доступных дополнений и нажмите **Установить**.

## ⚙️ Конфигурация

Аддон работает «из коробки» и не требует обязательных параметров конфигурации.

### Сетевые порты

По умолчанию веб-сервер использует порт `80`. Вы можете изменить внешний порт во вкладке **Конфигурация** (раздел **Сеть**) на странице аддона, если порт `80` уже занят другим сервисом на вашем хосте.

| Порт контейнера | По умолчанию | Описание |
| :--- | :--- | :--- |
| `80/tcp` | `80` | Порт веб-сервера IT-Tools |

## 🌐 Использование

1. Запустите аддон и убедитесь, что в журнале (Log) нет ошибок запуска.
2. Откройте веб-интерфейс, нажав кнопку **Открыть веб-интерфейс** на странице аддона, или перейдите по адресу `http://<IP_ВАШЕГО_HOME_ASSISTANT>:<ВЫБРАННЫЙ_ПОРТ>`.
3. Выберите нужный инструмент из бокового меню или воспользуйтесь быстрым поиском (`Ctrl+K` / `Cmd+K`).

## 🔗 Полезные ссылки

* [Оригинальный репозиторий IT-Tools](https://github.com/CorentinTh/it-tools)
* [Демо-версия оригинального проекта](https://it-tools.tech/)
* [Репозиторий аддонов](https://github.com/x9132706292/hassos-addons)

[releases-shield]: https://img.shields.io/badge/version-2024.10.22-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/it-tools
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg