# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-18T11:48:08Z** UTC (прогон занял 47 с)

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
| Разобрано в конфиги | 433 |
| Уникальных | 433 |
| Endpoint отвечает по TCP | 429 |
| YouTube доступен | 207 |
| + Telegram (HTTP) доступен | 193 |
| + дата-центр Telegram доступен | 193 |
| + скорость ≥ 3.0 Мбит/с | 127 |
| **В итоговом списке** | **127** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| shadowsocks | 64 |
| vmess | 60 |
| vless | 3 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 53 |
| CA | 19 |
| ?? | 15 |
| DE | 8 |
| CH | 8 |
| FR | 5 |
| GB | 4 |
| JP | 3 |
| ES | 3 |
| MD | 1 |
| BE | 1 |
| IS | 1 |
| HR | 1 |
| IT | 1 |
| CZ | 1 |
| BG | 1 |
| UA | 1 |
| IL | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | [🇺🇸] [vm-no-ra] [261218-093329.379] | vmess | US | 15.32 | 61 | 1383 |
| 2 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 13.52 | 70 | 1885 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 13.10 | 84 | 333 |
| 4 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 10.59 | 81 | 355 |
| 5 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 10.48 | 108 | 1703 |
| 6 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.67 | 104 | 355 |
| 7 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.61 | 70 | 558 |
| 8 | 🇬🇧[openproxylist.com] ss-GB | shadowsocks | GB | 8.06 | 62 | 506 |
| 9 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 8.02 | 62 | 549 |
| 10 | [🇺🇸] [vm-no-ra] [261218-093437.805] | vmess | US | 7.59 | 2695 | 448 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 17 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
