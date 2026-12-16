# Teable Community Edition для Home Assistant

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Аддон для запуска **Teable Community Edition** в среде Home Assistant OS / Supervised. 

**Teable** — это современная open-source платформа без кода (No-Code), объединяющая удобство таблиц (аналог Airtable) и мощность реляционных баз данных PostgreSQL. Отлично подходит для ведения баз знаний, учёта оборудования умного дома, автоматизаций через API/вебхуки и управления проектами локально на вашем сервере.

![Logo](https://github.com/x9132706292/hassos-addons/blob/main/teable/logo.png?raw=true)

## ✨ Возможности

* **Полноценный No-Code интерфейс:** таблицы, канбан-доски, формы, галереи, календари, связи между таблицами, формулы и фильтрация.
* **Автоматическая миграция БД:** при каждом запуске аддон автоматически применяет актуальные миграции схемы базы данных.
* **Гибкая работа с Redis:** поддержка как внешнего аддона Redis (по умолчанию), так и встроенного локального сервера Redis, если внешний отключён.
* **Готовность к работе:** включает встроенный sandbox-сервис для выполнения скриптов/формул и сервер плагинов.
* **Поддержка архитектур:** `amd64`, `aarch64`, `armv7`, `armhf`, `i386`.

## 📋 Предварительные требования

Для работы Teable требуется база данных **PostgreSQL** (версии 14 или выше). 

Вы можете использовать:
1. Официальный аддон **TimescaleDB** (или другой аддон PostgreSQL) из магазина дополнений Home Assistant (по умолчанию в настройках указан хост `77b2833f-timescaledb`).
2. Внешний сервер PostgreSQL в вашей локальной сети.

> **Важно:** Перед первым запуском Teable убедитесь, что в PostgreSQL уже созданы указанная база данных (например, `teable`) и пользователь с полными правами на неё.

## 🚀 Установка

1. В Home Assistant перейдите в **Настройки** $\rightarrow$ **Дополнения** $\rightarrow$ **Магазин дополнений**.
2. Нажмите на иконку меню в правом верхнем углу ($\vdots$) и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу, найдите **Teable Community Edition** в списке дополнений и нажмите **Установить**.
5. Перейдите на вкладку **Конфигурация**, настройте подключение к PostgreSQL и `PUBLIC_ORIGIN`, затем запустите аддон.

## ⚙️ Конфигурация

### Описание параметров

#### База данных PostgreSQL (обязательно)

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `POSTGRES_HOST` | `str` | `77b2833f-timescaledb` | Имя хоста (slug аддона) или IP-адрес сервера PostgreSQL. |
| `POSTGRES_PORT` | `int` | `5432` | Порт PostgreSQL. |
| `POSTGRES_DB` | `str` | `teable` | Имя базы данных, которую будет использовать Teable. |
| `POSTGRES_USER` | `str` | `teable` | Имя пользователя базы данных. |
| `POSTGRES_PASSWORD` | `password` | `teable` | Пароль пользователя базы данных. |

#### Кэширование Redis

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `REDIS` | `bool` | `true` | Использовать внешний сервер Redis (`true`) или запустить встроенный внутри контейнера (`false`). |
| `REDIS_HOST` | `str` | `2118a69b-redis` | Имя хоста или IP-адрес внешнего Redis (используется при `REDIS: true`). |
| `REDIS_PORT` | `int` | `6379` | Порт внешнего Redis. |
| `REDIS_DB` | `int` | `0` | Номер базы данных Redis. |
| `REDIS_PASSWORD` | `password` | `redis_password` | Пароль от внешнего Redis. |

#### Сетевые настройки

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `PUBLIC_ORIGIN` | `str` | `http://127.0.0.1:3000` | Базовый URL, по которому вы открываете Teable в браузере (например, `http://192.168.1.50:3000` или `https://teable.example.com`). |

### Пример конфигурации (YAML)

```yaml
POSTGRES_HOST: "77b2833f-timescaledb"
POSTGRES_PORT: 5432
POSTGRES_DB: "teable"
POSTGRES_USER: "teable"
POSTGRES_PASSWORD: "SuperSecretDBPassword"
REDIS: true
REDIS_HOST: "2118a69b-redis"
REDIS_PORT: 6379
REDIS_DB: 0
REDIS_PASSWORD: "SuperSecretRedisPassword"
PUBLIC_ORIGIN: "http://192.168.1.100:3000"
```

## 💡 Полезные советы и решение проблем

* **Корректный `PUBLIC_ORIGIN`:** Обязательно замените `http://127.0.0.1:3000` на реальный адрес вашего Home Assistant (или внешний домен, если используете обратный прокси вроде Nginx Proxy Manager / Cloudflare Tunnel). Иначе авторизация, загрузка файлов и ссылки внутри интерфейса будут работать некорректно.
* **Первый запуск занимает время:** При первом старте Teable выполняет инициализацию и миграцию таблиц в PostgreSQL (`Running database migration...`). Это может занять от 30 секунд до пары минут в зависимости от производительности вашего устройства.
* **Встроенный Redis:** Если у вас не установлен отдельный аддон Redis и вы не хотите его ставить, просто переключите параметр `REDIS: false` — аддон автоматически поднимет локальный экземпляр Redis внутри себя и сохранит его данные в `/data/redis-data`.
* **Порт веб-интерфейса:** По умолчанию приложение доступно на порту `3000` (настраивается в разделе **Сеть** на вкладке конфигурации аддона).


## Благодарности

* Оригинальный проект: [teableio/teable](https://github.com/teableio/teable)

[releases-shield]: https://img.shields.io/badge/version-2026.10.30-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/teable
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
