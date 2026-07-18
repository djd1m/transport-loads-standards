# C. Вибрация — ускорение в диапазоне частот

Вибрационные нормы задаются двумя способами: **случайная вибрация** (спектральная плотность мощности PSD в g²/Гц + суммарное СКЗ в g rms по диапазону частот) и **синусоидальная** (амплитуда ускорения g в полосе частот Гц).

## Случайная вибрация (PSD-профиль, СКЗ в g)

| Стандарт / профиль | Диапазон | Пик СПМ | Overall Grms |
|---|---|---|---|
| **MIL-STD-810G, Method 514.6, Cat. 4** — грузовик по шоссе (vertical) | 10–500 Гц | 0,015 g²/Гц (10–40 Гц) | **1,04 g** (vert.); 0,74 (long.); 0,20 (transv.) |
| **ASTM D4169-16 / ISTA Steel Spring Truck** | 1–200 Гц | 0,018 g²/Гц (3–4 Гц) | **0,54 g** (Medium); 0,40 (Low) / 0,73 (High) |
| **ISTA 3A** — магистральный прицеп | 1–200 Гц | 0,02 g²/Гц (3–5 Гц) | **0,53 g** |
| **ISTA 3A** — развозной автомобиль | 1–200 Гц | 0,035 g²/Гц (3–4 Гц) | **0,46 g** |
| **ISO 13355:2016** — вертикальная случайная (упаковка) | **2–200 Гц** | ≈ 0,012 g²/Гц | (за пейволлом) |

> 📊 **Полные PSD-профили по узловым точкам (Hz → g²/Гц)** для всех этих стандартов вынесены в отдельный файл: [05-psd-profiles.md](05-psd-profiles.md).

### MIL-STD-810G, Method 514.6, Category 4 (Truck/Trailer, secured cargo)
Дословно: *«RMS Acceleration (Grms): Vertical – 1.04; Transverse – 0.20; Longitudinal – 0.74»*.
Узлы PSD по вертикали (Common carrier, шоссе США): 10 Гц → 0,015; 40 Гц → 0,015; 500 Гц → 0,00015 g²/Гц.
Двухколёсный прицеп заметно жёстче: vertical **4,43 Grms**.

- [MIL-STD-810G Method 514.6 (vibrationdata, PDF)](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf)

### ASTM D4169-16 (Truck vibration) + ASTM D4728 (метод)
D4169-16 взял форму профиля из **ISTA Steel Spring Truck** и три уровня: Low **0,40** / Medium **0,54** / High **0,73** Grms (90/95/99-й процентили реальных данных). Метод случайной вибрации — **ASTM D4728** (1–200 Гц).

- [Обоснование ASTM (Lansmont, PDF)](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf) · [DDL](https://www.ddltesting.com/blog/astm-d4169-truck-profile-update/)

### ISTA 3A / 3E
Truck-профили: over-the-road trailer **0,53 Grms**, pick-up & delivery **0,46 Grms** (диапазон 1–200 Гц). ISTA 3E Steel Spring Truck — **0,54 Grms**.

- [ISTA 3A 2004 (PDF, стр. 11–12)](https://u.dianyuan.com/bbs/u/44/1155520137.pdf) · [ISTA 3E 2017 (PDF)](https://v4-upload.digoodcms.com/162/editor_1583888042_ISTA_3E_2017.pdf)

### ISO 13355:2016 (Vertical random vibration test)
*«The frequency range shall be 2 Hz to 200 Hz, with a resolution of at least 1 Hz»*. Уровни в (м/с²)²/Гц; полная таблица A.1 — за пейволлом.

- [Sample PDF (iTeh)](https://cdn.standards.iteh.ai/samples/62098/1b38f166bed34db2a38fa02f0ef07f96/ISO-13355-2016.pdf) · [Карточка ISO](https://www.iso.org/standard/62098.html)

## Синусоидальная вибрация (амплитуда g в полосе Гц)

### ГОСТ 28203-89 (= IEC 60068-2-6, Test Fc)
Типовой транспортный режим **10–55 Гц**. Выше частоты перехода амплитуда ускорения задаётся ступенями 0,5 / 1 / 2 / 5 g (до 10–50 g в жёстких степенях), ниже перехода — постоянное перемещение (напр. 0,35 мм).

- [Полный текст ГОСТ 28203-89 (PDF), Табл. 3–5](https://files.stroyinf.ru/Data2/1/4294826/4294826584.pdf)

### ГОСТ 30631-99 (группы механического исполнения)
Куда ГОСТ 23216 и 51908 отсылают за вибрацией. Транспортные группы М23/М33/М34/М47: **0,5–200 Гц при 20 м/с² (2 g)** и **200–500 Гц при 50 м/с² (5 g)**.

- [docs.cntd.ru](https://docs.cntd.ru/document/gost-30631-99) · [PDF, Табл. Б.1](https://meganorm.ru/Data2/1/4294849/4294849944.pdf)

## Важное замечание
**ГОСТ Р 51908-2002** (п. 5.4) прямо оговаривает: вибронагрузки при перевозке *«как правило, при расчётах и испытаниях не учитывают, так как учёт ударных нагрузок… обеспечивает соответствие»* — то есть в российской системе транспортную тряску моделируют преимущественно **ударами** (см. [02-shock.md](02-shock.md)), а не отдельным виброиспытанием.
