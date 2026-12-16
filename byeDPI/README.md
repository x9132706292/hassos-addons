# Home Assistant Add-on: ByeDPI

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Локальный SOCKS5-прокси для обхода систем глубокой инспекции пакетов (DPI) без использования VPN, работающий внутри вашего Home Assistant. Аддон основан на оригинальном проекте [hufrea/byedpi](https://github.com/hufrea/byedpi).

![Logo](https://github.com/x9132706292/hassos-addons/raw/main/byeDPI/logo.png)

## ✨ Возможности

* **Локальный SOCKS5-прокси**: Поднимает легковесный прокси-сервер на базе `ciadpi` без необходимости маршрутизации всего трафика через сторонние серверы.
* **Обход DPI на уровне пакетов**: Поддержка фрагментации пакетов (split, disorder), отправки OOB-данных, подмены SNI, модификации HTTP-заголовков и других методов десинхронизации.
* **Минимальное потребление ресурсов**: Написан на чистом C, не требует прав `root` в сети (не использует TUN/TAP интерфейсы или правила `iptables`).
* **Интеграция в локальную сеть**: Может использоваться любыми устройствами в вашей домашней сети или другими аддонами Home Assistant (например, загрузчиками или браузерами), поддерживающими SOCKS5.

## 🚀 Установка

1. Перейдите в ваш Home Assistant: **Настройки** -> **Дополнения** -> **Магазин дополнений**.
2. Нажмите на иконку с тремя точками в правом верхнем углу и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу, найдите **ByeDPI** в списке доступных дополнений и нажмите **Установить**.

## ⚙️ Конфигурация

Аддон работает «из коробки» и запускает `ciadpi` со стандартными параметрами на порту `999`.

### Сетевые порты

По умолчанию SOCKS5-прокси слушает порт `999`. Вы можете изменить внешний порт во вкладке **Конфигурация** (раздел **Сеть**) на странице аддона.

| Порт контейнера | По умолчанию | Описание |
| :--- | :--- | :--- |
| `999/tcp` | `999` | Порт локального SOCKS5 прокси-сервера |

## 🌐 Использование

1. Запустите аддон и убедитесь, что в журнале (Log) нет ошибок запуска.
2. Настройте любое приложение, браузер или другое устройство в вашей локальной сети на использование SOCKS5-прокси со следующими параметрами:
   * **Тип прокси**: `SOCKS5`
   * **Хост / IP**: `<IP_ВАШЕГО_HOME_ASSISTANT>`
   * **Порт**: `999` (или другой порт, заданный в настройках сети аддона)

## 🔗 Полезные ссылки

* [Оригинальный репозиторий ByeDPI (ciadpi)](https://github.com/hufrea/byedpi)
* [Документация по аргументам и стратегиям ByeDPI](https://github.com/hufrea/byedpi#usage)
* [Репозиторий аддонов](https://github.com/x9132706292/hassos-addons)

[releases-shield]: https://img.shields.io/badge/version-2024-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/byeDPI
[aarch64-shield]: https://img.shields.io/badge/aarch64-no-red.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-no-red.svg
[armv7-shield]: https://img.shields.io/badge/armv7-no-red.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg