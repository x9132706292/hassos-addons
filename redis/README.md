# Home Assistant Add-on: Redis

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

![Redis Logo](https://github.com/x9132706292/hassos-addons/raw/main/redis/logo.png)

Высокопроизводительное хранилище структур данных в оперативной памяти (in-memory), используемое в качестве базы данных, кэша и брокера сообщений для Home Assistant.

---

## О дополнении

Данное дополнение разворачивает официальный сервер **Redis 7.2.4** непосредственно внутри вашей среды Home Assistant OS или Supervised. По умолчанию сервер запускается с включенным режимом сохранения данных на диск (`--appendonly yes`), что гарантирует сохранность ваших данных даже после перезагрузки аддона или хоста.

### Основные возможности:
* Работает на базе официального образа `redis:7.2.4`.
* Включена персистентность данных (AOF — Append Only File).
* Поддержка защиты доступа с помощью пароля.
* Встроенная проверка работоспособности контейнера (`HEALTHCHECK`).
* Поддержка всех основных аппаратных архитектур (`amd64`, `aarch64`, `armv7`, `armhf`, `i386`).

---

## Установка

1. Откройте ваш **Home Assistant**.
2. Перейдите в **Настройки** -> **Дополнения** -> **Магазин дополнений**.
3. Нажмите на меню (три точки в правом верхнем углу) и выберите **Репозитории**.
4. Добавьте URL вашего репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
5. Нажмите **Добавить**, затем закройте окно.
6. Найдите **Redis** в списке доступных дополнений и нажмите **Установить**.

---

## Конфигурация

Настройка аддона производится на вкладке **Конфигурация** в интерфейсе Home Assistant.

### Пример конфигурации:

```yaml
password: "your_strong_password_here"
```

### Описание параметров:

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `password` | `password` (необязательно) | `null` | Пароль для подключения к серверу Redis. Если оставить поле пустым (`null`), аутентификация требоваться не будет (не рекомендуется в открытых сетях). |

### Сетевые порты:

* **6379/tcp** — стандартный порт для подключения клиентов к серверу Redis. Вы можете изменить внешний порт в настройках сети дополнения при необходимости.

---

## Использование и подключение

После запуска дополнения другие аддоны, интеграции или внешние сервисы смогут подключаться к Redis, используя следующие параметры:

* **Хост (внутри сети Home Assistant):** `local-redis` или `core-redis` (зависит от префикса репозитория, точное имя хоста указано на вкладке **Информация** вашего аддона).
* **Хост (из локальной сети):** IP-адрес вашего сервера Home Assistant.
* **Порт:** `6379`
* **Пароль:** тот, который вы указали в настройках (если задан).

### Пример строки подключения (URI):
* Без пароля: `redis://homeassistant.local:6379`
* С паролем: `redis://:your_strong_password_here@homeassistant.local:6379`

---

## Поддержка и обратная связь

Если вы столкнулись с ошибками или у вас есть предложения по улучшению, пожалуйста, создайте [Issue](https://github.com/x9132706292/hassos-addons/issues) в этом репозитории.

[releases-shield]: https://img.shields.io/badge/version-7.2.4-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/redis
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
