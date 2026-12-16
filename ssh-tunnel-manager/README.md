# SSH Tunnel Manager для Home Assistant

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Аддон для Home Assistant OS / Supervised, позволяющий удобно настраивать и поддерживать постоянные SSH-туннели прямо из веб-интерфейса. Поддерживает одновременную работу нескольких туннелей, локальный (`-L`), динамический SOCKS5 (`-D`) и обратный (`-R`) проброс портов, а также их комбинации в рамках одного соединения.

![SSH Tunnel Manager Logo](https://github.com/x9132706292/hassos-addons/blob/main/ssh-tunnel-manager/logo.png?raw=true)

---

## ✨ Возможности

* **Три режима работы туннелей:**
  * **Local (`ssh -L`)** — проброс порта с удалённого сервера на хост Home Assistant.
  * **Dynamic (`ssh -D`)** — поднятие локального SOCKS5-прокси через удалённый сервер.
  * **Reverse (`ssh -R`)** — обратный проброс локального порта (например, самого Home Assistant) на удалённый сервер.
  * **Комбинированный режим** — возможность включить сразу несколько типов проброса в одном SSH-соединении.
* **Гибкая аутентификация:**
  * По паролю (с использованием `sshpass`).
  * По приватному ключу OpenSSH (вставляется текстом прямо в конфигурацию), включая поддержку ключей с парольной фразой (`passphrase`).
* **Надёжность и мониторинг:**
  * Автоматическое переподключение при обрыве связи (`auto_reconnect`).
  * Встроенный keep-alive (`ServerAliveInterval=30`, `ServerAliveCountMax=3`) для предотвращения «зависания» мёртвых сессий.
  * Проверка валидности формата приватного ключа при старте (защита от случайной вставки `.ppk` ключей PuTTY и проблем с переносами строк).
* **Поддержка архитектур:** `amd64`, `aarch64`, `armv7`.

---

## 🚀 Установка

1. В Home Assistant перейдите в **Настройки** $\rightarrow$ **Дополнения** $\rightarrow$ **Магазин дополнений**.
2. Нажмите на иконку меню в правом верхнем углу ($\vdots$) и выберите **Репозитории**.
3. Добавьте URL репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
4. Обновите страницу, найдите **SSH Tunnel Manager** в списке дополнений и нажмите **Установить**.

---

## ⚙️ Конфигурация

Аддон работает в режиме `host_network: true`, поэтому все проброшенные локальные и SOCKS-порты становятся доступны как другим аддонам/интеграциям внутри Home Assistant, так и в вашей локальной сети (в зависимости от указанного адреса привязки).

### Описание параметров

Каждый элемент в списке `tunnels` представляет собой отдельный туннель со следующими параметрами:

#### Основные параметры (обязательные)
| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `name` | `str` | — | Уникальное имя туннеля (отображается в логах). |
| `host` | `str` | — | IP-адрес или доменное имя удалённого SSH-сервера. |
| `port` | `int` | `22` | SSH-порт удалённого сервера. |
| `user` | `str` | — | Имя пользователя для подключения по SSH. |
| `auth_type` | `str` | `password` | Тип аутентификации: `password` или `key`. |
| `forward_type` | `list` | `["local"]` | Режим работы: `local`, `dynamic`, `reverse` (можно указать несколько). |
| `auto_reconnect` | `bool` | `true` | Автоматически переподключаться при разрыве соединения (пауза 5 сек). |

#### Параметры аутентификации
| Параметр | Тип | Описание |
| :--- | :--- | :--- |
| `password` | `password` | Пароль пользователя (обязателен при `auth_type: password`). |
| `private_key` | `str` | Содержимое приватного ключа в формате OpenSSH (`-----BEGIN OPENSSH PRIVATE KEY----- ...`). Обязателен при `auth_type: key`. |
| `key_passphrase` | `password` | Парольная фраза от приватного ключа (если ключ зашифрован). |

#### Параметры для `local` (проброс удалённого порта к нам)
| Параметр | Тип | Описание |
| :--- | :--- | :--- |
| `local_port` | `int` | Локальный порт на машине с Home Assistant. |
| `remote_host` | `str` | Целевой хост со стороны удалённого сервера (например, `127.0.0.1` или IP в удалённой сети). |
| `remote_port` | `int` | Целевой порт на `remote_host`. |

#### Параметры для `dynamic` (SOCKS5 прокси)
| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `socks_port` | `int` | — | Локальный порт для SOCKS5-прокси. |
| `socks_bind_address` | `str` | `""` (localhost) | Адрес привязки прокси. Укажите `0.0.0.0`, чтобы прокси был доступен другим устройствам в локальной сети. |

#### Параметры для `reverse` (обратный проброс нашего порта на сервер)
| Параметр | Тип | По умолчанию | Описание |
| :--- | :--- | :--- | :--- |
| `reverse_remote_port` | `int` | — | Порт, который будет открыт на удалённом SSH-сервере. |
| `reverse_local_host` | `str` | `127.0.0.1` | Локальный хост внутри сети Home Assistant, куда пойдёт трафик. |
| `reverse_local_port` | `int` | — | Локальный порт сервиса (например, `8123` для самого Home Assistant). |
| `reverse_bind_address` | `str` | `127.0.0.1` | Интерфейс привязки на удалённом сервере (`0.0.0.0` для доступа извне, требует `GatewayPorts yes` в `sshd_config` сервера). |

---

## 📝 Примеры конфигурации (YAML)

### 1. Локальный проброс по ключу (доступ к удалённой БД или сервису)
Пробрасывает порт `5432` с удалённого сервера на локальный порт `15432` Home Assistant.

```yaml
tunnels:
  - name: remote-postgres
    host: 203.0.113.10
    port: 22
    user: ubuntu
    auth_type: key
    private_key: |
      -----BEGIN OPENSSH PRIVATE KEY-----
      b3BlbnNzaC1rZXktdjEAAAAABG5vbmUAAAAEbm9uZQAAAAAAAAABAAAAMwAAAAtzc2gtZW
      ...ваш приватный ключ...
      -----END OPENSSH PRIVATE KEY-----
    forward_type:
      - local
    local_port: 15432
    remote_host: 127.0.0.1
    remote_port: 5432
    auto_reconnect: true
```

### 2. SOCKS5 прокси для локальной сети (аутентификация по паролю)
Поднимает SOCKS5-прокси на порту `1080`, доступный для всех устройств в домашней сети (`0.0.0.0`).

```yaml
tunnels:
  - name: vps-socks-proxy
    host: my-vps.example.com
    port: 2222
    user: proxyuser
    auth_type: password
    password: SuperSecretPassword
    forward_type:
      - dynamic
    socks_port: 1080
    socks_bind_address: 0.0.0.0
    auto_reconnect: true
```

### 3. Обратный туннель (Reverse) для удалённого доступа к Home Assistant
Пробрасывает веб-интерфейс Home Assistant (`127.0.0.1:8123`) на порт `8123` удалённого VPS.

```yaml
tunnels:
  - name: ha-reverse-access
    host: 203.0.113.10
    user: root
    auth_type: key
    private_key: |
      -----BEGIN OPENSSH PRIVATE KEY-----
      ...ваш приватный ключ...
      -----END OPENSSH PRIVATE KEY-----
    key_passphrase: my_key_password
    forward_type:
      - reverse
    reverse_remote_port: 8123
    reverse_local_host: 127.0.0.1
    reverse_local_port: 8123
    reverse_bind_address: 127.0.0.1
```

### 4. Комбинированный туннель (Local + Dynamic в одном соединении)
Одновременно поднимает SOCKS5-прокси и пробрасывает порт веб-интерфейса роутера из удалённой сети.

```yaml
tunnels:
  - name: office-combo
    host: office.example.com
    user: admin
    auth_type: key
    private_key: |
      -----BEGIN OPENSSH PRIVATE KEY-----
      ...ваш приватный ключ...
      -----END OPENSSH PRIVATE KEY-----
    forward_type:
      - local
      - dynamic
    local_port: 8080
    remote_host: 192.168.1.1
    remote_port: 80
    socks_port: 1085
    socks_bind_address: 127.0.0.1
```

---

## 💡 Полезные советы

* **Формат ключей:** Используйте только ключи в формате **OpenSSH** (начинаются с `-----BEGIN OPENSSH PRIVATE KEY-----` или `-----BEGIN RSA PRIVATE KEY-----`). Ключи PuTTY (`.ppk`) не поддерживаются — предварительно конвертируйте их через PuTTYgen (`Conversions -> Export OpenSSH key`).
* **Публичный доступ при `reverse` пробросе:** Если вы указываете `reverse_bind_address: 0.0.0.0`, убедитесь, что в файле `/etc/ssh/sshd_config` на удалённом сервере раскомментирована и включена опция `GatewayPorts yes` (или `clientspecified`), иначе SSH-сервер привяжет порт только к `127.0.0.1`.
* **Безопасность в логах:** Пароли и парольные фразы автоматически маскируются (`***`) при выводе запускаемых команд в журнал аддона.

[releases-shield]: https://img.shields.io/badge/version-1.1.1-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/ssh-tunnel-manager
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
