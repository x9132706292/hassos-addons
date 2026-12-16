# OnlyOffice Document Server для Home Assistant

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Дополнение для Home Assistant OS и Supervised, которое разворачивает **OnlyOffice Document Server** — мощный офисный пакет для совместного просмотра и редактирования текстовых документов, электронных таблиц и презентаций.

![OnlyOffice Logo](https://github.com/x9132706292/hassos-addons/raw/main/onlyoffice/logo.png)

> **Обратите внимание:** OnlyOffice Document Server — это бэкенд-сервис (сервер документов). Для полноценной работы и хранения файлов его рекомендуется интегрировать с облачными хранилищами (например, Nextcloud, OwnCloud) или другими системами управления файлами.

---

## 📋 Возможности и особенности

* **Полная совместимость с форматами:** поддержка `.docx`, `.xlsx`, `.pptx`, `.odt`, `.ods`, `.odp`, `.pdf` и других популярных форматов.
* **Совместная работа:** редактирование документов в реальном времени с поддержкой комментариев и отслеживания изменений.
* **Гибкая настройка безопасности:** поддержка авторизации по токену (`JWT_SECRET`).
* **Интеграция с томами Home Assistant:** автоматическое монтирование директорий `/share`, `/ssl` и конфигурации аддона.

---

## 🚀 Установка

1. Откройте ваш **Home Assistant**.
2. Перейдите в меню **Настройки (Settings)** $\rightarrow$ **Дополнения (Add-ons)** $\rightarrow$ **Магазин дополнений (Add-on Store)**.
3. Нажмите на иконку с тремя точками в правом верхнем углу и выберите **Репозитории (Repositories)**.
4. Добавьте URL вашего репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
5. Нажмите **Добавить (Add)** и обновите страницу.
6. Найдите **OnlyOffice Document Server** в списке доступных дополнений, откройте его и нажмите **Установить (Install)**.

---

## ⚙️ Конфигурация

После установки перейдите на вкладку **Конфигурация (Configuration)** в настройках дополнения.

Пример базовой конфигурации:

```yaml
jwt_secret: "your_super_secret_jwt_key"
storage_path: "/share/onlyoffice"
log_level: "info"
```

### Описание параметров

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `jwt_secret` | `string` | `""` | Секретный ключ для защиты обмена данными с помощью JSON Web Token (JWT). Настоятельно рекомендуется задать сложный пароль, если сервер доступен извне или подключается к Nextcloud. |
| `storage_path` | `string` | `"/share/onlyoffice"` | Путь внутри контейнера для хранения данных и кэша документов. |
| `log_level` | `list` | `"info"` | Уровень детализации логов. Доступные значения: `info`, `debug`, `warn`, `error`. |

---

## 🌐 Сетевые настройки (Порты)

По умолчанию дополнение использует следующие порты на хосте Home Assistant:

| Порт контейнера | Порт хоста (по умолчанию) | Назначение |
| :--- | :--- | :--- |
| `80/tcp` | `8080` | Основной веб-интерфейс и API сервера документов (HTTP). |
| `443/tcp` | `8443` | Защищенное соединение (HTTPS, опционально). |
| `8000/tcp` | *Не проброшен* | Внутренний порт для проверки работоспособности (healthcheck). |

*Вы можете изменить внешние порты во вкладке **Конфигурация** в разделе «Сеть» (Network).*

---

## 📂 Используемые директории (Volumes)

Дополнение автоматически получает доступ к следующим папкам Home Assistant:

* `/config/onlyoffice` (`addon_config`) — файлы конфигурации дополнения (чтение и запись).
* `/share` (`share`) — общая папка Home Assistant для обмена файлами и хранения данных (чтение и запись).
* `/ssl` (`ssl`) — директория с вашими SSL-сертификатами (только чтение).

---

## 💻 Системные требования

OnlyOffice Document Server является ресурсоемким приложением. Для стабильной работы рекомендуется:

* **Оперативная память (RAM):** минимум 2 ГБ свободной памяти (рекомендуется 4 ГБ+).
* **Процессор:** 2 ядра и более.
* **Поддерживаемые архитектуры:** `amd64`, `aarch64` *(Примечание: официальный образ OnlyOffice официально поддерживает только 64-битные системы `amd64` и `aarch64`, работа на 32-битных платформах `armhf`, `armv7`, `i386` не гарантируется).*

---

## 🔗 Подключение к Nextcloud (Пример)

1. Запустите дополнение и убедитесь, что в логах нет ошибок.
2. Откройте веб-интерфейс по адресу `http://<IP_ВАШЕГО_HA>:8080` — вы должны увидеть страницу приветствия *«ONLYOFFICE Docs is running»*.
3. В Nextcloud установите официальное приложение **ONLYOFFICE**.
4. Перейдите в настройки Nextcloud $\rightarrow$ **ONLYOFFICE** и укажите:
   * **Адрес ONLYOFFICE Docs:** `http://<IP_ВАШЕГО_HA>:8080/` (или ваш внешний домен через обратный прокси).
   * **Секретный ключ (JWT):** значение, которое вы указали в параметре `jwt_secret`.

---

## 🛠 Устранение неполадок

* **Ошибка при запуске или долгая загрузка:** Первый запуск занимает от 1 до 3 минут, так как внутри контейнера инициализируются PostgreSQL, RabbitMQ и Nginx. Проверьте вкладку **Журнал (Log)**.
* **Проблемы с Mixed Content (HTTP/HTTPS):** Если ваш Nextcloud или Home Assistant работает по HTTPS, а OnlyOffice открывается по HTTP (`8080`), браузер заблокирует подключение. Настройте обратный прокси (например, *Nginx Proxy Manager*) с SSL-сертификатом для порта `8080`.

[releases-shield]: https://img.shields.io/badge/version-1.0.0-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/onlyoffice
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
