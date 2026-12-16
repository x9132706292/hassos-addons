# Home Assistant Add-on: Shlink

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

**Shlink** — это мощный self-hosted сервис для сокращения ссылок, позволяющий полностью контролировать ваши короткие URL под собственными доменами и собирать детальную статистику переходов.

![Shlink Logo](https://github.com/x9132706292/hassos-addons/raw/main/shlink/logo.png)

---

## 📋 Предварительные требования

Для работы аддона требуется внешняя база данных. Вы можете использовать один из официальных или сторонних аддонов Home Assistant:
* **PostgreSQL / TimescaleDB** (рекомендуется, настроено по умолчанию)
* **MariaDB / MySQL**
* **Microsoft SQL Server**

> **Важно:** Перед первым запуском Shlink убедитесь, что вы создали пустую базу данных (например, `shlink`) и пользователя с полными правами доступа к ней.

---

## 🚀 Установка

1. Перейдите в **Настройки** -> **Дополнения** -> **Магазин дополнений** в вашем Home Assistant.
2. Нажмите на иконку меню в правом верхнем углу (три точки) и выберите **Репозитории**.
3. Добавьте URL этого репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Найдите аддон **Shlink** в списке, нажмите на него и выберите **Установить**.

---

## ⚙️ Конфигурация

Пример базовой конфигурации аддона:

```yaml
DB_DRIVER: "postgres"
DB_HOST: "77b2833f-timescaledb"
DB_PORT: 5432
DB_NAME: "shlink"
DB_USER: "shlink"
DB_PASSWORD: "your_secure_password"
DEFAULT_DOMAIN: "s.example.com"
INITIAL_API_KEY: "your-initial-api-key"
GEOLITE_LICENSE_KEY: ""
IS_HTTPS_ENABLED: false
```

### Описание параметров

| Параметр | Обязательный | Описание |
| :--- | :---: | :--- |
| `DB_DRIVER` | Да | Тип используемой СУБД. Доступные значения: `postgres`, `mysql`, `maria`, `mssql`. |
| `DB_HOST` | Да | Хост или IP-адрес сервера баз данных (для аддонов HA используйте их hostname, например `core-mariadb` или `77b2833f-timescaledb`). |
| `DB_PORT` | Да | Порт базы данных (по умолчанию `5432` для PostgreSQL, `3306` для MariaDB/MySQL). |
| `DB_NAME` | Да | Имя базы данных, созданной для Shlink. |
| `DB_USER` | Да | Имя пользователя базы данных. |
| `DB_PASSWORD` | Да | Пароль пользователя базы данных. |
| `DEFAULT_DOMAIN` | Да | Основной домен, который будет использоваться для генерации коротких ссылок. |
| `INITIAL_API_KEY` | Нет | Начальный API-ключ, который будет автоматически создан при первом запуске для управления через веб-клиент или API. |
| `GEOLITE_LICENSE_KEY` | Нет | Лицензионный ключ MaxMind GeoLite2 для определения геолокации посетителей. Если оставить пустым, загрузка базы геолокации будет пропущена. |
| `IS_HTTPS_ENABLED` | Да | Укажите `true`, если трафик до Shlink идет по HTTPS (например, через Reverse Proxy / Nginx Proxy Manager). |

### Сетевые настройки (Ports)

По умолчанию сервис запускается на порту **8080** (`8080/tcp`). Вы можете изменить внешний порт во вкладке **Конфигурация** -> **Сеть**.

---

## 🖥️ Управление и Веб-интерфейс

Сам аддон предоставляет только бэкенд и API. Для удобного создания ссылок и просмотра аналитики через браузер вы можете:
1. Использовать официальный веб-клиент: [app.shlink.io](https://app.shlink.io/) (подключается напрямую к вашему серверу по URL и `INITIAL_API_KEY`).
2. Развернуть собственный экземпляр `shlink-web-client` в Docker или через другой аддон.

---

## 🔗 Полезные ссылки

* [Официальный сайт Shlink](https://shlink.io/)
* [Документация Shlink](https://shlink.io/documentation/)
* [Исходный код Shlink на GitHub](https://github.com/shlinkio/shlink)

[releases-shield]: https://img.shields.io/badge/version-5-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/shlink
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
