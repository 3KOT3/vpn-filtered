# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-19T16:17:22Z** UTC (прогон занял 49 с)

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
| Разобрано в конфиги | 385 |
| Уникальных | 385 |
| Endpoint отвечает по TCP | 377 |
| YouTube доступен | 211 |
| + Telegram (HTTP) доступен | 192 |
| + дата-центр Telegram доступен | 192 |
| + скорость ≥ 3.0 Мбит/с | 131 |
| **В итоговом списке** | **131** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| shadowsocks | 74 |
| vmess | 47 |
| vless | 10 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 52 |
| CA | 14 |
| DE | 13 |
| ?? | 12 |
| CH | 11 |
| ES | 5 |
| GB | 4 |
| NL | 4 |
| FR | 3 |
| IS | 2 |
| MD | 2 |
| SE | 1 |
| CZ | 1 |
| IT | 1 |
| PL | 1 |
| BG | 1 |
| UA | 1 |
| HR | 1 |
| IL | 1 |
| JP | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 22.93 | 13 | 355 |
| 2 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 22.76 | 40 | 1937 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 21.85 | 1412 | 581 |
| 4 | [🇺🇸] [vm-no-ra] [261219-131535.262] | vmess | US | 21.71 | 37 | 2286 |
| 5 | [🇺🇸] [vm-no-ra] [261219-131535.185] | vmess | US | 20.80 | 46 | 290 |
| 6 | [🇺🇸] [vl-re-ra] [261219-130813.716] | vless | US | 20.51 | 46 | 302 |
| 7 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 20.15 | 37 | 1362 |
| 8 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 20.05 | 29 | 1022 |
| 9 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 17.90 | 49 | 1518 |
| 10 | 🇨🇦[openproxylist.com] ss-CA | shadowsocks | CA | 15.31 | 61 | 1115 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 63 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
