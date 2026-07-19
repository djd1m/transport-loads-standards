# Адверсарная проверка исправленной редакции исследования «Нормы механических нагрузок при автоперевозке груза»

Дата повторной проверки: 2026-07-19.

Построчно проверены `corrected/README.md`, `01-load-restraint.md`, `02-shock.md`, `03-vibration.md`, `04-summary.md`, `05-psd-profiles.md` и `sources.md`. Отчёт v1 использовался только как перечень прежних утверждений и 22 требовавшихся исправлений. Ни один прежний вердикт не переносился: все приведённые ниже решения основаны на заново открытых интернет-источниках. Для длинных PSD-таблиц сверена каждая опубликованная в исследовании пара `частота → PSD`, а не выборка.

Вердикт **НЕПРОВЕРЯЕМО** применяется, когда первичный текст закрыт, отсутствует или утверждение не идентифицирует проверяемый источник. Такие строки исключены из знаменателя точности. Статус URL **OK** означает одновременно: адрес открылся и его содержание подтверждает ту роль, ради которой адрес приведён. Карточка стандарта считается подтверждением названия, scope и статуса, но не закрытой числовой таблицы.

## Таблица ссылок

Проверены 34 уникальных адреса из `sources.md` и всех инлайн-ссылок; повторяющийся ISTA 3A посчитан один раз, как и в v1.

