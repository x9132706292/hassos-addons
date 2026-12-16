# Home Assistant Add-on: Xray VLESS WS

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Аддон для **Home Assistant Operating System (HassOS)**, запускающий входящий прокси-сервер **Xray** по протоколу **VLESS** с транспортом **WebSocket (`ws`)** на базе образа `taoziyoyo2566/xray-docker:latest`.

![XRay-vless Add-on Logo](https://github.com/x9132706292/hassos-addons/blob/main/xray-vless/logo.png?raw=true)

## Особенности реализации

* **Входящее подключение (`inbound`):** `VLESS` поверх `WebSocket` (`security: "none"`, `decryption: "none"`).
* **Сетевой режим:** `host_network: true` — аддон использует сетевой стек хоста Home Assistant и прослушивает порт, указанный в `listen_port`.
* **Поддерживаемые архитектуры:** `amd64`, `aarch64`, `armv7`.
* **DNS и маршрутизация:**
  * Используются DNS-серверы `1.1.1.1` и `8.8.8.8` (`domainStrategy: "IPIfNonMatch"`).
  * Запросы на порт `53`, а также домены и IP-адреса зоны `RU` (`geosite:category-ru`, `.ru`, `.su`, `.рф`, `geoip:ru`) направляются напрямую (`direct` / `freedom`).
  * Обращения к приватным подсетям (`geoip:private`) блокируются (`blocked` / `blackhole`).

## Установка

1. В Home Assistant перейдите в **Настройки → Дополнения → Магазин дополнений**.
2. В меню справа сверху (`⋮`) выберите **Репозитории** и добавьте URL:
   ```text
   https://github.com/x9132706292/hassos-addons/
   ```
3. Найдите **Xray VLESS WS** в списке дополнений и нажмите **Установить**.
4. Перейдите на вкладку **Конфигурация**, задайте собственные параметры (обязательно замените `uuid`) и запустите дополнение.

## Параметры конфигурации

| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `uuid` | `str` | `9f63134c-3a67-4021-818a-b6357a282571` | Уникальный идентификатор клиента (UUID) для аутентификации в VLESS. Обязательно сгенерируйте свой перед запуском. |
| `ws_path` | `str` | `/clients` | Путь WebSocket (`wsSettings.path`), по которому принимаются входящие подключения. |
| `listen_port` | `int` (`1–65535`) | `10085` | Порт на хосте, который прослушивает Xray. |

Пример конфигурации в интерфейсе Home Assistant:

```yaml
uuid: "ваш-сгенерированный-uuid"
ws_path: "/clients"
listen_port: 10085
```

## Рекомендации по безопасности

* **Обязательно смените `uuid`:** значение по умолчанию предназначено только для первоначальной проверки работоспособности.
* **Используйте TLS-терминацию:** в конфигурации Xray задан режим `security: "none"`. При публикации сервиса в интернет проксируйте трафик через обратный прокси с HTTPS/WSS (например, Nginx, Caddy или Cloudflare Tunnel), передавая запросы по пути `ws_path` на `127.0.0.1:10085`.


[releases-shield]: https://img.shields.io/badge/version-1.0.0-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/xray-vless
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
