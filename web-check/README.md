# Home Assistant Add-on: Web check

![Logo](https://github.com/x9132706292/hassos-addons/blob/main/web-check/logo.png?raw=true)

[![GitHub Release][releases-shield]][releases]
![Project Stage][project-stage-shield]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Универсальный OSINT-инструмент для комплексного анализа любых веб-сайтов на базе проекта [lissy93/web-check](https://github.com/lissy93/web-check), упакованный в виде дополнения для Home Assistant OS и Supervised.

## О дополнении

**Web check** позволяет быстро получить подробную техническую информацию о любом домене или веб-сайте через удобный веб-интерфейс в вашей локальной сети.

### Основные возможности анализа

* **Сеть и инфраструктура:** определение геолокации сервера, IP-адреса, ASN, данных WHOIS, DNS-записей (`A`, `AAAA`, `CNAME`, `NS`, `TXT`), DNS-серверов и трассировка маршрута (`Trace Route`).
* **Безопасность и SSL:** проверка SSL/TLS-сертификатов, оценка безопасности TLS, проверка HSTS, HTTP-заголовков безопасности, DNSSEC, наличие файла `security.txt` и определение WAF/фаервола.
* **Веб-стек и контент:** определение используемых технологий и фреймворков (`Tech Stack`), анализ `cookies`, социальных мета-тегов, правил `robots.txt` (`Crawl Rules`), рендеринг скриншота страницы и сводка показателей качества (`Quality Summary`).

## Установка

1. Откройте **Настройки** → **Дополнения** → **Магазин дополнений** в вашем Home Assistant.
2. Нажмите на меню (три точки в правом верхнем углу) и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Найдите **Web check** в списке дополнений и нажмите **Установить**.

## Конфигурация и запуск

Дополнение не требует обязательной предварительной настройки.

### Сетевые порты

| Порт контейнера | Порт хоста (по умолчанию) | Описание |
| :--- | :--- | :--- |
| `3000/tcp` | `3000` | Веб-интерфейс Web check |

После установки нажмите **Запустить** и откройте веб-интерфейс по адресу:

```text
http://<IP-АДРЕС-HOME-ASSISTANT>:3000
```

*(При необходимости внешний порт можно изменить на вкладке **Конфигурация** в разделе «Сеть»).*

## Поддерживаемые архитектуры

* `aarch64`
* `amd64`
* `armhf`
* `armv7`
* `i386`

## Благодарности

* Оригинальный проект: [Alicia Sykes (lissy93/web-check)](https://github.com/lissy93/web-check)

[releases-shield]: https://img.shields.io/badge/version-2026.10.30-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/hassio-addon-web-check
[project-stage-shield]: https://img.shields.io/badge/project%20stage-production%20ready-brightgreen.svg
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