| URL | Статус | Комментарий |
|---|---|---|
| [ADR 2017, 7.5.7](https://adrbook.com/en/2017/ADR/7.5.7) | OK | Открывается; 7.5.7.1 признаёт крепление по EN 12195-1 достаточным, 7.5.7.5 относится к открыванию упаковок. Для редакции 2025 вывод независимо подтверждён WKO. |
| [ASTM D880 preview](https://cdn.standards.iteh.ai/samples/111043/6ad8ddf0924a42e980c222ff8b9bafec/ASTM-D880-92-2021-.pdf) | OK | Открывается; подтверждает nominal 10° incline, необходимость заданной спецификацией скорости и границы метода. |
| [IEC 60068-2-27 preview, iTeh](https://cdn.standards.iteh.ai/samples/12767/43b88e20f96940079f7665a7e90abc02/IEC-60068-2-27-2008.pdf) | OK | Открывается; подтверждает формы импульса, число ударов, Table 1 и информативный характер Figure B.5. |
| [EN 12195-1:2010, SIST/iTeh](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf) | OK | Открывается; Table 2 и scope подтверждают коэффициенты, `a=c·g`, изменения факторов и исключение ТС ≤3,5 т. Это перепечатка, не сервер CEN. |
| [ISO 13355:2016 sample](https://cdn.standards.iteh.ai/samples/62098/1b38f166bed34db2a38fa02f0ef07f96/ISO-13355-2016.pdf) | OK | Открывается; подтверждает scope, 2–200 Гц, resolution 1 Гц и три открытых узла из Foreword. Annex A целиком отсутствует. |
| [MIL-STD-810H Method 516.8, CVG](https://cvgstrategy.com/wp-content/uploads/2019/08/MIL-STD-810H-Method-516.8-Shock.pdf) | OK | Открывается; подтверждает Procedures I/II/IV и все выписанные уровни. Частная копия, не официальный PDF DoD. |
| [ГОСТ 16962.2-90, DNAOP](https://dnaop.com/html/65965_6.html) | OK | Открывается; показывает полусинус для метода 100-2 и отдельно метод 104-1, но не устанавливает однозначную связь между ними. Поэтому корректно поддерживает помету НЕПРОВЕРЯЕМО. |
| [EN 12195-1:2003/2010 comparison, Doczz](https://doczz.net/doc/2608457/en-12195-1-2010) | OK | Открывается; индексированная копия показывает неизменность основных `cx/cy` и изменения safety/friction factors. |
| [ТР ТС 018/2011, ЕЭК](https://eec.eaeunion.org/comission/department/deptexreg/tr/bezopKolesnTrS.php) | OK | Открывается как официальная карточка и подтверждает название/scope регламента. Сама карточка не доказывает отрицательное утверждение об отсутствии любой числовой нормы на груз; это учтено отдельно в таблице фактов. |
| [ГОСТ 28203-89](https://files.stroyinf.ru/Data2/1/4294826/4294826584.pdf) | OK | Открывается; полный текст подтверждает selectable sine severities и таблицы применений 10–150/10–500 Гц. |
| [ГОСТ 23216-78](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) | OK | Открывается; факсимиле Table 14 подтверждает числовую сетку, категории и примечание об исключении 75/50/20 g для изделий с нормированным креплением к кузову. |
| [ГОСТ 26653-2015, GKTGS](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf) | OK | Открывается; Table А.1, формула и библиография подтверждают коэффициенты, `g=9,81` и ссылку на CTU Code. Частное зеркало. |
| [ISTA Air-Ride 2C/3H](https://ista.org/docs/2011-2C3H_AirRideVibration.pdf) | OK | Открывается на официальном домене ISTA; подтверждает 0,304 Grms и восемь узлов для Procedures 2C и 3H. Это PDF-лист, а не «карточка». |
| [ГОСТ Р 51909-2002, MegaNorm](https://meganorm.ru/Data1/10/10374/index.htm) | OK | Открывается; Table 3 подтверждает ударную сетку, последовательное применение уровней и `g=10 м/с²` в примечании. |
| [ГОСТ Р 51908-2002, полный HTML](https://meganorm.ru/Data2/1/4294816/4294816273.htm) | OK | Открывается; подтверждает Tables 3–5, п. 5.4, высоты свободного падения и scope. В OCR есть потерянный ноль в `40 км/ч`, поэтому для этой строки использовано также факсимиле ГОСТ 23216. |
| [ГОСТ 30631-99](https://meganorm.ru/Data2/1/4294849/4294849944.pdf) | OK | Открывается; Table Б.1 подтверждает различие M23 и M33/M34/M47. |
| [ГОСТ Р 51908-2002, индекс](https://meganorm.ru/Index2/1/4294816/4294816273.htm) | OK | Открывается; подтверждает обозначение, название, scope и ведёт к полному тексту. |
| [ГОСТ 33716-2015, Росстандарт](https://protect.gost.ru/gost/details/25a055b0-8f22-420a-85d7-ccf0a34f53bb) | OK | Официальная карточка открывается; подтверждает, что документ относится к заготовкам коробок, коробкам и пачкам. |
| [ГОСТ 26653-2015, Росстандарт](https://protect.gost.ru/gost/details/33fa95cc-d63b-4ccb-b53c-3abec237a447) | OK | Официальная карточка открывается; подтверждает название, scope и статус. Числа подтверждаются отдельным полным текстом. |
| [ГОСТ 33715-2015, Росстандарт](https://protect.gost.ru/gost/details/9b260508-46ef-478f-82e4-099f55627151) | OK | Официальная карточка открывается; подтверждает crane/lifting scope и замену на ГОСТ 33715-2025. |
| [Сейсмо-Гарант](https://seismo-garant.ru/ispytaniya_transportirovanie) | OK | Открывается; подтверждает только заявленную роль частного лабораторного примера 20 g / 5–20 мс / 2000 ударов для 154 кг. |
| [sicurezzadelcarico.it, EN 12195-1](https://sicurezzadelcarico.it/index.php/en/laws-regulations/technical-standards/en-12195-1/) | OK | Открывается; вторично воспроизводит основные коэффициенты и `g=9,81`. |
| [ASTM D880, официальная карточка](https://store.astm.org/standards/d880) | OK | Открывается; подтверждает scope и прямое исключение rail-car coupling. |
| [IEC 60068-2-27, StudyLib](https://studylib.net/doc/26223921/iec-60068-2-27) | OK | Открывается; неофициальная полная копия подтверждает Table 1, Annex A и Figure B.5. |
| [ISTA 3A 2004](https://u.dianyuan.com/bbs/u/44/1155520137.pdf) | OK | Открывается; подтверждает ≤70 кг, drop sequences и все 28 выписанных PSD-узлов трёх профилей. Частная старая копия. |
| [ISTA 3E 2017](https://v4-upload.digoodcms.com/162/editor_1583888042_ISTA_3E_2017.pdf) | OK | Открывается; подтверждает FTL/unitized-load scope, 0,54 Grms, 12 узлов и 1,777 in. Частная копия. |
| [ASTM D4169-16](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf) | OK | Открывается; подтверждает Schedule A, drop heights, doubled last manual impact и D5487/Δv. Частная копия исторической редакции. |
| [UNECE CTU Code, Chapter 5](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions) | OK | Открывается; официальная страница подтверждает 0,8/0,5/0,5/1,0 и `g=9,81`. |
| [DDL, D4169 Truck Profile Update](https://www.ddltesting.com/blog/astm-d4169-truck-profile-update/) | OK | Открывается; вторично подтверждает Steel Spring shape, измеренные процентили и переход к нескольким уровням. |
| [IRU Safe Load Securing](https://www.iru.org/sites/default/files/2016-01/en-safe-load-securing-8th.pdf) | OK | Открывается; подтверждает пример 0,5/0,8/0,5, `cz=1,0`, `fs=1,25/1,1` и статус руководства. |
| [ISO 13355:2016, официальная карточка](https://www.iso.org/standard/62098.html) | OK | Открывается; подтверждает scope, edition 2 и статус `Published/Confirmed`. Числовой Annex A платный. |
| [Lansmont, D4169 rationale](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf) | OK | Открывается; подтверждает 0,40/0,50/0,73 measured, 0,40/0,54/0,70 test, 40/15/5 min и все Table 2 breakpoints. |
| [MIL-STD-810G Method 514.6](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf) | OK | Открывается; подтверждает все опубликованные в исследовании Cat.4 узлы, Grms, длительности и scope secured cargo. Частная копия. |
| [WKO, ADR 2025](https://www.wko.at/oe/handel/energiehandel/leitfaden-gefahrguttransport.pdf) | OK | Открывается; прямо указывает ADR 2025, 7.5.7.1 и EN 12195-1:2010. Это отраслевое руководство, не официальный текст ADR. |

Итого текущих URL: **34 OK из 34 = 100 %**. Это резко лучше 17/34 в v1. Доступность не превращает частные зеркала во владельцев стандартов; тип и ограничение каждого источника сохранены в комментариях.

## Таблица фактов

Повторения одной и той же цифры в README, профильном файле и summary объединены в один кластер с перечислением всех мест. Это предотвращает искусственное завышение знаменателя повторным подсчётом одинакового вывода.

| № | Утверждение | Файл | Вердикт | Доказательство |
|---:|---|---|---|---|
| 1 | Каждый факт имеет открываемую ссылку; закрытые части явно NON-VERIFIABLE | `README.md:7`; `04-summary.md:33–42` | ЧАСТИЧНО | Все 34 адреса открылись, а ISO/D5487/полусинус честно оговорены. Но `IRU/EBP` содержит неподкреплённый EBP, а «полные PSD» не полны; обещание абсолютно каждого факта слишком сильное. |
| 2 | Коэффициенты крепления, shock и PSD/синусоида — разные величины, их нельзя свести к одной шкале g | `README.md:20–24`; `04-summary.md:3` | ПОДТВЕРЖДЕНО | EN/CTU задают dimensionless `c`; IEC/MIL — peak + duration/count; Lansmont/ISO — PSD и интегральный Grms. Методическое разделение корректно. |
| 3 | EN/CTU/ГОСТ 26653 используют 9,81 м/с²; ГОСТ Р 51909 округляет g до 10 м/с² | `README.md:26`; `05-psd-profiles.md:5` | ПОДТВЕРЖДЕНО | [CTU](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions), [ГОСТ 26653](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf) и примечание 4 [ГОСТ Р 51909](https://meganorm.ru/Data1/10/10374/index.htm). |
| 4 | Краткий вывод по креплению: 0,8/0,5/0,5/1,0; ADR признаёт EN; EN исключает ≤3,5 т | `README.md:30`; `01-load-restraint.md:3`; `04-summary.md:7` | ПОДТВЕРЖДЕНО | [EN Table 2/scope](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf), [CTU](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions), [ГОСТ 26653](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf), [WKO](https://www.wko.at/oe/handel/energiehandel/leitfaden-gefahrguttransport.pdf). |
| 5 | Краткий вывод по российским ударам и MIL | `README.md:31`; `04-summary.md:11–12` | ЧАСТИЧНО | MIL разграничен верно. Но [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) также освобождает изделия с нормированным креплением к кузову от 75/50/20 g, а для 50–200 кг содержит дополнительные 15/10 g, отсутствующие в своде. |
| 6 | Единого truck PSD нет; перечисленные commercial/MIL диапазоны и Grms | `README.md:32`; `04-summary.md:19` | ПОДТВЕРЖДЕНО | [ISTA Air-Ride](https://ista.org/docs/2011-2C3H_AirRideVibration.pdf), [ISTA 3A](https://u.dianyuan.com/bbs/u/44/1155520137.pdf), [Lansmont](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf), [MIL 514.6](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). Scope military composites отдельно оговорён. |
| 7 | EN Table 2: 0,8 forward; 0,5 rearward/sliding; tilting 0,5/0,6; down 1,0 | `01-load-restraint.md:7–18` | ПОДТВЕРЖДЕНО | Буквально совпадает с [EN/SIST Table 2](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf). |
| 8 | EN 12195-1:2010 не охватывает ТС полной массой ≤3,5 т | `01-load-restraint.md:3` и итоги | ПОДТВЕРЖДЕНО | [Scope EN/SIST](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf) прямо исключает vehicles ≤3500 kg. |
| 9 | `a=c·g`, g=9,81 м/с² | `01-load-restraint.md:3,19` | ПОДТВЕРЖДЕНО | Определение и значение есть в [EN](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf) и [CTU](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions). |
| 10 | Основные 0,8/0,5/0,5 не изменились с EN 2003; введены `fS=1,1/1,25`, `fμ=0,75` | `01-load-restraint.md:21` | ПОДТВЕРЖДЕНО | Foreword [EN/SIST](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf) и [comparison](https://doczz.net/doc/2608457/en-12195-1-2010). |
| 11 | CTU road: 0,8/0,5/0,5/1,0 и `a=0,8g` | `01-load-restraint.md:27–30` | ПОДТВЕРЖДЕНО | [UNECE Chapter 5](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions) содержит формулу и таблицу. |
| 12 | IRU применяет EN, не является отдельной обязательной нормой; пример `fs=1,25/1,1` | `01-load-restraint.md:32–35` | ПОДТВЕРЖДЕНО | [IRU guide](https://www.iru.org/sites/default/files/2016-01/en-safe-load-securing-8th.pdf), расчётный пример и издательский статус. |
| 13 | Колонка `IRU/EBP` подтверждает также EBP | `01-load-restraint.md:7–13` | НЕПРОВЕРЯЕМО | EBP не расшифрован, отдельного URL/издания нет. IRU подтверждён, но присутствие EBP в объединённом заголовке проверить невозможно. |
| 14 | ГОСТ 26653: А.1 0,8/0,5/0,5/≥1,0; `Fг=0,8·Q·g`, g=9,81 | `01-load-restraint.md:37–41` | ПОДТВЕРЖДЕНО | Полный [ГОСТ 26653](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf). |
| 15 | ГОСТ 26653 ссылается на CTU Code и использует совпадающий набор | `01-load-restraint.md:38` | ПОДТВЕРЖДЕНО | Библиография [ГОСТ 26653](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf) содержит CTU Code; числа совпадают с [CTU](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions). |
| 16 | ГОСТ 26653 — дословная калька CTU Annex 7 | `01-load-restraint.md:38`; `04-summary.md:39` | НЕПРОВЕРЯЕМО | Совпадение и ссылка доказаны, процесс/дословность заимствования — нет. Текущая редакция правильно сняла категоричность. |
| 17 | ADR не задаёт свою таблицу; EN находится в 7.5.7.1, а 7.5.7.5 — открывание упаковок | `01-load-restraint.md:43–46` и итоги | ПОДТВЕРЖДЕНО | [ADR 2017](https://adrbook.com/en/2017/ADR/7.5.7) и [WKO ADR 2025](https://www.wko.at/oe/handel/energiehandel/leitfaden-gefahrguttransport.pdf). |
| 18 | ГОСТ 33715 — crane attachments, заменён 33715-2025; 33716 — boxes/packs | `01-load-restraint.md:48–49`; `04-summary.md:29` | ПОДТВЕРЖДЕНО | Официальные карточки [33715](https://protect.gost.ru/gost/details/9b260508-46ef-478f-82e4-099f55627151) и [33716](https://protect.gost.ru/gost/details/25a055b0-8f22-420a-85d7-ccf0a34f53bb). |
| 19 | Shock-задача описывается peak, duration, count и при наличии методом pulse shape | `02-shock.md:3` | ПОДТВЕРЖДЕНО | Определение severity в [IEC 60068-2-27](https://cdn.standards.iteh.ai/samples/12767/43b88e20f96940079f7665a7e90abc02/IEC-60068-2-27-2008.pdf) и структура [ГОСТ Р 51909 Table 3](https://meganorm.ru/Data1/10/10374/index.htm). |
| 20 | Scope ГОСТ 23216 и ГОСТ Р 51908/51909 ограничен электротехническими/техническими изделиями и упаковкой | `02-shock.md:7` | ПОДТВЕРЖДЕНО | Вводная часть [ГОСТ 23216](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf), scope [51908](https://meganorm.ru/Index2/1/4294816/4294816273.htm) и [51909](https://meganorm.ru/Data1/10/10374/index.htm). |
| 21 | Сжатые определения Л/С/Ж для автотранспорта | `02-shock.md:13–16` | ЧАСТИЧНО | Указанные плохие дороги/скорости верны, но [Table 1 ГОСТ 23216](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) также включает Л до 200 км и С 200–1000 км по асфальту, Ж >1000 км по асфальту и multimodal branches. Строка С смешивает дистанцию плохой дороги и число перегрузок. |
| 22 | Table 14 ГОСТ 23216 и Table 3 ГОСТ Р 51909 совпадают; 51908 имеет отдельные Tables 3–5 | `02-shock.md:9,39`; `04-summary.md:27` | ПОДТВЕРЖДЕНО | Прямая сверка [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf), [Table 3](https://meganorm.ru/Data1/10/10374/index.htm) и [51908](https://meganorm.ru/Data2/1/4294816/4294816273.htm). |
| 23 | Полусинусная форма российской ударной сетки | `02-shock.md:11`; `04-summary.md:38` | НЕПРОВЕРЯЕМО | Таблицы задают peak/duration/count, но не форму; [ГОСТ 16962.2](https://dnaop.com/html/65965_6.html) не связывает однозначно метод 100-2 с транспортным 104-1. |
| 24 | ≤50 кг, Л/С/Ж: 75/15/10 g, 2–6/5–20 мс, 0,04/0,2/2; 0,4/2/20; 2/8,8/88 тыс. | `02-shock.md:20–24,29`; `README.md:31`; `04-summary.md:11` | ЧАСТИЧНО | Все числа и последовательное применение подтверждены [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf). Но примечание 1 освобождает изделия с нормированным креплением к кузову от 75 g; эта существенная для автоперевозки оговорка отсутствует. |
| 25 | 50–75 кг представлены только 50 g / 2–6 мс | `02-shock.md:25` | ЧАСТИЧНО | [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) содержит также 15 g и 10 g с теми же L/S/Ж counts; 50 g не применяется при нормированном креплении к кузову. Строка численно верна, но неполна. |
| 26 | 75–200 кг представлены только 20 g / 5–20 мс | `02-shock.md:26`; `04-summary.md:11` | ЧАСТИЧНО | [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) содержит также 15 g и 10 g; 20 g исключается при нормированном креплении. |
| 27 | 200–1000 кг: 8 g / 2–20 мс, 2,2/11/110 тыс. | `02-shock.md:27` | ПОДТВЕРЖДЕНО | Совпадает с [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) и [Table 3](https://meganorm.ru/Data1/10/10374/index.htm). |
| 28 | Для ≤50 кг применяются несколько уровней, а не один максимум | `02-shock.md:29` | ПОДТВЕРЖДЕНО | Текст перед Table 3 [ГОСТ Р 51909](https://meganorm.ru/Data1/10/10374/index.htm) требует последовательного воздействия всех ускорений данной mass group. |
| 29 | Горизонтально до 200 кг: 12 g, 5–20 мс; Ж 2 тыс. | `02-shock.md:31–32`; `04-summary.md:11` | ПОДТВЕРЖДЕНО | Продольная и поперечная строки [Table 14](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf). |
| 30 | Лабораторный пример 75–200 кг: 20 g / 5–20 мс / 2000 | `02-shock.md:37` | ПОДТВЕРЖДЕНО | [Сейсмо-Гарант](https://seismo-garant.ru/ispytaniya_transportirovanie) приводит пример 154 кг с этими параметрами. Это лишь secondary example. |
| 31 | ГОСТ Р 51908 Table 5: Ж 1,5/1,2/0,5 м; падение не проводят при запрещающем знаке, это не «Хрупкое» | `02-shock.md:41–42` | ПОДТВЕРЖДЕНО | [ГОСТ Р 51908](https://meganorm.ru/Data2/1/4294816/4294816273.htm), Table 5 и п. 5.5. |
| 32 | IEC: half-sine/final-peak saw-tooth/trapezoid; 3/100/500/1000/5000 на направление; directions задаёт specification | `02-shock.md:46–49` | ПОДТВЕРЖДЕНО | [IEC preview](https://cdn.standards.iteh.ai/samples/12767/43b88e20f96940079f7665a7e90abc02/IEC-60068-2-27-2008.pdf) и [полный текст](https://studylib.net/doc/26223921/iec-60068-2-27). |
| 33 | IEC Table 1: 20 gn/11 и 30 gn/18; Annex A: 15 gn/11 и 30 gn/18 для отдельных secured transport cases; универсальной нормы нет | `02-shock.md:47`; `04-summary.md:13` | ПОДТВЕРЖДЕНО | Table 1 и Annex A [полного текста](https://studylib.net/doc/26223921/iec-60068-2-27); relevant specification выбирает severity. |
| 34 | Figure B.5 сравнивает спектры 300/18 и 200/3–20, а не назначает severity | `02-shock.md:47` | ПОДТВЕРЖДЕНО | Подпись и положение в informative Annex B [IEC](https://cdn.standards.iteh.ai/samples/12767/43b88e20f96940079f7665a7e90abc02/IEC-60068-2-27-2008.pdf). |
| 35 | Якобы извлечённые данные IEC 60068-2-64 | `04-summary.md:36` | НЕПРОВЕРЯЕМО | В исследовании нет URL и идентифицируемых узлов IEC 60068-2-64. Текущая редакция правильно не делает из них числового вывода. |
| 36 | MIL Procedure I: terminal-peak sawtooth 11 мс, ground 40 G, truck/semitrailer-mounted 20 G | `02-shock.md:51–52`; `README.md:31`; `04-summary.md:12` | ПОДТВЕРЖДЕНО | [Method 516.8, Table IV/Note 3](https://cvgstrategy.com/wp-content/uploads/2019/08/MIL-STD-810H-Method-516.8-Shock.pdf). Это functional shock установленного оборудования. |
| 37 | Минимум три удара на направление относится к frequent shocks/Procedure I при отсутствии lifecycle data | `02-shock.md:52` | ПОДТВЕРЖДЕНО | [Method 516.8](https://cvgstrategy.com/wp-content/uploads/2019/08/MIL-STD-810H-Method-516.8-Shock.pdf) содержит minimum three per direction именно в оговорённом контексте; текущая квалификация устраняет обобщение v1. |
| 38 | MIL Procedure II: on-road 5,1/6,4/7,6 G×11 мс; off-road 10,2/12,8/15,2 G×5 мс; 42/21/3 per direction | `02-shock.md:54`; `README.md:31`; `04-summary.md:12` | ПОДТВЕРЖДЕНО | [Table 516.8-VII](https://cvgstrategy.com/wp-content/uploads/2019/08/MIL-STD-810H-Method-516.8-Shock.pdf). |
| 39 | Transit Drop <45,4 кг: 122 или 76 см; drops 26/8/5 зависят также от размера | `02-shock.md:56` | ПОДТВЕРЖДЕНО | [Table 516.8-IX](https://cvgstrategy.com/wp-content/uploads/2019/08/MIL-STD-810H-Method-516.8-Shock.pdf). |
| 40 | D4169 AL II: 0–9,1 кг →381 мм; 45,4–90,7 →178 мм | `02-shock.md:60–63` | ПОДТВЕРЖДЕНО | [D4169-16 §10.2.3](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf). |
| 41 | «Последний удар» всегда выполняется с удвоенной высоты/Δv | `02-shock.md:61` | ЧАСТИЧНО | [D4169 Note 1](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf) ограничивает правило последним (шестым) impact последней **manual-handling sequence** в distribution cycle. Текущая фраза теряет это условие. |
| 42 | Shock-machine equivalent velocity change рассчитывается по D5487 | `02-shock.md:61` | ПОДТВЕРЖДЕНО | [D4169 Note 2](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf) прямо требует этот расчёт. |
| 43 | Закрытый D5487 требует именно перечень half-sine/trapezoid | `02-shock.md:61`; `04-summary.md:37` | НЕПРОВЕРЯЕМО | Открытый D4169 подтверждает D5487 и Δv, но не формы; полный D5487 платный. |
| 44 | D880: nominal 10° или иной привод; скорость задаёт specification; не rail-car coupling | `02-shock.md:65–68` | ПОДТВЕРЖДЕНО | [D880 preview](https://cdn.standards.iteh.ai/samples/111043/6ad8ddf0924a42e980c222ff8b9bafec/ASTM-D880-92-2021-.pdf) и [официальная карточка](https://store.astm.org/standards/d880). |
| 45 | ISTA 3A ≤70 кг; базовые 460/300 мм, отдельные 910/600 мм; зависит от package type | `02-shock.md:70–73` | ПОДТВЕРЖДЕНО | [ISTA 3A](https://u.dianyuan.com/bbs/u/44/1155520137.pdf), scope и drop tables. |
| 46 | PSD — g²/Hz breakpoints; Overall Grms — корень из интеграла/площади PSD | `03-vibration.md:3`; `05-psd-profiles.md:3` | ПОДТВЕРЖДЕНО | [Lansmont, p. 11](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf). |
| 47 | Универсальная log-log interpolation для всех профилей | `05-psd-profiles.md:3`; `04-summary.md:40` | НЕПРОВЕРЯЕМО | В открытых текстах универсального межстандартного правила нет. Текущая редакция корректно требует брать правило из конкретного протокола. |
| 48 | MIL common carrier: все V/T/L nodes и 1,04/0,20/0,74 Grms | `03-vibration.md:9,18–23`; `05-psd-profiles.md:13–47` | ПОДТВЕРЖДЕНО | Буквальная сверка всех 18 пар с [Table 514.6C-II](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). |
| 49 | Common carrier: 1609 км за 60 min/axis; при значимом <10 Гц кривую продлевают | `05-psd-profiles.md:14,49` | ПОДТВЕРЖДЕНО | Scenario/Note к [Figure/Table 514.6C-1/II](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). |
| 50 | Two-wheeled trailer: 4,43/1,30/2,86 Grms и пять показанных V nodes | `03-vibration.md:21`; `05-psd-profiles.md:51–64` | ПОДТВЕРЖДЕНО | Все числа совпадают с [Table 514.6C-IV](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). |
| 51 | Полные размеры Table 514.6C-IV: 22/32/40 nodes V/T/L | `05-psd-profiles.md:54,64,211` | ПОДТВЕРЖДЕНО | Буквальный подсчёт колонок [Table 514.6C-IV](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). |
| 52 | Composite wheeled: 2,24/1,48/1,90 Grms и четыре показанных V nodes | `05-psd-profiles.md:66–78`; summary | ПОДТВЕРЖДЕНО | [Table 514.6C-VI](https://www.vibrationdata.com/tutorials/MIL810G_vib.pdf). |
| 53 | ISTA 3A OTR: 0,53 Grms, все 12 nodes 1–200 | `03-vibration.md:11,31`; `05-psd-profiles.md:82–101` | ПОДТВЕРЖДЕНО | Все пары совпадают с [ISTA 3A](https://u.dianyuan.com/bbs/u/44/1155520137.pdf). |
| 54 | ISTA 3A pickup/delivery: 0,46 Grms, все 12 nodes 1–200 | `03-vibration.md:12,31`; `05-psd-profiles.md:103–118` | ПОДТВЕРЖДЕНО | Все пары совпадают с [ISTA 3A](https://u.dianyuan.com/bbs/u/44/1155520137.pdf). |
| 55 | ISTA 3A Air: 1,05 Grms, 4 nodes 2–300; включает truck portion и только under vacuum | `05-psd-profiles.md:120–127` | ПОДТВЕРЖДЕНО | [ISTA 3A Air Simulation](https://u.dianyuan.com/bbs/u/44/1155520137.pdf) прямо содержит nodes и обе оговорки. |
| 56 | ISTA 3E: FTL/unitized similar products; 0,54 Grms, 12 nodes, 1,777 in/45,13 мм | `03-vibration.md:30–33`; `05-psd-profiles.md:131–151` | ПОДТВЕРЖДЕНО | [ISTA 3E 2017](https://v4-upload.digoodcms.com/162/editor_1583888042_ISTA_3E_2017.pdf). |
| 57 | Air-Ride 2C/3H: 0,304 Grms и 8 nodes 1–100, не ISTA 3E | `03-vibration.md:13,31`; `05-psd-profiles.md:155–168` | ПОДТВЕРЖДЕНО | Официальный [ISTA PDF](https://ista.org/docs/2011-2C3H_AirRideVibration.pdf) отдельно подписывает Procedure 2C и Procedure 3H. |
| 58 | D4169-16 использует Steel Spring shape; Medium nodes совпадают с ISTA 3E | `03-vibration.md:10,25–28`; `05-psd-profiles.md:136,172–184` | ПОДТВЕРЖДЕНО | 12 Medium nodes [Lansmont Table 2](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf) совпадают с [ISTA 3E](https://v4-upload.digoodcms.com/162/editor_1583888042_ISTA_3E_2017.pdf). |
| 59 | Measured 90/95/99 = 0,40/0,50/0,73; test Low/Medium/High = 0,40/0,54/0,70 | `03-vibration.md:10,26`; `04-summary.md:30`; `05-psd-profiles.md:174–180` | ПОДТВЕРЖДЕНО | [Lansmont pp. 3–6](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf). |
| 60 | Standard 60-minute sequence: 40/15/5 min | те же файлы | ПОДТВЕРЖДЕНО | [Lansmont Table 1](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf). |
| 61 | Low почти масштабирован; High имеет 1 Hz = 0,00072 как Medium и не восстанавливается одним Grms² | `05-psd-profiles.md:182` | ПОДТВЕРЖДЕНО | [Lansmont Table 2](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf). |
| 62 | 1–200 Гц относится к D4169 truck profile; D4728 — метод, не универсальная полоса | `03-vibration.md:26`; `05-psd-profiles.md:182` | ПОДТВЕРЖДЕНО | [D4169 rationale](https://www.lansmont.com/sites/default/files/wp-content/uploads/2016/06/ASTM-D4169-Truck-Profile-Update-Rationale-Rev.-3-9-22-16.pdf) показывает endpoints; [D4169](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf) ссылается на D4728 как test method. |
| 63 | ISO: 2–200 Гц, resolution 1 Гц, SI units, nodes 2/0,048; 4,18/1,154; conversion ≈0,0120 | `03-vibration.md:14,35–38`; `05-psd-profiles.md:188–198` | ПОДТВЕРЖДЕНО | [ISO sample](https://cdn.standards.iteh.ai/samples/62098/1b38f166bed34db2a38fa02f0ef07f96/ISO-13355-2016.pdf); `1,154/9,81²=0,01199`. Термин источника — resolution, поэтому практическое задание шага следует сверять с протоколом. |
| 64 | Полная ISO Table A.1 и Overall Grms | `03-vibration.md:14,36`; `05-psd-profiles.md:200,216`; `04-summary.md:35` | НЕПРОВЕРЯЕМО | [Sample](https://cdn.standards.iteh.ai/samples/62098/1b38f166bed34db2a38fa02f0ef07f96/ISO-13355-2016.pdf) обрывается до Annex A; [ISO](https://www.iso.org/standard/62098.html) продаёт полный текст. |
| 65 | ГОСТ 28203 — общий sine method с выбираемыми полосами/амплитудами | `03-vibration.md:42–45`; `04-summary.md:20` | ПОДТВЕРЖДЕНО | Раздел 5 и приложения [ГОСТ 28203](https://files.stroyinf.ru/Data2/1/4294826/4294826584.pdf). |
| 66 | Аппаратура ground/rail: 10–150 Гц при 1–2 g; элементы ground: 10–500; 10–55 не transport-typical | те же места | ПОДТВЕРЖДЕНО | Tables B1/C1 [ГОСТ 28203](https://files.stroyinf.ru/Data2/1/4294826/4294826584.pdf): 10–55 относится к промышленным установкам, нужные transport rows — 10–150/10–500. |
| 67 | ГОСТ 30631 M33/M34/M47: 0,5–200/2 g и 200–500/5 g; у M23 второго уровня нет | `03-vibration.md:47–50`; `04-summary.md:21` | ПОДТВЕРЖДЕНО | Прямая сверка Table Б.1 [ГОСТ 30631](https://meganorm.ru/Data2/1/4294849/4294849944.pdf). |
| 68 | ГОСТ Р 51908 п. 5.4 обычно не учитывает vibration в расчёте/испытании упаковки, поскольку учтены shocks; только его scope | `03-vibration.md:52–53` | ПОДТВЕРЖДЕНО | Дословный п. 5.4 [ГОСТ Р 51908](https://meganorm.ru/Data2/1/4294816/4294816273.htm); scope корректно ограничен. |
| 69 | ТР ТС 018/2011 не содержит числовых норм нагрузки на груз и регулирует только vehicle safety | `04-summary.md:28` | ЧАСТИЧНО | Официальная [страница ЕЭК](https://eec.eaeunion.org/comission/department/deptexreg/tr/bezopKolesnTrS.php) подтверждает регламент о безопасности колёсных ТС и его текст/изменения. Но карточка не является прямым доказательством полного отрицательного поиска по 500+ MB официальному PDF; без открытого поискового текста категоричность избыточна. |
| 70 | `05-psd-profiles.md` содержит «полные PSD-профили» всех названных стандартов | `README.md:16`; `05-psd-profiles.md:1` | ОПРОВЕРГНУТО | Сам файл в строках 54, 64, 69, 78, 200–216 признаёт частичные MIL composite tables, только Medium D4169 и три ISO nodes. Заголовок противоречит содержанию. |
| 71 | Тип каждого текущего источника указан безошибочно | `sources.md:1–48`; `04-summary.md:31` | ЧАСТИЧНО | Разделение official/preview/mirror/secondary в основном верно. Но ISTA Air-Ride — официальный PDF, а не `official card`; описание StudyLib как замены ANSI с 403 уже устарело, поскольку ANSI URL теперь открылся. |
| 72 | В исходной редакции сейчас остаются семь закрытых URL и два redirect/login | `04-summary.md:42`; `sources.md:25` | ОПРОВЕРГНУТО | Повторное открытие дало шесть недоступных: старый UNECE + пять docs.cntd. Старый [ANSI preview](https://webstore.ansi.org/preview-pages/iec/preview_iec60068-2-27%7Bed4.0%7Db.pdf), бывший 403 в v1, теперь открывается. MariTerm остаётся anti-bot/redirect, FNAL — login redirect. |

Итого: **72 кластера** — 54 ПОДТВЕРЖДЕНО, 2 ОПРОВЕРГНУТО, 9 ЧАСТИЧНО, 7 НЕПРОВЕРЯЕМО.

Точность проверяемых фактов:

`(54×1 + 9×0,5 + 2×0) / (72−7) = 58,5/65 = 90,0 %`.

## Логика выводов README и 04-summary.md

### Что следует

1. Разделение A/B/C физически и нормативно обосновано. Исправленная редакция больше не сравнивает коэффициент крепления, peak shock и Grms как одну взаимозаменяемую величину.
2. Вывод по креплению следует из EN, CTU, ГОСТ 26653 и ADR. Scope EN ≤3,5 т и несамостоятельная роль ADR/IRU теперь сформулированы корректно.
3. Разделение MIL Procedure I и II следует из Method 516.8. 20 G/11 мс больше не выдаётся за общий режим перевозимого закреплённого груза.
4. Вывод IEC следует: пары из Table 1/Annex A представлены как selectable examples, а не универсальный уровень автогруза.
5. Вывод по вибрации следует из таблиц: универсального truck PSD нет, commercial packaging и military composite profiles имеют разные уровни и scope. Исправленная редакция больше не отбрасывает 0,304/2,24/4,43 Grms и не приписывает D4728 универсальные 1–200 Гц.
6. Финальная оговорка «каталог, не готовая спецификация» логична и необходима.

### Что следует лишь частично

1. Российский shock-вывод всё ещё не годится как полная программа Table 14/Table 3: для 50–75 и 75–200 кг пропущены 15/10 g, а ключевое примечание об исключении 75/50/20 g при нормированном креплении к кузову не вынесено ни в README, ни в summary. Для темы автоперевозки это существеннее самой пиковой цифры.
2. Сжатые категории Л/С/Ж создают впечатление, что определяются только плохими дорогами; асфальтированные и multimodal branches выпали.
3. Заголовок «полные PSD-профили» логически конфликтует с честными предупреждениями о частичных таблицах внутри файла.
4. Negative claim по ТР ТС 018/2011 правдоподобен по scope, но официальная карточка не позволяет воспроизводимо доказать отсутствие любой строки во всём тексте.

### Балл логики

**85 %**: 20/20 за разделение величин; 17/25 за полноту scope/исключений; 35/40 за поддержку итоговых выводов; 13/15 за внутреннюю согласованность и явные границы. Главный вычет — неполная интерпретация российской shock-table, а не MIL/IEC/PSD, которые исправлены убедительно.

## Проверка 22 исправлений из v1

| № v1 | Что требовалось | Вердикт v2 | Свежая проверка |
|---:|---|---|---|
| 1 | Убрать обещание только первоисточников/официальных публикаций | ЧАСТИЧНО | Новая формулировка про зеркала и secondary корректна, все ссылки открылись. Но абсолютное «каждый факт» нарушает неподкреплённый EBP и заголовок «полные PSD». |
| 2 | Разделить 9,81 и округление 10 | ИСПРАВЛЕНО | EN/CTU/26653 = 9,81; примечание 51909 = 10. |
| 3 | Переписать общий вывод 0,8/0,5/0,5/1,0 с ADR/scope EN | ИСПРАВЛЕНО | Все части подтверждены заново EN, CTU, 26653, ADR/WKO. |
| 4 | Снять утверждение о дословной кальке ГОСТ 26653 | ИСПРАВЛЕНО | Остались только подтверждаемые совпадение и библиографическая связь; copying помечен NON-VERIFIABLE. |
| 5 | Исправить ADR 7.5.7.5 → 7.5.7.1 | ИСПРАВЛЕНО | ADR 2017 и WKO 2025 открыты заново. |
| 6 | Исправить scope/status ГОСТ 33715/33716 | ИСПРАВЛЕНО | Официальные карточки подтверждают. |
| 7 | Добавить scope российских shock standards | ИСПРАВЛЕНО | Scope сформулирован верно. |
| 8 | Разрешить атрибуцию Table 14/Table 3 и отделить Tables 51908 | ИСПРАВЛЕНО | Все три открытых текста сверены. |
| 9 | Снять неподтверждённый half-sine | ИСПРАВЛЕНО | Корректно NON-VERIFIABLE. |
| 10 | Исправить free-fall и знак «Хрупкое» | ИСПРАВЛЕНО | Table 5/п. 5.5 подтверждают новую формулировку. |
| 11 | Развести MIL Procedures I/II | ИСПРАВЛЕНО | Table IV/VII подтверждают все числа и scopes. |
| 12 | Переписать IEC как selectable severity | ИСПРАВЛЕНО | Table 1/Annex A/Figure B.5 интерпретированы правильно. |
| 13 | Исправить ASTM D880 | ИСПРАВЛЕНО | 10°, prescribed speed, no rail coupling подтверждены. |
| 14 | Дополнить ISTA 3A 910/600 и scope | ИСПРАВЛЕНО | Drop sequences сверены. |
| 15 | D4169 High 0,73→0,70 и 40/15/5 | ИСПРАВЛЕНО | Measured/test rows больше не смешаны. |
| 16 | Отделить D4169 1–200 от D4728 method | ИСПРАВЛЕНО | Формулировка теперь точна. |
| 17 | Исправить ГОСТ 28203 transport applications | ИСПРАВЛЕНО | 10–150/10–500 и отрицание 10–55 подтверждены. |
| 18 | Исправить M23 против M33/M34/M47 | ИСПРАВЛЕНО | Table Б.1 совпадает с новой формулировкой. |
| 19 | Переписать общий vibration summary | ИСПРАВЛЕНО | 0,304; 0,46–0,53; 0,40/0,54/0,70; 1,04; 2,24/4,43 и scopes отражены. |
| 20 | Вынести Air-Ride из ISTA 3E | ИСПРАВЛЕНО | Самостоятельный раздел 4 и правильные Procedures 2C/3H. |
| 21 | Исправить размеры Table 514.6C-IV на 22/32/40 | ИСПРАВЛЕНО | Все три столбца пересчитаны по PDF. |
| 22 | Типизировать источники и заменить неработающие URL | ЧАСТИЧНО | Все 34 текущих URL открываются и CVG не назван official. Но Air-Ride PDF назван `official card`; историческое «ANSI 403» уже неверно, а число закрытых старых URL изменилось с 7 до 6. |

Итог по исправлениям: **20/22 внесены корректно, 2/22 — частично; ни одно из 22 не осталось полностью невнесённым.** Новые проблемы перечислены ниже и не принимались на веру из v1.

## Оставшиеся ошибки и необходимые правки

1. В `02-shock.md:20–29`, `README.md:31`, `04-summary.md:11` добавить примечание Table 14/Table 3: изделия с нормированным в стандартах/ТУ креплением к кузову не подвергают 75/50/20 g.
2. Дополнить mass groups 50–75 и 75–200 кг уровнями 15 g и 10 g с 0,40/2,0/20 и 2,00/8,8/88 тыс. ударов для Л/С/Ж. Сейчас таблица визуально обещает полноту, но пропускает четыре строки.
3. В `02-shock.md:13–16` либо привести все road branches Л/С/Ж, либо явно подписать, что это только сокращённые примеры плохих дорог. Для С нельзя объединять `50–250 км` и `3–4 перегрузки` как единственное определение.
4. Убрать `EBP` из заголовка `IRU/EBP` или добавить идентифицируемое издание и URL.
5. Переименовать README/`05-psd-profiles.md` из «полных профилей» в «проверенные полные и частичные профили»: MIL composites, D4169 Low/High и ISO Annex A приведены не полностью.
6. В `02-shock.md:61` уточнить: doubled height/Δv относится к последнему (шестому) impact последней manual-handling sequence, а не к любому последнему воздействию Schedule A.
7. Обновить `sources.md:25` и `04-summary.md:42`: ANSI preview теперь открывается; свежий счёт — шесть закрытых старых URL и два redirect/anti-bot/login. Исторический статус v1 можно оставить только с датой.
8. Назвать ISTA Air-Ride `official PDF`, не `official card`; для отрицательного вывода по ТР ТС либо дать открытый searchable full text, либо смягчить формулировку до scope карточки.

## Итоговая оценка по формуле v1

- Точность фактов: **90,0 %** = `(54 + 9×0,5) / 65`; 7 НЕПРОВЕРЯЕМО вне знаменателя.
- Доля URL со статусом OK: **100 %** = `34/34`.
- Логика выводов: **85 %**.

Строго по формуле v1:

`0,50×90,0 + 0,30×100 + 0,20×85 = 45 + 30 + 17 = 92 %`.

**ИТОГОВАЯ ОЦЕНКА: 92 %.** Это аудиторская оценка качества и воспроизводимости исследования, не статистическая вероятность.

Сравнение с v1: **58 % → 92 %**, улучшение на **34 процентных пункта**. Основной прирост дали восстановленная ссылочная база (17/34 → 34/34), корректное разделение scopes MIL/IEC/ГОСТ и исправление D4169/PSD. До 100 % не позволяют подняться неполная российская ударная таблица и её важное исключение для закреплённых изделий, несколько непроверяемых закрытых положений и оставшиеся мета-неточности.

## Итерация 3: финальная оценка

Дата проверки изменений: 2026-07-19. Повторно прочитаны все места, затронутые восемью рекомендациями выше. Числовые и нормативные изменения заново сверены с открытыми текстами ГОСТ 23216-78, ГОСТ Р 51909-2002 и ASTM D4169-16; статус ANSI, ISTA и карточки ЕЭК проверен повторным веб-открытием. Удалённые утверждения не переименовываются в «ПОДТВЕРЖДЕНО», а исключаются из актуального инвентаря фактов.

### Проверка восьми правок

| № | Правка | Вердикт итерации 3 | Обоснование и влияние на факты v2 |
|---:|---|---|---|
| 1 | Исключение 75/50/20 g при нормированном креплении к кузову | **КОРРЕКТНО** | Оговорка добавлена в `02-shock.md:36`, `README.md:31` и `04-summary.md:11`. Примечание 1 [Table 14 ГОСТ 23216-78](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) и [Table 3 ГОСТ Р 51909-2002](https://meganorm.ru/Data1/10/10374/index.htm) подтверждает её буквально. Кластеры № 5 и 24 теперь ПОДТВЕРЖДЕНО. |
| 2 | Добавить 15 g и 10 g для групп свыше 50–75 и свыше 75–200 кг | **КОРРЕКТНО** | В `02-shock.md:28–33` добавлены четыре отсутствовавшие строки: 15 g / 5–20 мс / 0,40–2,0–20 тыс. и 10 g / 5–20 мс / 2,00–8,8–88 тыс. для обеих групп. Все числа совпадают с [Table 3](https://meganorm.ru/Data1/10/10374/index.htm), а строка 36 сохраняет требование последовательного воздействия всех уровней. Кластеры № 25 и 26 теперь ПОДТВЕРЖДЕНО. |
| 3 | Явно ограничить определения Л/С/Ж сокращёнными дорожными примерами | **ЧАСТИЧНО** | Заголовок и вводная оговорка в `02-shock.md:13–15` корректно снимают претензию на полноту; асфальтированные и смешанные ветви теперь упомянуты. Однако `02-shock.md:18` оставляет «до 3–4 перегрузок». В Table 1 [ГОСТ 23216-78](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf) для смешанной ветви С установлено **от 3 до 4** перегрузок, тогда как для автомобильной ветви — общее число не более четырёх. Следует написать: «для смешанной перевозки — от 3 до 4 перегрузок». Кластер № 21 остаётся ЧАСТИЧНО. Это сохранившаяся, а не новая числовая ошибка. |
| 4 | Удалить неподкреплённый EBP | **КОРРЕКТНО** | Заголовок таблицы `01-load-restraint.md:7` теперь содержит только IRU, а раздел `01-load-restraint.md:32–35` идентифицирует конкретное руководство и URL. Кластер № 13 удалён из актуального инвентаря, поскольку утверждения об EBP больше нет. |
| 5 | Переименовать «полные PSD-профили» | **КОРРЕКТНО** | README, `03-vibration.md:16` и заголовок `05-psd-profiles.md:1` теперь говорят о «проверенных полных и частичных» профилях; это согласовано с предупреждениями о частичных MIL/D4169/ISO таблицах. Опровергнутый кластер № 70 удалён; кластер № 1 становится ПОДТВЕРЖДЕНО. |
| 6 | Ограничить doubled impact последней manual-handling sequence | **КОРРЕКТНО** | `02-shock.md:68` теперь точно воспроизводит Note 1 [ASTM D4169-16](https://wemdr.com/wp-content/uploads/2020/04/ASTM-D4169-2016.pdf): последний, шестой, impact последней manual-handling sequence, не дополнительное падение и не любое последнее воздействие Schedule A. Кластер № 41 теперь ПОДТВЕРЖДЕНО. |
| 7 | Обновить число старых недоступных URL и статус ANSI | **ЧАСТИЧНО** | Исправление внесено в `sources.md:25` и `04-summary.md:42`, но не выдержало повторной проверки доступности. Старый UNECE и пять `docs.cntd.ru` по-прежнему недоступны; точный ANSI preview индексируется с содержимым, однако прямое открытие в этой итерации снова вернуло HTTP 403/cache miss. Поэтому воспроизводимый текущий счёт — **семь**, а не шесть недоступных старых URL. Историческое наблюдение «открывался 2026-07-19» допустимо только с пометой о нестабильной доступности. Кластер № 72 остаётся ОПРОВЕРГНУТО. Добавленный ANSI стал 35-м уникальным текущим URL и получает статус **НЕ OK / нестабильный**. |
| 8 | Исправить тип Air-Ride и смягчить отрицательный вывод по ТР ТС | **КОРРЕКТНО** | `sources.md:40` верно называет материал на домене ISTA `official PDF`; сам [PDF ISTA](https://ista.org/docs/2011-2C3H_AirRideVibration.pdf) подписывает Procedures 2C/3H. `04-summary.md:28` теперь утверждает только scope, подтверждаемый [карточкой ЕЭК](https://eec.eaeunion.org/comission/department/deptexreg/tr/bezopKolesnTrS.php), и прямо признаёт, что карточка не доказывает отсутствие нормы во всём регламенте. Кластер № 71 теперь ПОДТВЕРЖДЕНО; прежний кластер № 69 удалён как отсутствующее отрицательное утверждение. |

Итог проверки правок: **6/8 корректны полностью, 2/8 — частично**. Новых нормативных или числовых ошибок правки не внесли; осталась неточность `до 3–4`, а добавление нестабильного ANSI URL создало новую проблему воспроизводимости. В таблице 22 исправлений v1 пункт № 1 теперь можно считать исправленным полностью, но № 22 остаётся ЧАСТИЧНО из-за ANSI; общий итог становится **21/22 полностью, 1/22 частично**.

### Пересмотренные вердикты и точность фактов

Из 72 кластеров v2 удалены три отсутствующих теперь утверждения: № 13 (EBP), № 69 (категоричное отрицание по ТР ТС) и № 70 («все PSD полные»). Переходы: № 1, 5, 24, 25, 26, 41 и 71 — из ЧАСТИЧНО в ПОДТВЕРЖДЕНО; № 21 остаётся ЧАСТИЧНО; № 72 остаётся ОПРОВЕРГНУТО с обновлённым доказательством.

Актуальный итог: **69 кластеров** — 61 ПОДТВЕРЖДЕНО, 1 ЧАСТИЧНО, 1 ОПРОВЕРГНУТО, 6 НЕПРОВЕРЯЕМО.

Точность проверяемых фактов:

`(61×1 + 1×0,5 + 1×0) / (69−6) = 61,5/63 = 97,619… %`.

Итого для формулы: **97,6 %**.

### URL и логика выводов

После добавления ANSI в `sources.md` в текущей редакции **35 уникальных URL**. Прежние 34 сохраняют статусы OK из основной проверки; новый ANSI URL не является воспроизводимо доступным при прямом открытии. Поэтому доля URL со статусом OK: **34/35 = 97,143… %**.

Логика выводов повышается с 85 до **98 %**: 20/20 за разделение физических величин, 24/25 за scope и исключения, 40/40 за поддержку итоговых выводов, 14/15 за внутреннюю согласованность и воспроизводимость. Единственные вычеты — неточное `до 3–4` в категории С и категоричный текущий счёт старых URL при нестабильном ANSI.

### Финальный пересчёт

Расчёт выполнен по неокруглённым компонентам:

`0,50×(61,5/63×100) + 0,30×(34/35×100) + 0,20×98 = 97,552… %`.

**ИТОГОВАЯ ОЦЕНКА ИТЕРАЦИИ 3: 97,6 %.**

Сравнение: **v1 58 % → v2 92 % → итерация 3 97,6 %**. Прирост относительно v2 — **5,6 процентного пункта**, относительно v1 — **39,6 процентного пункта**. Для устранения последних двух проверяемых дефектов достаточно исправить `до 3–4` на точную смешанную ветвь `от 3 до 4` и удалить ANSI preview из активного списка либо явно пометить его как нестабильный/HTTP 403, не включая в OK.

## Итерация 4: закрытие

Обе последние правки проверены и **подтверждены**.

- **Кластер № 21: ПОДТВЕРЖДЕНО.** `02-shock.md:18` теперь корректно разделяет ветви категории С: для смешанной перевозки — от 3 до 4 перегрузок, для автомобильной — общее число не более четырёх. Это совпадает с Table 1 [ГОСТ 23216-78](https://files.stroyinf.ru/Data2/1/4294830/4294830817.pdf); оговорка о сокращённом характере примеров сохранена, новых ошибок рядом не внесено.
- **Кластер № 72: ПОДТВЕРЖДЕНО.** ANSI preview удалён из `sources.md`, поэтому активный список вернулся к 34 уникальным URL. `04-summary.md:42` теперь корректно фиксирует семь недоступных старых URL и отдельно сообщает, что ANSI однажды открывался, но остаётся нестабильным (повторное прямое открытие снова не дало доступного PDF). Счёт следует категориям v1: старый UNECE, ANSI и пять `docs.cntd.ru` — семь закрытых; MariTerm и FNAL — два redirect/verification/login. Anti-bot-страница imorules остаётся в прежней группе живых, но не подтверждающих адресов, а не добавляется к закрытым.

Пересмотр итогов итерации 3: **69 кластеров** — 63 ПОДТВЕРЖДЕНО, 0 ЧАСТИЧНО, 0 ОПРОВЕРГНУТО, 6 НЕПРОВЕРЯЕМО. Точность проверяемых фактов:

`63 / (69−6) = 63/63 = 100 %`.

Активные URL: **34/34 OK = 100 %**. Логика выводов после устранения двух последних дефектов: **100 %**.

Финальный расчёт по формуле v1:

`0,50×100 + 0,30×100 + 0,20×100 = 100 %`.

**ИТОГОВАЯ ОЦЕНКА ИТЕРАЦИИ 4: 100 %.** Сравнение: **v1 58 % → v2 92 % → итерация 3 97,6 % → итерация 4 100 %**. Все 22 исправления v1 и все 8 последующих правок закрыты полностью. Оценка 100 % означает отсутствие ошибок среди проверяемых утверждений по заданной формуле; шесть честно помеченных НЕПРОВЕРЯЕМО по-прежнему исключены из знаменателя и не считаются подтверждёнными.
