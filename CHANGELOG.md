<p align="center">
  <img src="https://raw.githubusercontent.com/specterceo/SoundCore/main/media/soundcore.png" width="100%" alt="SoundCore — неофициальный клиент SoundCloud для Windows x64">
</p>

<p align="center">
  <a href="https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SoundCore-Setup-1.0.1.exe"><img src="https://raw.githubusercontent.com/specterceo/SoundCore/main/media/download.png" width="252" alt="Скачать полный установщик SoundCore для Windows"></a>
  &nbsp;
  <a href="https://t.me/sound0core"><img src="https://raw.githubusercontent.com/specterceo/SoundCore/main/media/telegram.png" width="196" alt="Официальный Telegram-канал SoundCore"></a>
</p>

<p align="center">
  <strong>SoundCore 1.0.1</strong> &nbsp;·&nbsp; Windows 10 / 11 x64 &nbsp;·&nbsp; 101 МБ &nbsp;·&nbsp; <a href="https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt">SHA-256</a>
</p>

<p align="center">
  <a href="https://github.com/specterceo/SoundCore/releases"><img src="https://img.shields.io/github/downloads/specterceo/SoundCore/total?style=flat-square&label=%D0%92%D1%81%D0%B5%D0%B3%D0%BE%20%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D0%BA&color=FF5500&labelColor=18181B" alt="Всего загрузок SoundCore"></a>
  &nbsp;
  <a href="https://github.com/specterceo/SoundCore/releases/tag/v1.0.1"><img src="https://img.shields.io/github/downloads/specterceo/SoundCore/v1.0.1/total?style=flat-square&label=%D0%97%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D0%BA%201.0.1&color=27272A&labelColor=18181B" alt="Загрузок версии 1.0.1"></a>
</p>

## Обновление 1.0.1 · 13 декабря 2026

**[Скачать полный установщик 1.0.1](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SoundCore-Setup-1.0.1.exe)** · [Официальный Telegram @sound0core](https://t.me/sound0core)

- **Стабильная настройка Cloudflare Worker**: увеличено окно ожидания активации нового адреса `workers.dev` до 90 секунд (до 14 попыток с паузами), чтобы клиент не удалял новый релей при задержке DNS или TLS.
- **Понятная диагностика ошибок**: разделены ошибки доступности адреса Worker (DNS/TLS/HTTP), проверки защиты секретным ключом (`401`) и доступа к SoundCloud через релей.
- **Изолированная проверка релея**: проверка нового Worker выполняется в отдельной сессии без кэша и с очисткой DNS-кэша.

## Перед установкой

| Файл | Проверка / VirusTotal |
| --- | --- |
| **Полный установщик** · SoundCore-Setup-1.0.1.exe | Отчёт VirusTotal пока не загружался · [SHA-256](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt) |
| Веб-установщик · SoundCore-WebSetup.exe *(без изменений с 1.0.0)* | [3 из 66](https://www.virustotal.com/gui/file/56e0147dcc0f7f08a3dd210bf4438f481770521020db1842456f535116fde2ee) · 13 декабря 2026 |

> [!WARNING]
> Веб-установщик отметили CrowdStrike Falcon, SecureAge и SentinelOne (Static ML). Причина не подтверждена. Пока рекомендуем **полный установщик**. Оба EXE без подписи Windows Authenticode. Не отключайте защиту компьютера.

Результаты сканирования могут меняться. Отсутствие срабатываний не гарантирует безопасность.

Для обычной установки достаточно **SoundCore-Setup-1.0.1.exe**. [Сверь SHA-256](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt) перед запуском. Файл stable.txt предназначен для проверки обновлений. Автоматические архивы Source code содержат публичную документацию и изображения. Код клиента закрыт.

Клиент проверяет обновления при запуске и каждые шесть часов. Встроенное предложение открывает веб-установщик. Можно выбрать «Позже» и скачать полный пакет вручную. Веб-установщик проверяет подпись списка обновлений и SHA-256 пакета. Для установки нужно подтверждение.

[Галерея и установка](https://github.com/specterceo/SoundCore#readme) · [Конфиденциальность](https://github.com/specterceo/SoundCore/blob/main/PRIVACY.md) · [Сообщить об ошибке](https://github.com/specterceo/SoundCore/issues/new)
