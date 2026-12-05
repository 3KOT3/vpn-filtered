# Отфильтрованный список VPN-конфигов

Обновлено: **2026-12-05T14:56:27Z** UTC (прогон занял 61 с)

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
| Строк в источниках | 408 |
| Разобрано в конфиги | 367 |
| Уникальных | 367 |
| Endpoint отвечает по TCP | 346 |
| YouTube доступен | 217 |
| + Telegram (HTTP) доступен | 195 |
| + дата-центр Telegram доступен | 195 |
| + скорость ≥ 3.0 Мбит/с | 87 |
| **В итоговом списке** | **87** |

## По протоколам

| Протокол | В списке |
| --- | ---: |
| shadowsocks | 30 |
| vmess | 30 |
| vless | 27 |

## По странам

| Страна | В списке |
| --- | ---: |
| US | 36 |
| CA | 10 |
| IT | 10 |
| FR | 6 |
| CH | 5 |
| SE | 5 |
| DE | 4 |
| GB | 3 |
| JP | 3 |
| NL | 2 |
| ?? | 1 |
| AT | 1 |
| ES | 1 |

## Самые быстрые

| # | Имя | Протокол | Страна | Мбит/с | YouTube, мс | Telegram, мс |
| ---: | --- | --- | --- | ---: | ---: | ---: |
| 1 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 15.07 | 67 | 354 |
| 2 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 13.57 | 76 | 362 |
| 3 | 🇺🇸[openproxylist.com] ss-US | shadowsocks | US | 13.53 | 71 | 376 |
| 4 | [🇨🇦] [vm-no-ra] [261205-022620.914] | vmess | CA | 12.57 | 91 | 514 |
| 5 | 🇺🇸 United States, Sulphur Springs | [BL] | vless | US | 12.09 | 111 | 369 |
| 6 | 🇺🇸 United States, Flatlands | [BL] | vless | US | 11.93 | 89 | 322 |
| 7 | 🇺🇸 United States, Flatlands | [BL] | vless | US | 11.85 | 115 | 320 |
| 8 | 🇺🇸 United States, Sulphur Springs | [BL] | vless | US | 11.84 | 106 | 402 |
| 9 | [🇨🇦] [vm-no-ra] [261205-022620.251] | vmess | CA | 11.38 | 95 | 346 |
| 10 | [🇺🇸] [vl-re-ra] [261205-021803.331] | vless | US | 11.19 | 98 | 519 |

## Что не удалось проверить

| Причина | Конфигов |
| --- | ---: |
| transport-xhttp-unsupported | 40 |

## Ссылки

- Обычный список: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1.txt
- Base64-подписка: https://github.com/3KOT3/vpn-filtered/raw/refs/heads/main/1-base64.txt
