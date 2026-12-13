<p align="center">
  <img src="media/soundcore.png" width="100%" alt="SoundCore — неофициальный клиент SoundCloud для Windows x64">
</p>

<p align="center">
  <a href="https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SoundCore-Setup-1.0.1.exe"><img src="media/download.png" width="252" alt="Скачать полный установщик SoundCore для Windows"></a>
  &nbsp;
  <a href="https://t.me/sound0core"><img src="media/telegram.png" width="196" alt="Официальный Telegram-канал SoundCore"></a>
</p>

<p align="center">
  <strong>SoundCore 1.0.1</strong> &nbsp;·&nbsp; Windows 10 / 11 x64 &nbsp;·&nbsp; 101 МБ &nbsp;·&nbsp; <a href="https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt">SHA-256</a>
</p>

<p align="center">
  <a href="https://github.com/specterceo/SoundCore/releases"><img src="https://img.shields.io/github/downloads/specterceo/SoundCore/total?style=flat-square&label=%D0%92%D1%81%D0%B5%D0%B3%D0%BE%20%D0%B7%D0%B0%D0%B3%D1%80%D1%83%D0%B7%D0%BE%D0%BA&color=FF5500&labelColor=18181B" alt="Всего загрузок SoundCore"></a>
  &nbsp;
  <a href="https://github.com/specterceo/SoundCore/releases/latest"><img src="https://img.shields.io/github/downloads/specterceo/SoundCore/latest/total?style=flat-square&label=%D0%9F%D0%BE%D1%81%D0%BB%D0%B5%D0%B4%D0%BD%D1%8F%D1%8F%20%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=27272A&labelColor=18181B" alt="Загрузок последней версии"></a>
</p>

<p align="center">
  <a href="https://github.com/specterceo/SoundCore/releases">Все версии</a> &nbsp; · &nbsp; <a href="SECURITY.md">Безопасность</a> &nbsp; · &nbsp; <a href="https://github.com/specterceo/SoundCore/issues">Сообщить об ошибке</a>
</p>

Открой любимый альбом, поставь следующий трек в очередь и читай текст рядом с плеером. Когда захочется новой музыки, включи «Мою волну» и выбери, как часто встречать незнакомые имена.

[![Главная SoundCore с библиотекой, подборками и плеером](media/01-home.png)](media/01-home.png)

## Внутри SoundCore

| Моя волна | Ambient |
| :--- | :--- |
| [![Настроение и баланс рекомендаций](media/03-wave.png)](media/03-wave.png) | [![Полноэкранный режим Ambient](media/02-ambient.png)](media/02-ambient.png) |
| Выбери настроение, скрой недавние треки или добавь больше открытий. | Разверни обложку на весь экран. Визуализация реагирует на музыку, когда доступен аудиосигнал. |

| Эквалайзер | Статистика |
| :--- | :--- |
| [![Эквалайзер и звуковые эффекты](media/05-sound.png)](media/05-sound.png) | [![Пример личной статистики](media/04-stats.png)](media/04-stats.png) |
| Настрой частоты вручную, выбери пресет или попробуй Slowed + Reverb. | Посмотри, кто чаще звучал у тебя в плеере и сколько раз ты запускал треки за неделю. |

<sub>На снимках демопрофиль с примером статистики. Нажми на изображение, чтобы рассмотреть детали.</sub>

**Тексты песен.** Строки с таймкодами переключаются вместе с треком. Можно развернуть текст на весь экран и включить перевод. Доступность текста и точность синхронизации зависят от записи и источника.

**Оформление и Discord.** Выбери классический оранжевый акцент или цвета текущей обложки. В настройках можно включить отображение исполнителя в Discord.

## Установка

1. Скачай [SoundCore-Setup-1.0.1.exe](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SoundCore-Setup-1.0.1.exe) и сверь контрольную сумму.
2. Запусти мастер установки. Если SoundCloud доступен в твоей сети, при первом запуске выбери прямое подключение.
3. Открой «Мою волну» или вставь ссылку на трек в строку поиска.

| Файл | Проверка / VirusTotal |
| --- | --- |
| **Полный установщик** · SoundCore-Setup-1.0.1.exe | Отчёт VirusTotal пока не загружался · [SHA-256](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt) |
| Веб-установщик · SoundCore-WebSetup.exe *(без изменений с 1.0.0)* | [3 из 66](https://www.virustotal.com/gui/file/56e0147dcc0f7f08a3dd210bf4438f481770521020db1842456f535116fde2ee) · 13 декабря 2026 |

> [!WARNING]
> Веб-установщик отметили CrowdStrike Falcon, SecureAge и SentinelOne (Static ML). Причина не подтверждена. Пока рекомендуем **полный установщик**. Оба EXE без подписи Windows Authenticode. Не отключайте защиту компьютера.

Результаты сканирования могут меняться. Отсутствие срабатываний не гарантирует безопасность.

<details>
<summary><strong>Как сверить SHA-256 в Windows?</strong></summary>

Открой PowerShell в папке загрузок и выполни команду

~~~powershell
Get-FileHash .\SoundCore-Setup-1.0.1.exe -Algorithm SHA256
~~~

Сравни результат с первой строкой [SHA256SUMS.txt](https://github.com/specterceo/SoundCore/releases/download/v1.0.1/SHA256SUMS.txt). Если значения отличаются, не запускай файл. Совпадение подтверждает целостность скачанного пакета.

</details>

<details>
<summary><strong>Как обновиться?</strong></summary>

SoundCore проверяет GitHub после запуска и каждые шесть часов. В настройках есть кнопка «Проверить обновления». Установка требует подтверждения.

Встроенное предложение открывает веб-установщик на .NET Framework 4.8. С учётом предупреждения выше выбери «Позже» и скачай полный пакет из [последнего релиза](https://github.com/specterceo/SoundCore/releases/latest). Подробнее о проверке подписи списка обновлений — в [разделе безопасности](SECURITY.md).

</details>

<details>
<summary><strong>Нужны ли Cloudflare и Python?</strong></summary>

При прямом подключении Cloudflare не нужен. При выборе релея используй только собственный или доверенный Worker. Через него могут проходить авторизованные запросы.

Python с моделью Whisper нужен только для дополнительной локальной синхронизации текста по аудио. Готовые тексты с таймкодами работают без него.

</details>

## На связи

**[Официальный Telegram · @sound0core](https://t.me/sound0core)** — новые версии, заметки о разработке и анонсы.

Нашёл ошибку? [Открой обращение](https://github.com/specterceo/SoundCore/issues/new) и укажи версию клиента, версию Windows и шаги для повторения. Не прикладывай токены, cookie и файлы настроек.

---

[Конфиденциальность](PRIVACY.md) · [Условия использования](TERMS.md) · [Безопасность](SECURITY.md) · [История версий](https://github.com/specterceo/SoundCore/releases)

<sub>SoundCore — независимый проект с закрытым исходным кодом. Проект не связан с SoundCloud. Доступность музыки и качество воспроизведения зависят от сервиса, региона и аккаунта.</sub>
