# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-12T21:18:52Z** UTC (прогон занял 36 с)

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
| Строк в источниках | 429 |
| Разобрано в конфиги | 374 |
| Уникальных | 374 |
| Endpoint отвечает по TCP | 361 |
| YouTube доступен | 197 |
| + Telegram (HTTP) доступен | 172 |
| + дата-центр Telegram доступен | 172 |
| + скорость ≥ 3.0 Мбит/с | 84 |
| **В итоговом списке** | **84** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| vmess | 48 |
| shadowsocks | 28 |
| vless | 8 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 45 |
| IT | 9 |
| CA | 8 |
| JP | 6 |
| ?? | 4 |
| FR | 4 |
| GB | 3 |
| NL | 2 |
| SE | 1 |
| ES | 1 |
| DE | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🇺🇸[openproxylist.com] vmess-US | vmess | US | 13.81 | 64 | 380 |
| 2 | 🇺🇸[openproxylist.com] vless-US | vless | US | 11.55 | 98 | 395 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 11.36 | 67 | 357 |
| 4 | 🇺🇸[openproxylist.com] vmess-US | vmess | US | 10.74 | 86 | 319 |
| 5 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 10.52 | 70 | 368 |
| 6 | 🇺🇸[openproxylist.com] vmess-US | vmess | US | 10.42 | 85 | 396 |
| 7 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 10.30 | 73 | 360 |
| 8 | 🇺🇸[openproxylist.com] vmess-US | vmess | US | 10.30 | 42 | 311 |
| 9 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 9.61 | 88 | 385 |
| 10 | [🇨🇦] [vm-no-ra] [261212-063022.204] | vmess | CA | 9.53 | 131 | 342 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 53 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
