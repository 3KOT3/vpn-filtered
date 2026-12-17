# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-17T21:38:54Z** UTC (прогон занял 44 с)

## Что проверялось

1. Endpoint принимает TCP-соединение.
2. Через прокси открывается `https://www.youtube.com/generate_204` (ждём HTTP 204).
3. Через прокси открывается `https://core.telegram.org/` (ждём HTTP 200).
4. Через прокси открывается TCP-соединение с дата-центром Telegram (149.154.167.51, 149.154.175.53, 149.154.167.91: 443) — это отсекает прокси, чей IP заблокирован самим Telegram.
5. Скорость туннеля к Google CDN не ниже **3.0 Мбит/с** (скачиваем 512 КБ за не более 15 с).

В список попадают только те конфиги, которые прошли **все** шаги: и YouTube, и Telegram, и скорость.

## Воронка

| Шаг | Осталось |
| --- | ---: |
| Строк в источниках | 450 |
| Разобрано в конфиги | 409 |
| Уникальных | 409 |
| Endpoint отвечает по TCP | 402 |
| YouTube доступен | 279 |
| + Telegram (HTTP) доступен | 256 |
| + дата-центр Telegram доступен | 256 |
| + скорость ≥ 3.0 Мбит/с | 132 |
| **В итоговом списке** | **132** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| vmess | 57 |
| shadowsocks | 54 |
| vless | 21 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 63 |
| CA | 19 |
| IT | 9 |
| ?? | 8 |
| DE | 6 |
| JP | 5 |
| GB | 4 |
| CH | 3 |
| NL | 2 |
| FR | 2 |
| ES | 2 |
| SG | 2 |
| HK | 2 |
| MD | 1 |
| IS | 1 |
| KR | 1 |
| MY | 1 |
| CZ | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 10.38 | 102 | 485 |
| 2 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 9.83 | 97 | 435 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.52 | 97 | 465 |
| 4 | 🇺🇸 United States, Phoenix | [BL] | vless | US | 8.52 | 87 | 495 |
| 5 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.22 | 125 | 402 |
| 6 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.19 | 145 | 443 |
| 7 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 8.01 | 140 | 477 |
| 8 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 7.88 | 126 | 425 |
| 9 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 7.39 | 132 | 415 |
| 10 | 🇺🇸 United States, Phoenix | [BL] | vless | US | 7.22 | 84 | 483 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 40 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
