# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-19T20:44:04Z** UTC (прогон занял 46 с)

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
| Строк в источниках | 449 |
| Разобрано в конфиги | 380 |
| Уникальных | 380 |
| Endpoint отвечает по TCP | 378 |
| YouTube доступен | 259 |
| + Telegram (HTTP) доступен | 236 |
| + дата-центр Telegram доступен | 236 |
| + скорость ≥ 3.0 Мбит/с | 153 |
| **В итоговом списке** | **153** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| shadowsocks | 77 |
| vmess | 50 |
| vless | 26 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 52 |
| CA | 20 |
| DE | 18 |
| ?? | 10 |
| CH | 10 |
| GB | 8 |
| ES | 5 |
| JP | 4 |
| NL | 4 |
| IT | 3 |
| MD | 2 |
| BE | 2 |
| FR | 2 |
| AE | 2 |
| PL | 2 |
| IL | 2 |
| IS | 1 |
| SE | 1 |
| HR | 1 |
| FI | 1 |
| PT | 1 |
| AU | 1 |
| BG | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🇺🇸 United States, Los Angeles | 🌐 | [BL] | vless | US | 26.83 | 31 | 385 |
| 2 | 🇺🇸 United States, Los Angeles | [BL] | vless | US | 18.62 | 29 | 364 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 16.16 | 62 | 371 |
| 4 | 🇬🇧[openproxylist.com] vmess-GB | vmess | GB | 13.69 | 60 | 518 |
| 5 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 13.21 | 62 | 515 |
| 6 | 🇺🇸 United States, Los Angeles | [BL] | vless | US | 12.51 | 63 | 421 |
| 7 | [🇺🇸] [vl-re-ra] [261219-205328.165] | vless | US | 12.22 | 78 | 330 |
| 8 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 11.80 | 123 | 415 |
| 9 | 🏳[openproxylist.com] ss- | shadowsocks | ?? | 11.38 | 104 | 496 |
| 10 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 11.18 | 128 | 411 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 65 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
