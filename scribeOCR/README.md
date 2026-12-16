# Home Assistant Add-on: Scribe OCR

[![GitHub Release][releases-shield]][releases]
![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Веб-интерфейс для распознавания текста (OCR), вычитки результатов и создания полностью оцифрованных документов прямо внутри вашей экосистемы Home Assistant.

![Scribe OCR Logo](https://github.com/x9132706292/hassos-addons/raw/main/scribeOCR/logo.png)

## О проекте

Это дополнение разворачивает локальный экземпляр **[Scribe OCR](https://github.com/scribeocr/scribeocr)** — мощного инструмента с открытым исходным кодом для оптического распознавания символов и работы с документами. 

### Основные возможности:
* **Локальное распознавание (OCR):** Обработка изображений и PDF-документов без передачи данных в сторонние облачные сервисы.
* **Удобная вычитка и редактирование:** Встроенный интерфейс для проверки и исправления распознанного текста поверх оригинала.
* **Экспорт документов:** Сохранение результатов в различных форматах (текст, PDF с текстовым слоем, hOCR и др.).
* **Поддержка множества архитектур:** Работает на Raspberry Pi, мини-ПК (x86/x64) и других устройствах под управлением Home Assistant OS.

---

## Установка

1. Откройте ваш **Home Assistant**.
2. Перейдите в меню **Настройки (Settings)** -> **Дополнения (Add-ons)** -> **Магазин дополнений (Add-on Store)**.
3. Нажмите на иконку меню в правом верхнем углу (`⋮`) и выберите **Репозитории (Repositories)**.
4. Добавьте URL этого репозитория:
   ```text
   https://github.com/x9132706292/hassos-addons
   ```
5. Нажмите **Добавить (Add)**, затем **Закрыть (Close)**.
6. Обновите страницу магазина дополнений, найдите **Scribe OCR** и нажмите **Установить (Install)**.

---

## Настройка

Дополнение готово к работе «из коробки» и не требует обязательной настройки параметров. 

### Сетевые порты

По умолчанию веб-интерфейс доступен по порту `8080`. При необходимости вы можете изменить внешний порт в разделе **Конфигурация (Configuration)** -> **Сеть (Network)** на странице дополнения:

| Порт контейнера | Порт по умолчанию | Описание |
| :--- | :--- | :--- |
| `8080/tcp` | `8080` | Порт веб-сервера Scribe OCR |

---

## Использование

1. После установки перейдите на вкладку **Информация (Info)** дополнения и нажмите **Запустить (Start)**.
2. Дождитесь запуска сервера (можно проверить во вкладке **Журнал (Log)**).
3. Нажмите **Открыть веб-интерфейс (Open Web UI)** или перейдите в браузере по адресу:
   ```text
   http://<IP-адрес-вашего-Home-Assistant>:8080
   ```
4. Перетащите файлы (изображения или PDF) в выделенную область интерфейса или нажмите **Select Files**, чтобы начать распознавание.

---

## Поддержка и обратная связь

* **Исходный код Scribe OCR:** [github.com/scribeocr/scribeocr](https://github.com/scribeocr/scribeocr)
* **Проблемы с дополнением (Issues):** Если вы столкнулись с ошибкой при установке или работе самого аддона в Home Assistant, пожалуйста, создайте обращение в [этом репозитории](https://github.com/x9132706292/hassos-addons/issues).

---

## Лицензия

Данное дополнение распространяется под открытой лицензией. Оригинальный проект Scribe OCR распространяется в соответствии с лицензией, указанной в его официальном репозитории.

[releases-shield]: https://img.shields.io/badge/version-0.0.1-blue.svg
[releases]: https://github.com/x9132706292/hassos-addons/tree/main/scribeOCR
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
