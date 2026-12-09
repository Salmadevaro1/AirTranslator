# Air Translator — Installation Guide

Windows 10/11 64-bit · v0.4.x
Support: IM **SebastyanSalmadevaro** in Second Life
Download: https://github.com/Salmadevaro1/AirTranslator/releases/latest

The app interface is available in **English, Russian and Turkish**. It is auto-detected from Windows; switch it with **LANG** in the top-left corner. Russian control names are shown in **bold** with an English explanation.

<a id="english"></a>
## English

### What you need (10 minutes)

- Windows 10 or 11, 64-bit
- A microphone (USB or headset)
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) — free virtual cable. Without it the translation cannot reach your broadcast.
- A broadcasting app: SAM Broadcaster, RadioBOSS, BUTT or the Second Life viewer

### 1. Install the app

1. Download `AirTranslator-Setup-X.Y.Z.exe` (~650 MB) from the [releases page](https://github.com/Salmadevaro1/AirTranslator/releases/latest).
2. Windows may show the blue **“Windows protected your PC”** window. This is not a virus: the installer has no paid code-signing certificate. Click **More info → Run anyway**.
3. Run the installer and click **Next**. Administrator rights are not needed — the app installs into `%LOCALAPPDATA%\Programs\AirTranslator`.
4. A Start-menu shortcut is created. You can also tick the desktop-icon option in the installer.
5. On the first launch the main window opens. The speech-recognition model is bundled, so it works without internet (only the Edge fallback voice needs internet).

![Air Translator main window](img/app_main.png)

*Main window after installation.*

### 2. Install VB-Audio Virtual Cable (once)

1. Open https://vb-audio.com/Cable/ → **Download** → `VBCABLE_Driver_Pack46.zip` (or newer).
2. Unpack it. Right-click `VBCABLE_Setup_x64.exe` → **Run as administrator** → **Install Driver**.
3. Reboot.
4. Check: right-click the speaker icon → **Sound settings** → you should see:
   - `CABLE Input (VB-Audio Virtual Cable)` — a playback device
   - `CABLE Output (VB-Audio Virtual Cable)` — a recording device

   **Important:** CABLE Input is only the entry point of the virtual cable. Do **not** set it as the Windows default playback device — system sound must keep playing through your speakers or headphones, otherwise the PC goes silent until you switch it back. Air Translator selects CABLE Input itself in its **ВЫХОД** knob.

5. Sample rate: **Control Panel → Sound → Recording → CABLE Output → Properties → Advanced** → 2 channels, 16 bit, **48000 Hz**. Untick **“Allow applications to take exclusive control of this device”**.
   Do the same for **CABLE Input** (Playback tab) and for your microphone.

![VB-Cable installer](img/vbcable_setup.png)

*VB-Cable installer — click “Install Driver”.*

### 3. Allow microphone access in Windows

**Settings → Privacy & security → Microphone**: enable **Microphone access** and **Let desktop apps access your microphone**. Without this Windows gives apps silence.

### 4. Set up Air Translator

1. Launch the app.
2. Licence: bottom right **ЛИЦЕНЗИЯ** → paste your key (starts with `AT1-`) → **АКТИВИРОВАТЬ**. Without a key the demo runs: 7 days or 20 phrases.
3. **МИКРОФОН** knob = your real microphone (not CABLE, not Voicemeeter).
4. **ВЫХОД** knob = **CABLE Input (VB-Audio Virtual Cable)**.
5. **ВАШ ЯЗЫК** = the language you speak; **ПЕРЕВОД НА** = the language your listeners hear.
6. If the red **«ВЫХОД НЕ КАБЕЛЬ»** banner is on, the output is wrong — go back to step 4.

![Air Translator main window](img/app_main.png)

*МИКРОФОН = your mic, ВЫХОД = CABLE Input, ВАШ ЯЗЫК / ПЕРЕВОД НА = languages.*

### 5. Connect your broadcasting app

The cable is a virtual wire: Air Translator writes into **CABLE Input**, and your broadcasting app reads **CABLE Output** as if it were a microphone. So in the broadcasting app always pick **CABLE Output**.

#### SAM Broadcaster

**Config → Audio → Microphone/Line Input = CABLE Output (VB-Audio Virtual Cable)**. Enable the MIC channel.

The screenshot below shows SAM's **Voice FX** window: destination **Encoders (Record to pipeline, skip output)**, record soundcard device **CABLE Output**. This lets the translated voice go to the encoder without being played back locally.

![SAM VoiceFX configuration](img/sam_voicefx.png)

#### RadioBOSS

**Settings → Microphone → device = [WASAPI] CABLE Output (VB-Audio Virtual Cable)**. Set the level by the meter, avoid the red zone.

![RadioBOSS microphone settings](img/radioboss_settings.png)

#### BUTT

**Settings → Audio → Audio Device = CABLE Output**, sample rate **48000 Hz**, channels **Stereo**.

![BUTT audio settings](img/butt_audio.png)

#### Second Life (Firestorm)

**Preferences → Sound & Media → Voice → input device = CABLE Output**. Voice enabled. Alternatively, set CABLE Output as the Windows default recording device.

![Firestorm voice settings](img/firestorm_voice.png)

Music stays inside the broadcasting app; only the translated voice goes through the cable.

### 6. 30-second test

1. Press **F9**, say one phrase in your language, press **F9** again.
2. The broadcasting app's input meter moves and you hear the translation in another language.
3. If not — see step 8.

### 7. Daily use

- **F9** — start / finish, **F10** — abort immediately.
- Speak in 5–15 second phrases, then press F9 — this is more accurate.
- **ТУРБО РЕЖИМ** — faster, for English.
- **ПЕРЕВОД ТЕКСТА** — window for listener messages and replies.
- Mouse wheel over a knob changes its value.

### 8. Troubleshooting

**Log: “Микрофон не открылся (…Invalid device…)”**
→ The selected device variant cannot be opened, or the microphone is busy. Pick another device entry for the same microphone; close apps that hold it.

**Log: “Выход не открылся (…Invalid device / Device unavailable…)”**
→ The cable is not installed or is taken exclusively. Install VB-Cable (step 2), untick exclusive mode (step 2.5).

**Banner “ВЫХОД НЕ КАБЕЛЬ”**
→ The output knob points to speakers. Choose **CABLE Input**.

**Microphone is silent, MIC LEVEL does not move**
→ Check microphone permission (step 3) and the **МИКРОФОН** knob.

**On air there is no translation, but the app works**
→ Wrong input in the broadcasting app. It must be **CABLE Output** (step 5).

**Key is not accepted**
→ Copy it entirely, from `AT1-` to the end, without spaces.

**Antivirus flags the installer**
→ Whitelist the file: the installer is unsigned (code signing is a paid CA service).

**Translation is slow**
→ Close heavy apps, enable **ТУРБО РЕЖИМ**, use the Windows performance power plan.

### 9. Update, reinstall, uninstall

- A new version installs over the old one. Your settings (`config.json`) and the key are kept.
- The key is offline and tied to a date, not to a PC: moving to another computer works.
- Uninstall: **Settings → Apps → Air Translator**. `config.json` stays in the app folder — delete it manually for a full cleanup.

<a id="russian"></a>
## Русский

### Что понадобится (10 минут)

- Windows 10 или 11, 64-bit
- микрофон (USB или гарнитура)
- [VB-Audio Virtual Cable](https://vb-audio.com/Cable/) — бесплатный «виртуальный кабель». Без него перевод не попадёт в эфир.
- программа вещания: SAM Broadcaster, RadioBOSS, BUTT или клиент Second Life

### 1. Установка программы

1. Скачайте `AirTranslator-Setup-X.Y.Z.exe` (~650 МБ) со [страницы релизов](https://github.com/Salmadevaro1/AirTranslator/releases/latest).
2. Windows покажет синее окно **«Windows защитила ваш компьютер»**. Это не вирус: установщик не подписан платным сертификатом. Нажмите **«Подробнее» → «Выполнить всё равно»**.
3. Запустите установщик, **«Далее»**. Права администратора не нужны — программа ставится в `%LOCALAPPDATA%\Programs\AirTranslator`.
4. В меню «Пуск» появится ярлык. Галочка «Создать значок на рабочем столе» — по желанию.
5. Первый запуск: откроется главное окно. Модель распознавания речи уже внутри, интернет для перевода не нужен (кроме запасного голоса Edge).

![Главное окно Air Translator](img/app_main.png)

*Главное окно после установки.*

### 2. Установка кабеля VB-Audio (один раз)

1. Откройте https://vb-audio.com/Cable/ → **Download** → `VBCABLE_Driver_Pack46.zip` (или более новую).
2. Распакуйте архив. ПКМ по `VBCABLE_Setup_x64.exe` → **«Запуск от имени администратора»** → **Install Driver**.
3. Перезагрузите компьютер.
4. Проверка: ПКМ по значку звука → **«Параметры звука»** → должны появиться:
   - `CABLE Input (VB-Audio Virtual Cable)` — устройство вывода
   - `CABLE Output (VB-Audio Virtual Cable)` — устройство записи

   **Важно:** CABLE Input — только вход виртуального кабеля. **Не** ставьте его устройством воспроизведения по умолчанию: звук системы должен продолжать идти в динамики или наушники, иначе ПК замолчит, пока не вернёте обратно. Сам Air Translator выбирает CABLE Input в ручке **ВЫХОД**.

5. Частота: **«Панель управления» → Звук → вкладка «Запись» → CABLE Output → Свойства → Дополнительно** → 2 канала, 16 бит, **48000 Гц**. Снимите галочку **«Разрешить приложениям использовать устройство в монопольном режиме»**.
   То же самое для **CABLE Input** (вкладка «Воспроизведение») и для вашего микрофона.

![Установщик VB-Cable](img/vbcable_setup.png)

*Установщик VB-Cable — нажмите «Install Driver».*

### 3. Разрешение на микрофон в Windows

**Параметры → Конфиденциальность и защита → Микрофон**: включите **«Доступ к микрофону»** и **«Разрешить классическим приложениям доступ к микрофону»**. Без этого Windows отдаёт программам тишину.

### 4. Настройка Air Translator

1. Запустите программу.
2. Лицензия: внизу справа **«ЛИЦЕНЗИЯ»** → вставьте ключ (начинается с `AT1-`) → **«АКТИВИРОВАТЬ»**. Без ключа работает демо: 7 дней или 20 фраз.
3. Ручка **МИКРОФОН** = ваш микрофон (не CABLE и не Voicemeeter).
4. Ручка **ВЫХОД** = **CABLE Input (VB-Audio Virtual Cable)**.
5. Ручка **ВАШ ЯЗЫК** — на нём говорите вы; **ПЕРЕВОД НА** — на нём слышат слушатели.
6. Если горит красная плашка **«ВЫХОД НЕ КАБЕЛЬ»** — выход выбран неправильно, вернитесь к п. 4.

![Главное окно Air Translator](img/app_main.png)

*МИКРОФОН = микрофон, ВЫХОД = CABLE Input, ВАШ ЯЗЫК / ПЕРЕВОД НА = языки.*

### 5. Подключение программы вещания

Кабель работает как шнур: Air Translator пишет в **CABLE Input**, а программа вещания читает **CABLE Output**, как из микрофона. Поэтому везде в программе вещания выбирается **CABLE Output**.

#### SAM Broadcaster

**Config → Audio → Microphone/Line Input = CABLE Output (VB-Audio Virtual Cable)**. Включите MIC-канал.

На скриншоте — окно **Voice FX** в SAM: destination **Encoders (Record to pipeline, skip output)**, record soundcard device **CABLE Output**. Так перевод уходит в энкодер и не воспроизводится локально.

![SAM VoiceFX configuration](img/sam_voicefx.png)

#### RadioBOSS

**Настройки → Микрофон → устройство = [WASAPI] CABLE Output (VB-Audio Virtual Cable)**. Уровень регулируйте по индикатору, не в красной зоне.

![Настройки микрофона RadioBOSS](img/radioboss_settings.png)

#### BUTT

**Settings → Audio → Audio Device = CABLE Output**, частота **48000 Hz**, каналы **Stereo**.

![Настройки звука BUTT](img/butt_audio.png)

#### Second Life (Firestorm)

**Настройки → Звук и видео → Голос → устройство ввода = CABLE Output**. Голос включён. Либо сделайте CABLE Output устройством записи по умолчанию в Windows.

![Настройки голоса Firestorm](img/firestorm_voice.png)

Музыка остаётся внутри программы вещания, в кабель идёт только голос перевода.

### 6. Проверка за 30 секунд

1. Нажмите **F9**, скажите одну фразу на своём языке, нажмите **F9**.
2. В программе вещания индикатор микрофона дёргается, в наушниках слышен перевод на другой язык.
3. Если нет — п. 8.

### 7. Как работать

- **F9** — начать/закончить, **F10** — прервать сразу.
- Говорите фразами 5–15 секунд, потом F9 — так точнее.
- **ТУРБО РЕЖИМ** — быстрее, для английского.
- **ПЕРЕВОД ТЕКСТА** — окно для сообщений слушателей и ответов.
- Мышь над ручкой — переключение колесом.

### 8. Если не работает

**В логе: «Микрофон не открылся (…Invalid device…)»**
→ выбран нерабочий вариант устройства или микрофон занят. Смените ручку **МИКРОФОН** на другое устройство этого же микрофона; закройте программы, которые его используют.

**В логе: «Выход не открылся (…Invalid device / Device unavailable…)»**
→ кабель не установлен или устройство занято эксклюзивно. Установите VB-Cable (п. 2), снимите монопольный режим (п. 2.5).

**Плашка «ВЫХОД НЕ КАБЕЛЬ»**
→ в ручке **ВЫХОД** стоят динамики. Выберите **CABLE Input**.

**Микрофон молчит, индикатор MIC LEVEL не двигается**
→ разрешение на микрофон (п. 3) и ручка **МИКРОФОН**.

**В эфире нет перевода, но в Air Translator всё идёт**
→ в программе вещания выбран не тот вход. Нужен **CABLE Output** (п. 5).

**Ключ не принимается**
→ скопируйте его целиком, от `AT1-` до конца, без пробелов.

**Антивирус ругается на установщик**
→ добавьте файл в исключения: цифровой подписи у установщика нет (это платная услуга сертификационного центра).

**Перевод медленный**
→ закройте тяжёлые программы, включите **ТУРБО РЕЖИМ**, включите режим производительности Windows.

### 9. Обновление, переустановка, удаление

- Новая версия ставится поверх старой. Настройки (`config.json`) и ключ сохраняются.
- Ключ офлайн, привязан к сроку, а не к компьютеру: перенос на другой ПК работает.
- Удаление: **Параметры → Приложения → Air Translator**. Файл `config.json` остаётся в папке программы — удалите вручную, если нужна полная очистка.

### Поддержка

IM в Second Life: **SebastyanSalmadevaro**. При обращении приложите версию программы (в заголовке окна), первые строки лога и что стоит в ручках **МИКРОФОН / ВЫХОД**.
