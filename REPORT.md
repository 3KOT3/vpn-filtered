# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-18T17:08:15Z** UTC (прогон занял 33 с)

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
| Разобрано в конфиги | 363 |
| Уникальных | 363 |
| Endpoint отвечает по TCP | 355 |
| YouTube доступен | 189 |
| + Telegram (HTTP) доступен | 141 |
| + дата-центр Telegram доступен | 141 |
| + скорость ≥ 3.0 Мбит/с | 102 |
| **В итоговом списке** | **102** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| shadowsocks | 52 |
| vmess | 39 |
| vless | 11 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 52 |
| CA | 10 |
| DE | 8 |
| ?? | 7 |
| CH | 6 |
| FR | 4 |
| GB | 3 |
| NL | 3 |
| JP | 3 |
| BE | 1 |
| IS | 1 |
| ES | 1 |
| IT | 1 |
| PT | 1 |
| SE | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🇬🇧[openproxylist.com] ss-GB | shadowsocks | GB | 23.92 | 30 | 481 |
| 2 | 🇺🇸 United States, Los Angeles | [BL] | vless | US | 20.81 | 30 | 465 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 18.12 | 31 | 626 |
| 4 | 🇺🇸 United States, Los Angeles | [BL] | vless | US | 15.04 | 67 | 991 |
| 5 | 🇺🇸 United States, Los Angeles | 🌐 | [BL] | vless | US | 13.57 | 66 | 1431 |
| 6 | 🇺🇸 United States, Los Angeles | [BL] | vless | US | 13.46 | 65 | 401 |
| 7 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 13.34 | 77 | 1116 |
| 8 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 12.42 | 82 | 2191 |
| 9 | 🇺🇸[openproxylist.com] vmess-US | vmess | US | 12.25 | 68 | 460 |
| 10 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 11.60 | 99 | 1423 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 83 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
