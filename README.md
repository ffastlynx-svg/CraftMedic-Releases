<div align="center">

# 🧰 CraftMedic

**Майнкрафт вылетел? Разберёмся, почему.**

Бесплатный помощник по диагностике Minecraft Java Edition для Windows.

[**⬇ Скачать CraftMedic**](https://github.com/ffastlynx-svg/CraftMedic-Releases/releases/latest) · [Что нового?](https://github.com/ffastlynx-svg/CraftMedic-Releases/releases)

Windows 10/11 · x64 · Русский / English

</div>

---

## Зачем нужен CraftMedic?

Знакомая ситуация: запускаешь сборку, Minecraft закрывается, а в лаунчере появляется код ошибки. Отчёт о вылете состоит из сотен строк на английском, и непонятно, с чего начать.

CraftMedic помогает превратить технические сообщения из лога в понятные подсказки: **что произошло, где это видно и что можно попробовать сделать дальше.**

Не нужно быть программистом, чтобы начать разбираться в проблеме.

## Как это работает

| Шаг | Что сделать |
| :---: | --- |
| **1** | Найди журнал игры (`latest.log`) или отчёт о вылете из папки `crash-reports`. |
| **2** | Открой файл в CraftMedic. |
| **3** | Посмотри результат диагностики, связанные строки лога и рекомендации. |

> [!NOTE]
> CraftMedic пока развивается. В текущей версии есть пять экспериментальных проверок логов Minecraft Java Edition. Не каждый вылет можно объяснить по одному журналу: иногда нужен отчёт Java или дополнительная информация. Приложение не заменяет проверку причины вылета.

## Что уже есть

- 🔎 **Диагностика логов** — приложение ищет известные признаки ошибок и показывает связанные строки.
- 💬 **Понятные пояснения** — можно прочитать, что означает найденная проблема и что проверить.
- 🔄 **Проверка обновлений** — новые версии доступны прямо через приложение; изменения можно прочитать перед установкой.
- 📝 **Обратная связь** — если подсказка не помогла, сообщить об ошибке или предложить идею можно прямо из приложения.

## Установка

1. Открой [страницу последней версии](https://github.com/ffastlynx-svg/CraftMedic-Releases/releases/latest).
2. В разделе **Assets** скачай файл `CraftMedic-…-win-x64.exe`.
3. Запусти установщик и следуй инструкции на экране.

Приложение устанавливается для текущего пользователя Windows без прав администратора. Файлы `craftmedic.json` и `SHA256SUMS.txt` используются для проверки обновлений и контрольных сумм; скачивать их для обычной установки не нужно.

> [!IMPORTANT]
> Установщик пока без подписи Authenticode. Скачивай его только из этого репозитория и при необходимости сверяй контрольную сумму из релиза.

## Твои данные — твои

Игровые журналы обрабатываются локально на компьютере. При проверке обновлений CraftMedic запрашивает сведения о версии на GitHub; автопроверку можно отключить в настройках.

Обратная связь отправляется только по твоему действию, с предварительным просмотром сообщения. Игровые логи и файлы автоматически к ней не прикладываются.

## Помоги сделать CraftMedic лучше

Проект находится на ранней стадии. Если программа ошиблась в диагнозе, чего-то не поняла или оказалась неудобной, воспользуйся кнопкой **«Обратная связь»** внутри приложения. Особенно полезно рассказать, какая ошибка возникла и что помогло её устранить.

Основная диагностика задумана как бесплатная: хочется, чтобы помощь была доступна каждому.

---

<details>
<summary>🇬🇧 English</summary>

### What is CraftMedic?

CraftMedic is a free, beginner-friendly Minecraft Java Edition log analyzer for Windows. It helps you understand common errors by showing relevant log lines, explanations and suggested next steps. It is an early version with five experimental diagnostic checks; not every crash can be solved from a single log.

[**Download the latest release**](https://github.com/ffastlynx-svg/CraftMedic-Releases/releases/latest)

Download the Windows x64 `.exe` under **Assets** and run the installer. No administrator rights are needed. The installer is not Authenticode-signed.

Game logs are processed locally. The app checks GitHub for updates, which can be disabled in Settings. Feedback is sent only when you choose to submit it; logs and files are not attached automatically.

</details>

<div align="center">

**Made for players who would rather play than debug.** 🎮

</div>
