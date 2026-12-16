# Home Assistant Add-on: Networking Toolbox

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

![Networking Toolbox Logo](https://github.com/x9132706292/hassos-addons/raw/main/networking-toolbox/logo.png)

**Networking Toolbox** — это универсальный набор из более чем 100 сетевых утилит и инструментов для системных администраторов и сетевых инженеров, работающий локально прямо внутри вашего Home Assistant.

Аддон основан на оригинальном проекте с открытым исходным кодом: [Lissy93/networking-toolbox](https://github.com/Lissy93/networking-toolbox).

![Networking Toolbox Logo](logo.jpg)

---

## ✨ Возможности

* **100+ сетевых инструментов:** Калькуляторы подсетей (IPv4/IPv6 CIDR), DNS-утилиты, генераторы и валидаторы конфигураций, конвертеры форматов, инструменты диагностики и проверки безопасности.
* **Полностью автономная работа (Offline-first):** Все вычисления и инструменты работают локально на вашем сервере без зависимости от сторонних облачных сервисов.
* **Удобный интерфейс:** Поддержка тем оформления, настраиваемые макеты, закладки для избранных инструментов, мультиязычность и адаптация под мобильные устройства.

---

## 🚀 Установка

1. Нажмите на кнопку ниже, чтобы добавить репозиторий в ваш экземпляр Home Assistant:

   [![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fx9132706292%2Fhassos-addons)

   *Или добавьте репозиторий вручную через **Настройки → Дополнения → Магазин дополнений → ⋮ (в правом верхнем углу) → Репозитории**, указав URL:*
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
2. Найдите в списке **Networking Toolbox** и нажмите **Установить**.
3. После завершения установки нажмите **Запустить**.
4. Откройте веб-интерфейс по адресу `http://<IP_ВАШЕГО_HOME_ASSISTANT>:3000` (или нажмите **Открыть веб-интерфейс** на странице аддона).

---

## ⚙️ Конфигурация

Аддон не требует обязательной настройки перед запуском и готов к работе «из коробки».

### Сетевые порты

| Порт | Описание |
| :--- | :--- |
| `3000/tcp` | Порт веб-сервера интерфейса Networking Toolbox (при необходимости можно изменить в разделе **Сеть** на вкладке конфигурации аддона). |

---

## 🔗 Полезные ссылки

* [Оригинальный репозиторий Networking Toolbox (Lissy93)](https://github.com/Lissy93/networking-toolbox)
* [Демо-версия оригинального проекта](https://networkingtoolbox.net)
* [Репозиторий аддонов x9132706292/hassos-addons](https://github.com/x9132706292/hassos-addons)

---

[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
[releases-shield]: https://img.shields.io/badge/version-1.6.0-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/networking-toolbox