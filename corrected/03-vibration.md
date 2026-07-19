# C. Вибрация — ускорение в диапазоне частот

Вибрационные нормы задаются двумя способами: **случайная вибрация** (спектральная плотность мощности PSD в g²/Гц + суммарное СКЗ в g rms по диапазону частот) и **синусоидальная** (амплитуда ускорения g в полосе частот Гц).

## Случайная вибрация (PSD-профиль, СКЗ в g)

| Стандарт / профиль | Диапазон | Пик СПМ / открытые узлы | Overall Grms |
|---|---|---|---|
| **MIL-STD-810G, Method 514.6, Cat. 4** — грузовик по шоссе (vertical) | 10–500 Гц | 0,015 g²/Гц (10–40 Гц) | **1,04 g** (vert.); 0,74 (long.); 0,20 (transv.) |
| **ASTM D4169-16 / ISTA Steel Spring Truck** | 1–200 Гц | 0,018 g²/Гц (3–4 Гц, Medium) | **0,40 / 0,54 / 0,70 g** (Low / Medium / High) |
| **ISTA 3A** — магистральный прицеп | 1–200 Гц | 0,02 g²/Гц (3–5 Гц) | **0,53 g** |
| **ISTA 3A** — развозной автомобиль | 1–200 Гц | 0,035 g²/Гц (3–4 Гц) | **0,46 g** |
| **ISTA Air-Ride Truck, amendment 2C/3H** | 1–100 Гц | 0,009 g²/Гц (2 Гц) | **0,304 g** |
| **ISO 13355:2016** — вертикальная случайная (упаковка) | **2–200 Гц** | из открытых узлов: ≈0,012 g²/Гц | **NON-VERIFIABLE** (полная Table A.1 за пейволлом) |

> 📊 **Проверенные полные и частичные PSD-профили по узловым точкам (Hz → g²/Гц)** для этих стандартов вынесены в отдельный файл: [05-psd-profiles.md](05-psd-profiles.md).

### MIL-STD-810G, Method 514.6, Category 4 (Truck/Trailer, secured cargo)
Дословно: *«RMS Acceleration (Grms): Vertical – 1.04; Transverse – 0.20; Longitudinal – 0.74»*.
Узлы PSD по вертикали (Common carrier, шоссе США): 10 Гц → 0,015; 40 Гц → 0,015; 500 Гц → 0,00015 g²/Гц.
Двухколёсный прицеп заметно жёстче: vertical **4,43 Grms**.

- [MIL-STD-810G Method 514.6 (vibrationdata, PDF)](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf)

### ASTM D4169-16 (Truck vibration) + ASTM D4728 (метод)
D4169-16 использует форму профиля **ISTA Steel Spring Truck**. Измеренные 90/95/99-е процентили: **0,40/0,50/0,73 Grms**; испытательные Low/Medium/High: **0,40/0,54/0,70 Grms**. Для standard 60-minute truck sequence рекомендуются Low/Medium/High длительностью **40/15/5 минут**, а не один Medium level. Конкретный truck profile D4169-16 занимает **1–200 Гц**; D4728 задаёт метод random-vibration testing, а не универсальный диапазон 1–200 Гц.

- [Обоснование ASTM (Lansmont, PDF)](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf) · [DDL](https://www.ddltesting.com/blog/astm-d4169-truck-profile-update/)

### ISTA 3A / 3E
ISTA 3A для parcel delivery ≤70 кг содержит truck-профили over-the-road trailer **0,53 Grms** и pick-up & delivery **0,46 Grms** (диапазон 1–200 Гц). ISTA 3E для unitized loads of similar products shipped FTL содержит Steel Spring Truck **0,54 Grms**. Air-Ride **0,304 Grms** — отдельный amendment к Procedures 2C/3H, а не профиль ISTA 3E.

- [ISTA 3A 2004 (PDF, стр. 11–12)](https://u.dianyuan.com/bbs/u/44/1155520137.pdf) · [ISTA 3E 2017 (PDF)](https://v4-upload.digoodcms.com/162/editor_1583888042_ISTA_3E_2017.pdf)

### ISO 13355:2016 (Vertical random vibration test)
*«The frequency range shall be 2 Hz to 200 Hz, with a resolution of at least 1 Hz»*. Уровни в (м/с²)²/Гц. Подтверждены только три узла открытого Foreword; полная Table A.1 выше 18 Гц и Overall Grms за пейволлом — **NON-VERIFIABLE**.

- [Sample PDF (iTeh)](https://cdn.standards.iteh.ai/samples/62098/1b38f166bed34db2a38fa02f0ef07f96/ISO-13355-2016.pdf) · [Карточка ISO](https://www.iso.org/standard/62098.html)

## Синусоидальная вибрация (амплитуда g в полосе Гц)

### ГОСТ 28203-89 (= IEC 60068-2-6, Test Fc)
ГОСТ 28203 — общий метод синусоидальной вибрации с выбираемыми полосами и амплитудами. В таблице применений для аппаратуры наземного/железнодорожного транспорта встречается **10–150 Гц при 1–2 g**, а для элементов наземного транспорта — **10–500 Гц**. Полоса 10–55 Гц не обозначена как типовой транспортный режим.

- [Полный текст ГОСТ 28203-89 (PDF), Табл. 3–5](https://files.stroyinf.ru/Data2/1/4294826/4294826584.pdf)

### ГОСТ 30631-99 (группы механического исполнения)
По Table Б.1 ГОСТ 30631 группы **M33/M34/M47** имеют уровни **0,5–200 Гц / 2 g** и **200–500 Гц / 5 g**; для **M23** второй уровень 200–500 Гц / 5 g не задан. Это группы исполнения технических изделий, а не универсальные режимы любого груза.

- [PDF, Table Б.1 (MegaNorm)](https://meganorm.ru/Data2/1/4294849/4294849944.pdf)

## Важное замечание
**ГОСТ Р 51908-2002** (п. 5.4) прямо оговаривает: вибронагрузки при перевозке *«как правило, при расчётах и испытаниях не учитывают, так как учёт ударных нагрузок… обеспечивает соответствие»*. Этот вывод действует внутри области данного упаковочного стандарта, а не для всей российской системы и любого груза.
