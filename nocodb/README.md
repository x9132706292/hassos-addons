# Home Assistant Add-on: NocoDB

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

![NocoDB Logo](https://github.com/x9132706292/hassos-addons/raw/main/nocodb/logo.png)

**NocoDB** — это платформа с открытым исходным кодом, которая превращает любую реляционную базу данных (PostgreSQL, MySQL, SQL Server и др.) в умную электронную таблицу (аналог Airtable). Этот аддон позволяет развернуть NocoDB непосредственно внутри вашей системы Home Assistant.

## 📋 Оглавление

* [Особенности](#особенности)
* [Требования](#требования)
* [Установка](#установка)
* [Конфигурация](#конфигурация)
* [Использование](#использование)

## ✨ Особенности

* **No-Code интерфейс:** Удобное управление таблицами, связями, представлениями (Grid, Gallery, Kanban, Calendar) прямо из браузера.
* **Интеграция с PostgreSQL / TimescaleDB:** Предварительно настроен для работы с популярным аддоном TimescaleDB в Home Assistant.
* **Автоматический генератор REST API:** Мгновенное создание API для ваших баз данных для последующей интеграции с автоматизациями Home Assistant или Node-RED.
* **Оптимизация памяти:** Включены флаги Node.js (`--no-wasm-dynamic-tiering --no-wasm-tier-up`) для предотвращения переполнения памяти (OOM) при работе на одноплатных компьютерах (например, Raspberry Pi).

## ⚙️ Требования

Для работы аддона **требуется запущенный сервер PostgreSQL**.
По умолчанию конфигурация настроена на использование официального/сообщества аддона **TimescaleDB** (`77b2833f-timescaledb`), но вы можете указать любой внешний или локальный сервер PostgreSQL.

> **Важно:** Перед первым запуском NocoDB убедитесь, что указанная база данных и пользователь уже созданы в вашем PostgreSQL.

## 🚀 Установка

1. Перейдите в **Настройки** (Settings) $\rightarrow$ **Дополнения** (Add-ons) $\rightarrow$ **Магазин дополнений** (Add-on Store) в вашем Home Assistant.
2. Нажмите на меню в правом верхнем углу ($\vdots$) и выберите **Репозитории** (Repositories).
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons/
   ```
4. Нажмите **Добавить** (Add) и закройте окно.
5. Найдите **NocoDB** в списке доступных дополнений и нажмите **Установить** (Install).
6. Перейдите на вкладку **Конфигурация** (Configuration) и настройте параметры подключения к базе данных.
7. Запустите аддон на вкладке **Информация** (Info).

## 🔧 Конфигурация

Пример конфигурации по умолчанию:

```yaml
POSTGRES_HOST: "77b2833f-timescaledb"
POSTGRES_PORT: 5432
POSTGRES_DB: "nocodb"
POSTGRES_USER: "nocodb"
POSTGRES_PASSWORD: "nocodb"
NC_PUBLIC_URL: "http://127.0.0.1:8080"
```

### Описание параметров

| Параметр | Описание | По умолчанию |
| :--- | :--- | :--- |
| `POSTGRES_HOST` | Имя хоста или IP-адрес сервера PostgreSQL. Для аддона TimescaleDB используется `77b2833f-timescaledb`. | `77b2833f-timescaledb` |
| `POSTGRES_PORT` | Порт сервера PostgreSQL. | `5432` |
| `POSTGRES_DB` | Имя базы данных, которую будет использовать NocoDB для хранения метаданных. | `nocodb` |
| `POSTGRES_USER` | Имя пользователя базы данных. | `nocodb` |
| `POSTGRES_PASSWORD` | Пароль пользователя базы данных. | `nocodb` |
| `NC_PUBLIC_URL` | Публичный URL, по которому доступен веб-интерфейс NocoDB (важно для корректной работы ссылок, вебхуков и вложений). Укажите IP-адрес вашего Home Assistant или доменное имя. | `http://127.0.0.1:8080` |

*Примечание: Вы также можете передавать любые другие поддерживаемые [переменные окружения NocoDB](https://docs.nocodb.com/getting-started/self-hosted/environment-variables/), добавив их в конфигурацию в формате YAML — скрипт запуска автоматически экспортирует все указанные ключи в верхнем регистре.*

## 🖥️ Использование

После запуска аддона веб-интерфейс NocoDB будет доступен по адресу:
`http://<IP-адрес-вашего-HA>:8080` (или по нажатию кнопки **Открыть веб-интерфейс** на странице аддона).

При первом входе вам будет предложено создать учетную запись администратора (Email и пароль).


## Благодарности

* Оригинальный проект: [nocodb](https://github.com/nocodb/nocodb)

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
[releases-shield]: https://img.shields.io/github/release/x9132706292/hassos-addons.svg
[releases]: https://github.com/x9132706292/hassos-addons/releases
