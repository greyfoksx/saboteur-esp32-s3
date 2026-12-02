

# Saboteur! (1985) — Native ESP32-S3 + ST7789 Handheld Firmware

![Saboteur! ESP32-S3 Banner](assets/banner.png)

[![Play on itch.io](https://img.shields.io/badge/%F0%9F%8E%AE_Play_Online_in_Browser-itch.io-fa5c5c?style=flat-square)](https://greyfoksx.itch.io/saboteur-1985-esp32-s3-handheld-edition-fan-tribute)
![Platform](https://img.shields.io/badge/MCU-ESP32--S3-2ea043?style=flat-square)
![Display](https://img.shields.io/badge/Display-ST7789_320x240_SPI-1f6feb?style=flat-square)
![Heritage](https://img.shields.io/badge/ZX_Spectrum_48K-1985_Clive_Townsend-d29922?style=flat-square)
![Footprint](https://img.shields.io/badge/Single_.ino-<300_KB_Flash_%7C_No_PSRAM-8957e5?style=flat-square)
![NonCommercial](https://img.shields.io/badge/100%25_Non--Commercial-Fan_Gift_%2F_DIY_Tribute-e5534b?style=flat-square)

**[▶️ Играть онлайн в браузере (itch.io) / Play Online in Browser](https://greyfoksx.itch.io/saboteur-1985-esp32-s3-handheld-edition-fan-tribute) · [English](#english) · [Русский](#русский)**

> **🇷🇺 Некоммерческий фанатский проект — в подарок всем любителям ZX Spectrum и энтузиастам ESP32!**  
> Этот репозиторий создан исключительно для радиолюбительского творчества, самостоятельной пайки и сохранения истории 8-битных игр — абсолютно бесплатно и без какой-либо коммерческой выгоды. Продажа готовых устройств с этой прошивкой или любое иное коммерческое использование запрещены. Все права на оригинальную игру ***Saboteur!*** (1985), её графику, уровни и персонажей принадлежат **Клайву Таунсенду (Clive Townsend)**. Пожалуйста, поддержите автора оригинала покупкой официального издания в **[Steam](https://store.steampowered.com/app/945780/Saboteur/)** или на современных консолях!
>
> **🇬🇧 100% Non-Commercial Fan Project — A Free Gift to All ZX Spectrum Lovers & ESP32 Enthusiasts!**  
> Built purely out of passion for 8-bit history, DIY soldering, and retro-computing preservation — completely free and strictly non-commercial. Selling pre-flashed devices or using this project commercially is prohibited. All rights to the original game ***Saboteur!*** (1985), its artwork, room layouts, and characters belong to **Clive Townsend**. Please support the original creator by purchasing the official release on **[Steam](https://store.steampowered.com/app/945780/Saboteur/)** or modern consoles!

### Live Hardware Demo (ESP32-S3 + 2.0" ST7789 IPS + GPIO14 Speaker + 5-Wire Pad)

<p align="center">
  <img src="assets/hardware-demo.gif" alt="Live ESP32-S3 Saboteur Hardware Demo" width="680">
</p>

![Real Hardware Build — ESP32-S3, ST7789 IPS & 5-Wire Keypad](assets/hardware-photo.jpg)

![Saboteur! ESP32-S3 Showcase](assets/showcase.png)

---

<a id="english"></a>

## English

A standalone, **single-file native C++ port** of the legendary 1985 ZX Spectrum hit ***Saboteur!*** (by **Clive Townsend / Durell Software**) built specifically for a pocket DIY console based on **ESP32-S3**, a **2.0" IPS ST7789 display (`240×320` in `320×240` landscape)**, a **5-button pad**, and a **passive piezo buzzer**.

### Why This Port Is Unique

Unlike generic Z80 emulators that require ROMs, `.tap`/`.z80` tape images, SD cards, or external PSRAM, the entire game lives inside **one self-contained Arduino sketch** (`saboteur_s3/saboteur_s3.ino`, **< 300 KB Flash**, internal SRAM only):

- **All 120 Authentic Rooms**: Decodes the complete original facility topology (`S1ROOM` bytecode + `S1TILE` graphics) — piers, warehouses, rooftops, deep vertical shafts, 2 underground subway lines, security barriers, the bunker computer room, and the rooftop helipad.
- **Pixel-Exact ZX Spectrum ULA Video Pipeline**: Renders the `256×192` bitmap (`zxPx`) + `32×24` color attribute grid (`zxAt` with `INK`, `PAPER`, `BRIGHT`, and genuine 1985 attribute clash) through the original 6-layer tile compositor (`TLSCR0..TLSCR5`), centered cleanly inside the `320×240` IPS screen.
- **Complete 1985 Gameplay & 9 Difficulty Levels**:
  - Night infiltration on the rubber motorboat (`RMB513`) with somersault splash onto the dock (`RM791E`);
  - **24 armed guards** (machine-gun bursts, thrown knives, close-quarters punches/kicks), **20 guard dogs**, and **11 ceiling turrets**;
  - **2 working underground subway lines** (`Station 1` & `Station 2` through tunnel `RM7C9C`);
  - **5 security consoles (`A..E`)** controlling high-voltage/laser barriers on higher levels;
  - **Throwable weapons & crates** (shuriken, knife, brick, grenade/stone, time bomb), **secret diskette**, **armed bomb countdown**, and **rooftop helicopter escape** (`LEVEL 1: EXTREMELY EASY` to `LEVEL 9: EXTREMELY HARD`).
- **Dual-Core ZX 48K Beeper Audio**: Non-blocking tone synthesis runs on **Core 0** via FreeRTOS (`GPIO 14`), keeping input polling and `80 MHz` SPI rendering rock-steady at ~60 Hz while game logic runs at the authentic ZX discrete tick (`68 ms` / `~14.7 Hz`).
- **Instant Standalone Boot**: No `Serial` wait — plug into any ordinary `5V` mobile phone charger (`~100 mA` draw) and play immediately.

---

### Hardware & Wiring

![Hardware Wiring Diagram](assets/wiring.png)

#### 1. Display — 2.0" IPS ST7789 (`240×320` rotated to `320×240`, SPI @ 80 MHz)

| ST7789 Pin | ESP32-S3 Pin |
|---|---|
| `VCC` / `BLK` | `3V3` |
| `GND` | `GND` |
| `CS` | **GPIO 10** |
| `DC` | **GPIO 4** |
| `RST` | **GPIO 5** |
| `MOSI` (`SDA`) | **GPIO 11** |
| `SCLK` (`SCL`) | **GPIO 12** |

#### 2. Sound — Passive Piezo Buzzer

| Buzzer Pin | ESP32-S3 Pin |
|---|---|
| `+` (`Signal`) | **GPIO 14** |
| `-` (`GND`) | `GND` |

#### 3. Controller — 5-Wire Diode-Less Diamond Keypad (Pads `1..10`)

The keypad is held rotated **45° as a diamond** (Orange = `UP`, Blue = `RIGHT`, Yellow = `DOWN`, Green = `LEFT`, Grey center = `FIRE`). Its single-sided PCB has 5 carbon-comb switches (`1–2`, `3–4`, `5–6`, `7–8`, `9–10`) connected by planar traces (`1–5`, `6–7`, `8–3`, `4–2`, `4–10`) into 5 wires — zero external resistors or diodes required:

| Node | PCB Traces | Connected Pads | ESP32-S3 Pin |
|---|---|---|---|
| **PG** | `4–2` & `4–10` | **`2, 4, 10`** | **GPIO 15** |
| **PA** | `1–5` | **`1, 5`** | **GPIO 16** |
| **PB** | `6–7` | **`6, 7`** | **GPIO 17** |
| **PC** | `8–3` | **`8, 3`** | **GPIO 18** |
| **P9** | direct pad `9` | **`9`** | **GPIO 8** |

> **Using 5 standard tactile pushbuttons wired to `GND`?**  
> Simply connect 5 buttons between `GND` and any 5 GPIOs configured as `INPUT_PULLUP`, and replace the 5 lines inside `scanPad()` with `!digitalRead(PIN_...)`.

---

### Controls

| Button (Color) | Switch Pads | Matrix Pair | Action in *Saboteur!* |
|---|---|---|---|
| **K1 UP** *(Orange)* | `1 – 2` | `PA – PG` (`16–15`) | Standing jump-kick (hits both guards & dogs), grab/climb ladder up, open helicopter roof |
| **K1 + K3/K2** *(or slide `K3/K2 → K1`)* | — | `UP + LEFT/RIGHT` | Forward somersault jump / flying kick across chasms (works with two buttons OR by sliding one thumb from `LEFT`/`RIGHT` to `UP` right at a ledge lip!) |
| **K4 DOWN** *(Yellow)* | `7 – 8` | `PB – PC` (`17–18`) | Step onto ladder down (auto-centered into shaft), crouch (`DUCK`) under gunfire & knives |
| **K4 + K5** | — | `DOWN + FIRE` | Low crouch kick / low weapon throw (ideal vs. guard dogs) |
| **K3 LEFT** *(Green)* | `5 – 6` | `PA – PB` (`16–17`) | Turn / run left, step off ladder left, `<` previous level on title screen |
| **K2 RIGHT** *(Blue)* | `3 – 4` | `PC – PG` (`18–15`) | Turn / run right, step off ladder right, `>` next level on title screen |
| **K5 FIRE** *(Grey)* | `9 – 10` | `P9 – PG` (`8–15`) | Punch (standing, running, or turnaround), throw `HELD` weapon, search crates, toggle `CONSOLE` (**Green = Open / Red = Closed** on terminal & `NEAR` HUD), pick up `DISK` / plant `BOMB` |

---

### Infinite Time vs. Classic 1985 Timer

At the top of `saboteur_s3/saboteur_s3.ino` (**line 58**), there is a one-line switch:

```cpp
#define INFINITE_TIME  1   // 1 = infinite time to freely explore all 120 rooms (default)
                           // 0 = authentic 1985 mission & bomb countdown timer
```

---

### Build & Flash (Arduino IDE)

1. Install **ESP32 by Espressif Systems** (`3.x`) in Arduino IDE Boards Manager.
2. Install libraries via Library Manager:
   - **Adafruit GFX Library**
   - **Adafruit ST7735 and ST7789 Library**
3. Open `saboteur_s3/saboteur_s3.ino`.
4. Select board **ESP32S3 Dev Module**:
   - **Flash Size**: `4MB` / `8MB` / `16MB` *(firmware uses < 300 KB)*
   - **PSRAM**: `Disabled` *(not required)*
5. Click **Upload**!

---

<a id="русский"></a>

## Русский

Самодостаточный **нативный C++ порт в одном файле** культовой игры ***Saboteur!*** (**Clive Townsend / Durell Software, 1985**, ZX Spectrum 48K) для карманной самодельной консоли на базе **ESP32-S3**, **2.0" IPS-дисплея ST7789 (`240×320` в альбомном режиме `320×240`)**, **5-кнопочного пульта** и **пассивного пьезоизлучателя**.

### В чём уникальность прошивки

Это не универсальный эмулятор Z80 с образами кассет и не упрощённый ремейк «по мотивам» — вся оригинальная игра 1985 года целиком упакована в **один файл `saboteur_s3/saboteur_s3.ino`** (**менее 300 КБ Flash**, без SD-карты и без PSRAM):

- **Все 120 подлинных комнат комплекса**: декодируются оригинальные байт-коды комнат (`S1ROOM`) и таблиц тайлов/спрайтов (`S1TILE`) Клайва Таунсенда — пирс, склады, крыши, глубокие шахты, 2 ветки подземного метро, силовые барьеры, бункер с секретным компьютером и вертолётная площадка.
- **Честная видеопамять ZX Spectrum ULA (`256×192` + атрибуты `32×24`)**: 6 оригинальных тайловых слоёв (`TLSCR0..TLSCR5`, включая передний план колонн, решёток и воды `TLSCR5`) сводятся в побитовый видеобуфер с подлинными цветами `INK`/`PAPER`/`BRIGHT` и фирменным спектрумовским клэшем атрибутов.
- **Полная игровая механика 1985 года и все 9 уровней сложности (`LEVEL 1..9`)**:
  - Ночная высадка на моторной лодке (`RMB513`) с сальто в воду у пирса (`RM791E`);
  - **24 охранника** (очереди из автомата, метание ножей, ближний бой), **20 сторожевых собак** и **11 потолочных турелей**;
  - **2 действующие линии метрополитена** (`станция 1` и `станция 2` через туннель `RM7C9C`);
  - **5 терминалов безопасности (`A..E`)**, отключающих защитные барьеры на высоких уровнях сложности;
  - Обыск ящиков, метательное оружие (сюрикен, нож, кирпич, камень), похищение **секретной дискеты (`DISK`)**, закладка **часовой бомбы (`BOMB`)** и побег с крыши на **вертолёте с раздвижным люком**.
- **Двухъядерный звук ZX Beeper**: синтезатор звука работает в отдельной задаче FreeRTOS на **Core 0** (`GPIO 14`), не задерживая опрос кнопок и отрисовку по SPI `80 МГц` (~60 Гц) при подлинном дискретном шаге логики оригинала (`68 мс` / `~14.7 Гц`).
- **Автономная работа от любой телефонной зарядки 5 В**: скетч не ждёт подключения к ПК по `Serial` и потребляет всего `~80–130 мА`. *(Совет: если «умный» блок питания с выходом `Type-C ↔ Type-C` не подаёт питание из-за отсутствия резисторов `5.1 кОм` на китайской плате, используйте обычный зарядник с кабелем `USB-A → USB-C`.)*

---

### Схема подключения железа

#### 1. Дисплей 2.0" IPS ST7789 (`240×320` → альбомная `320×240`, SPI 80 МГц)

| Сигнал ST7789 | Пин ESP32-S3 |
|---|---|
| `VCC` / `BLK` | `3V3` |
| `GND` | `GND` |
| `CS` | **GPIO 10** |
| `DC` | **GPIO 4** |
| `RST` | **GPIO 5** |
| `MOSI` (`SDA`) | **GPIO 11** |
| `SCLK` (`SCL`) | **GPIO 12** |

#### 2. Звук (пассивный пьезоизлучатель / буззер)

| Вывод буззера | Пин ESP32-S3 |
|---|---|
| `+` (`Сигнал`) | **GPIO 14** |
| `-` (`Земля`) | `GND` |

#### 3. Самодельный 5-кнопочный джойстик «ромбом» (площадки `1..10`, 5 проводов без диодов)

Пульт держится повёрнутым **на 45° ромбом** (сверху оранжевая `Вверх`, справа синяя `Вправо`, снизу жёлтая `Вниз`, слева зелёная `Влево`, по центру серая `Огонь`). На односторонней плате 5 графитовых гребёнок (`1–2`, `3–4`, `5–6`, `7–8`, `9–10`) соединены штатными дорожками без пересечений (`1–5`, `6–7`, `8–3`, `4–2`, `4–10`) в 5 узлов — внешние резисторы и диоды не требуются:

| Узел | Дорожки на плате | Объединённые точки | Пин ESP32-S3 |
|---|---|---|---|
| **PG** | `4–2` и `4–10` | **`2, 4, 10`** | **GPIO 15** |
| **PA** | `1–5` | **`1, 5`** | **GPIO 16** |
| **PB** | `6–7` | **`6, 7`** | **GPIO 17** |
| **PC** | `8–3` | **`8, 3`** | **GPIO 18** |
| **P9** | прямой вывод `9` | **`9`** | **GPIO 8** |

> **Хотите подключить 5 обычных тактовых кнопок на `GND`?**  
> Подключите 5 кнопок между `GND` и любыми 5 свободными пинами в режиме `INPUT_PULLUP` и замените опрос в функции `scanPad()` на чтение `!digitalRead(PIN_...)`.

---

### Управление и боевые приёмы

| Кнопка (цвет в ромбе) | Площадки кнопки | Замыкаемые узлы | Действие в игре *Saboteur!* |
|---|---|---|---|
| **K1 Вверх** *(оранжевая)* | `1 – 2` | `PA – PG` (`16–15`) | Удар ногой в прыжке с места (бьёт и охранников, и собак), захват/подъём по лестнице, открытие люка вертолёта |
| **K1 + K3/K2** *(или сдвиг `K3/K2 → K1`)* | — | `Вверх + Влево/Вправо` | Прыжок кувырком (`1 + 7 = 8` тайлов оригинала) через пропасти и удар ногой в полёте (работает и двумя кнопками, и переносом одного пальца с `Влево`/`Вправо` на `Вверх` у края балки + страховка «Coyote Jump» 1 тик после схода с кромки!) |
| **K4 Вниз** *(жёлтая)* | `7 – 8` | `PB – PC` (`17–18`) | Спуск на лестницу (с автоцентровкой в проём шахты), присед (`DUCK`) под пулями и ножами |
| **K4 + K5** | — | `Вниз + Огонь` | Нижний удар в приседе / низкий бросок оружия (отлично работает против собак) |
| **K3 Влево** *(зелёная)* | `5 – 6` | `PA – PB` (`16–17`) | Разворот / бег влево, сход с лестницы влево, выбор уровня `<` в меню |
| **K2 Вправо** *(синяя)* | `3 – 4` | `PC – PG` (`18–15`) | Разворот / бег вправо, сход с лестницы вправо, выбор уровня `>` в меню |
| **K5 Огонь** *(серая центр)* | `9 – 10` | `P9 – PG` (`8–15`) | Удар рукой (с места, на бегу и с разворота), бросок предмета из `HELD`, обыск ящика, переключение `CONSOLE` (**зелёный = открыто / красный = закрыто** на пульте и в `NEAR`), взятие `DISK` / закладка `BOMB` |

---

### Бесконечное время или классический таймер 1985 года

В самом верху файла `saboteur_s3/saboteur_s3.ino` (**строка 58**) вынесен переключатель режима времени:

```cpp
#define INFINITE_TIME  1   // 1 = бесконечное время для спокойного обхода всех 120 комнат (по умолчанию)
                           // 0 = оригинальный обратный отсчёт миссии и часовой бомбы 1985 года
```

---

### Сборка и прошивка в Arduino IDE

1. В менеджере плат Arduino IDE установите пакет **ESP32 by Espressif Systems** (версия `3.x`).
2. В менеджере библиотек установите:
   - **Adafruit GFX Library**
   - **Adafruit ST7735 and ST7789 Library**
3. Откройте файл `saboteur_s3/saboteur_s3.ino`.
4. Выберите плату **ESP32S3 Dev Module**:
   - **Flash Size**: `4MB` / `8MB` / `16MB` *(скетч со всеми 120 комнатами занимает < 300 КБ)*
   - **PSRAM**: `Disabled` *(не требуется)*
5. Нажмите **Upload (Загрузка)** — готово!

---

### Repository Layout · Структура репозитория

```text
saboteur-esp32-s3/
├── README.md                  # Bilingual documentation (EN + RU)
├── LICENSE                    # Non-Commercial Fan Tribute Notice + Engine License
├── marshrut_k_vertoletu.png   # Bonus: full annotated map & 2.2x girder guide to Helicopter
├── PROHOZHDENIE_PO_TOCHKAM.txt# Bonus: step-by-step text walkthrough matching points 1..8, A, B
├── docs/
│   └── index.html             # Self-contained HTML5 browser console (ready for GitHub Pages!)
├── assets/
│   ├── banner.png             # Project header banner (960x200)
│   ├── showcase.png           # 1:1 framebuffer captures from V4.5 firmware
│   └── wiring.png             # ESP32-S3 + ST7789 + Speaker/Buzzer + 5-Wire Pad diagram
└── saboteur_s3/
    └── saboteur_s3.ino        # Self-contained firmware sketch (all 120 rooms inside)
```

---

### Credits & Acknowledgments · Благодарности

- **Clive Townsend & Durell Software (1985)** — for creating the immortal ZX Spectrum classic ***Saboteur!***. Please support Clive Townsend's official releases on [Steam](https://store.steampowered.com/app/945780/Saboteur/) and modern consoles!
- **Pavero (2002), Mike Myers (2010) & Sdh (2023) (`zx-spectrum.cz`)** — for the community ZX Spectrum map used as the base for `marshrut_k_vertoletu.png`.
- Z80 / UKNC community disassembly reference (`S1CORE`, `S1ROOM`, `S1TILE`, `S1FONT`) used to verify 1:1 room geometry, sprite sheets, and object rules across all 120 rooms.
- Dedicated as a **100% free, non-commercial gift** to all **ZX Spectrum lovers** and **ESP32 DIY enthusiasts** around the world!
