# Home Assistant Add-on: Slash

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

**Slash** — это платформа с открытым исходным кодом для самостоятельного размещения (self-hosted), предназначенная для хранения, обмена и управления вашими часто используемыми ссылками. Легко создавайте настраиваемые, человекочитаемые короткие ссылки (шорткаты) для быстрого доступа к нужным ресурсам.

![Slash Interface](https://github.com/x9132706292/hassos-addons/blob/main/slash/logo.png?raw=true)

## Особенности

- **Человекочитаемые шорткаты:** Создавайте короткие ссылки вида `s/gh` или `s/discord` для мгновенного перехода.
- **Организация и поиск:** Группируйте ссылки с помощью тегов, фильтруйте их и используйте быстрый поиск.
- **Гибкий доступ:** Настраивайте приватность ссылок (публичные, только для рабочего пространства или личные).
- **Аналитика:** Отслеживайте количество переходов по каждой созданной ссылке.
- **Гибкость хранения:** Поддержка внешних баз данных (PostgreSQL) для надежного хранения данных.

## Установка

1. Перейдите в вашем Home Assistant в раздел **Настройки** -> **Дополнения** -> **Магазин дополнений**.
2. Нажмите на иконку с тремя точками в правом верхнем углу и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons/
   ```
4. Найдите дополнение **Slash** в списке и нажмите **Установить**.

## Конфигурация

Настройка дополнения производится на вкладке **Конфигурация** перед первым запуском. Все параметры передаются в приложение в виде переменных окружения.

Пример конфигурации:

```yaml
SLASH_DRIVER: "postgres"
SLASH_DSN: "postgresql://slash:password@77b2833f-timescaledb:5432/slash?sslmode=disable"
```

### Описание параметров

| Параметр | Обязательный | Описание |
| :--- | :---: | :--- |
| `SLASH_DRIVER` | Да | Драйвер базы данных. Поддерживаются `sqlite` (по умолчанию в оригинальном образе) и `postgres` (установлен по умолчанию в данном аддоне). |
| `SLASH_DSN` | Да* | Строка подключения (Data Source Name) к базе данных PostgreSQL. Обязательна при использовании драйвера `postgres`. |

> **Примечание по умолчанию:** Конфигурация по умолчанию настроена на работу с популярным аддоном TimescaleDB / PostgreSQL (`77b2833f-timescaledb`). Не забудьте предварительно создать соответствующую базу данных (`slash`) и пользователя, либо измените строку `SLASH_DSN` под ваши параметры.

Если вы хотите использовать локальную базу данных **SQLite** вместо PostgreSQL, измените конфигурацию следующим образом (данные будут сохраняться в директории `/data` дополнения):

```yaml
SLASH_DRIVER: "sqlite"
SLASH_DSN: ""
```

## Использование

1. После настройки параметров перейдите на вкладку **Информация** и нажмите **Запустить**.
2. Проверьте **Журнал** (Logs), чтобы убедиться, что приложение успешно подключилось к базе данных и запустилось без ошибок.
3. Веб-интерфейс приложения станет доступен по адресу:
   ```text
   http://<IP-адрес-вашего-Home-Assistant>:5231
   ```
   *(Убедитесь, что порт `5231` проброшен в настройках сети дополнения).*

## Исходный проект и поддержка

- Оригинальный проект Slash: [yourselfhosted/slash](https://github.com/yourselfhosted/slash)
- Сообщить об ошибке в работе самого аддона можно в разделе [Issues данного репозитория](https://github.com/x9132706292/hassos-addons/issues).

[releases-shield]: https://img.shields.io/badge/version-1.0.0-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/slash
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
