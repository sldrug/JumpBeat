<h1 align="center"><img src="jumpbeat.png" width="460" alt="JumpBeat"></h1>

<p align="center">
  <strong>PortPAK · PSP homebrew · Single-player · Online leaderboards</strong><br>
  PSP-1000 · PSP-3000 · PPSSPP<br><br>
  <a href="https://playjumpbeat.com/">JumpBeat</a> · <a href="https://playjumpbeat.com/#account">Account / Кабинет</a> · <a href="https://www.youtube.com/@PortPAKGames">PortPAK on YouTube</a><br>
  <a href="#english">English</a> · <a href="#русский">Русский</a> · <a href="PLAY.txt">Player guide / Памятка</a>
</p>

<p align="center"><img src="01-gameplay.png" width="800" alt="JumpBeat gameplay / Игровой экран"></p>

## English

**Put an MP3 on your PSP and play it with both hands.** JumpBeat turns the beat into button taps, pairs and analog spins. Play all 15 songs offline, including the ten-track Starter Pack, or generate five charts from your own music.

Made by PortPAK with AI assistance and a whole lot of love for osu! and rhythm games. [How we made it](#credits).

### Install

This repository hosts the player guide and release materials. In **Releases → JumpBeat → Assets**, choose **`JumpBeat-2.0-PSP.zip`**. GitHub’s automatic source archives contain the repository files only.

- On a homebrew-enabled PSP-1000 or PSP-3000, extract JumpBeat-2.0-PSP.zip and copy the JumpBeat20 folder from PSP/GAME/ into PSP/GAME/ on your Memory Stick. Check for `PSP/GAME/JumpBeat20/EBOOT.PBP`. Open Game → Memory Stick → JumpBeat.
- In PPSSPP, extract the full ZIP to a writable folder and open `PSP/GAME/JumpBeat20/EBOOT.PBP`. Map the analog stick separately from the D-pad.

Back up your whole game folder before updating. Keep installations for different servers separate. Use the original ZIP on each device. A game folder contains private files after first launch.

### First run

Press **×**, choose your language, enter a nickname and press **START**. Press **×** for **Warm Paws**, or **○** to skip to the song list. The one-minute lesson repeats missed moves. Replay it from **△ → Hints**.

Before the lesson, press **←** for **Fill** or **→** for **Approach**, then **×**. In Fill, an arc grows around the button. In Approach, the ring shrinks toward it. **Tap on the white flash** in both modes. To change it later, even while paused, open **△ → Timing Ring** and press **○** to save.

<p align="center">
  <img src="06-timing-rings.png" width="48%" alt="Fill and Approach timing rings / Заполнение и сведение">
  <img src="07-tutorial.png" width="48%" alt="Warm Paws lesson, L and R together / Урок Warm Paws, L и R вместе">
</p>

### Pick a song

Use **↑ ↓** to browse. Press **×**, pick a difficulty and press **×** again to play. Press **○** on a song to toggle its heart. Use **L / R** to switch folders and **□** to manage them.

Start with **Paper Riot**. In 30 seconds you’ll tap both ends of a red line together and rotate the stick clockwise. Then try **Laser Receipt** on Hard. On Insane and Riot your right thumb may still have notes to play during a spin.

### Post your first score

1. Open [your account](https://playjumpbeat.com/#account) on a phone or computer. Sign in, or select Register, choose a nickname and password and select Create account.
2. Turn on WLAN. From the song list press START → □. Use ← → to choose a saved Wi-Fi connection and press ×. In PPSSPP, enable networking first.
3. Keep the code on the PSP screen. Within five minutes, enter it on the website and select Link PSP. Wait for sync to finish.
4. After playing, press × once if the rank fills the screen. On the results table press □ to send your score. A second press of × starts a retry.

Under Settings → Recovery code, generate and save your recovery file separately from your password. This file lets you reset a forgotten password. Keep the file and your pairing code private.

Sync can also send queued scores. The server checks your game build and verifies scores by replaying your button and stick inputs. Your nickname, results and track titles can be public. Your MP3 files stay on your device.

### Update over Wi-Fi

Turn on WLAN and open △ → Update from the song list. Pick the connection with ← → and press × to check. Press × again to install an available update. JumpBeat verifies the signature. Wait for completion before exiting and restarting.

For a manual update on the same server, back up JumpBeat20 and replace only EBOOT.PBP. Copy server.jbc from the official ZIP if missing. Keep Music, Cache, your profile and connection files.

[Recovery steps](PLAY.txt)

### Bring a song

Copy an MP3 to `Music/` next to `EBOOT.PBP`. Press **SELECT** in the song list, pick the track and choose a difficulty. JumpBeat analyses the music on the device and saves five charts for next time. Songs with a steady beat work best.

**Easy · Normal · Hard · Insane · Riot** all play the same recording at its original speed. The patterns change. On Easy you have time to read the next beat. On Riot you can be spinning with one hand and playing a whole phrase with the other.

Press **START** in the song list to check your stats and XP, then **×** to style the cat. Open **△** for seven paper palettes, separate menu and gameplay colors, and Focus mode for a black background.

<p align="center">
  <img src="02-song-list.png" width="48%" alt="Song selection / Выбор песни">
  <img src="03-difficulty.png" width="48%" alt="Difficulty selection / Выбор сложности">
</p>

## Русский

**Закинь MP3 на PSP и сыграй любимый трек обеими руками.** JumpBeat раскладывает музыку на одиночные нажатия, пары кнопок и вращения стика. Без сети доступны все 15 песен, включая 10 треков Starter Pack. Для своих MP3 можно создать по пять карт.

Мы в PortPAK сделали JumpBeat с помощью ИИ и с большой любовью к osu! и ритм-играм. [Как мы делали игру](#credits).

### Установка

Здесь собраны памятка игрока и материалы релиза. В **Releases → JumpBeat → Assets** скачай **`JumpBeat-2.0-PSP.zip`**. В автоматических архивах Source code лежат только файлы этого репозитория.

- На PSP-1000 или PSP-3000 с поддержкой homebrew распакуй JumpBeat-2.0-PSP.zip и скопируй папку JumpBeat20 из PSP/GAME/ в PSP/GAME/ на карте Memory Stick. Проверь путь `PSP/GAME/JumpBeat20/EBOOT.PBP`. Открой Игра → Memory Stick → JumpBeat.
- Для PPSSPP распакуй весь архив в папку с доступом на запись и открой `PSP/GAME/JumpBeat20/EBOOT.PBP`. Назначь стик отдельно от крестовины.

Перед обновлением сохрани копию всей папки игры. Сборки для разных серверов держи отдельно. На каждое устройство ставь игру из исходного ZIP. После первого запуска папка игры содержит личные файлы.

### Первый запуск

Нажми **×**, выбери язык, введи ник и подтверди кнопкой **START**. Нажми **×**, чтобы пройти минутный урок **Warm Paws**, или **○**, чтобы сразу перейти к песням. Если промахнёшься, урок повторит сложный момент. Снова пройти его можно через **△ → Подсказки**.

Перед уроком выбери **← Заполнение** или **→ Сведение** и нажми **×**. В первом режиме дуга растёт вокруг кнопки, во втором кольцо сжимается к кнопке. В обоих случаях **нажимай на белой вспышке**. Чтобы сменить режим, даже на паузе, открой **△ → Кольцо** и сохрани выбор кнопкой **○**.

### Выбор песни

Листай песни кнопками **↑ ↓**. Нажми **×**, выбери сложность и ещё раз нажми **×** для старта. Кнопка **○** в списке ставит или снимает сердечко. Переключай папки с помощью **L / R**, управляй ими через **□**.

Начни с **Paper Riot**. За 30 секунд попробуешь взять две цели с красной линией одновременно и прокрутить стик по часовой стрелке. Потом сыграй **Laser Receipt** на Hard. На Insane и Riot во время вращения могут появиться ноты для правой руки.

### Как отправить первый результат

1. Открой [личный кабинет](https://playjumpbeat.com/#account) на телефоне или компьютере. Войди или выбери «Регистрация», введи ник и пароль и нажми «Создать аккаунт».
2. Включи WLAN. В списке песен нажми START → □. Стрелками ← → выбери сохранённое подключение Wi-Fi и нажми ×. В PPSSPP сначала разреши сетевое подключение.
3. Оставь код на экране PSP. В течение пяти минут введи его на сайте и нажми «Подключить PSP». Дождись завершения синхронизации.
4. После песни нажми × один раз, если видишь экран ранга. В таблице результатов нажми □ для отправки. Повторное нажатие × начнёт партию заново.

В разделе «Настройки → Код восстановления» создай и скачай файл. Он понадобится для сброса забытого пароля. Храни файл отдельно от пароля. Никому не передавай этот файл и код привязки.

При синхронизации игра может отправить и накопленные результаты. Сервер сверяет сборку игры и пересчитывает очки по записи нажатий и движений стика. Ник, результаты и названия треков могут быть видны всем. Сами MP3 остаются на устройстве.

### Обновление по Wi-Fi

Включи WLAN и открой △ → Обновление в списке песен. Выбери подключение стрелками ← → и нажми × для проверки. Если есть обновление, подтверди установку кнопкой ×. Игра проверит подпись. Дождись завершения, затем выйди и запусти игру заново.

Для ручного обновления на том же сервере сохрани копию JumpBeat20 и замени только EBOOT.PBP. Если server.jbc отсутствует, добавь его из официального ZIP. Сохрани Music, Cache, профиль и файлы подключения.

[Что делать при сбое обновления](PLAY.txt)

### Своя музыка

Скопируй MP3 в папку `Music/` рядом с `EBOOT.PBP`. В списке песен нажми **SELECT**, выбери трек и сложность. При первом запуске JumpBeat разберёт музыку на самой приставке и сохранит пять карт. Лучше всего подходят треки с чётким ритмом.

На всех пяти сложностях **Easy · Normal · Hard · Insane · Riot** песня звучит в исходном темпе. Меняется рисунок нажатий. На Easy есть время рассмотреть следующую цель, а на Riot во время вращения можно успеть сыграть правой рукой целую фразу.

Нажми **START** в списке песен, чтобы открыть профиль и посмотреть опыт. Кнопка **×** в профиле открывает гардероб кота. В настройках по **△** можно выбрать одну из семи палитр отдельно для меню и игры или включить режим Focus с чёрным фоном.

<p align="center">
  <img src="04-stick-spin.png" width="48%" alt="Analog stick spin / Вращение стика">
  <img src="05-rank.png" width="48%" alt="Rank reveal / Экран ранга">
</p>

## Credits

Codex helped with programming and writing. We used ImageGen for the cat and backgrounds, and Suno to make the ten Starter Pack tracks. JumpBeat analyses your MP3s on your device. JumpBeat uses minimp3, BearSSL, Steve Reid’s public domain SHA-1 implementation and the Bangers, Barlow Condensed and Russo One fonts. The game folder includes the library and font notices.

Codex помог с кодом и текстами. Кота и фоны мы создали с помощью ImageGen, а десять треков Starter Pack — с помощью Suno. Твои MP3 игра анализирует прямо на устройстве. В JumpBeat используются minimp3, BearSSL, реализация SHA-1 Стива Рида из общественного достояния и шрифты Bangers, Barlow Condensed и Russo One. Тексты лицензий библиотек и шрифтов лежат в папке игры.

## Feedback · Отзывы

If a chart feels early or late, note the song, difficulty, timestamp and device. Include those details when reporting the issue. Keep account codes and save files private.

Если ноты опережают музыку или отстают, укажи в отзыве песню, сложность, время и модель устройства. Не прикладывай коды и личные файлы.

[Player guide / Памятка](PLAY.txt)
