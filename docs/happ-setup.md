# Настройка Happ и v2rayTun на iOS, Android, macOS, Windows и Apple TV (2026)

Короткая инструкция по выбору клиента на базе Xray и подключению подписки VLESS REALITY.

## Какое приложение поставить

| Платформа | Основной вариант | Альтернатива |
| :--- | :--- | :--- |
| iOS (iPhone / iPad) | Happ (App Store) | v2rayTun, Streisand |
| Android | Happ (Google Play / APK) | v2rayTun, Hiddify |
| macOS | Happ / v2rayTun | Hiddify |
| Windows | v2rayTun / Hiddify | Happ Desktop |
| Linux | Hiddify / Nekoray | Xray-core CLI |
| Apple TV / Android TV | Happ (tvOS / Android TV) | v2rayTun TV |

## Быстрое подключение на телефоне

1. Установите Happ или v2rayTun из официального магазина приложений.
2. Откройте личный кабинет [Upstream](https://upstreamnvm.ru/lk?src=gh_hub) (работает с сайта без Telegram) или Telegram-бот [@upstream_vpn_bot](https://t.me/upstream_vpn_bot?start=src_gh_hub) и активируйте бесплатный тест на 7 дней.
3. Нажмите кнопку импорта в 1 клик, чтобы профиль сам добавился в приложение. Если удобнее вручную, скопируйте ссылку подписки и в приложении нажмите `+` -> Добавить из буфера обмена.
4. Включите профиль и подтвердите создание сетевой конфигурации в системе.

## Раздельная маршрутизация (банки и РФ-сайты напрямую)

Если настраиваете свой сервер без встроенных правил:
1. Откройте раздел Routing / Маршрутизация в настройках клиента.
2. Добавьте домены из [`../routing/ru-direct-domains.txt`](../routing/ru-direct-domains.txt) в правило Direct (или примените JSON из [`../routing/ru-direct-xray.json`](../routing/ru-direct-xray.json)).
3. Переподключите профиль и проверьте, что Госуслуги и приложение банка открываются без ошибок.

В профилях Upstream правила `geo-direct` уже встроены в саму подписку.

## Подключение на Apple TV и Android TV

1. Поставьте Happ на приставку или телевизор.
2. Выберите добавление подписки по QR-коду.
3. Откройте личный кабинет на телефоне и отсканируйте QR-код. После импорта маршруты будут обновляться сами.
