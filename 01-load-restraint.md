# A. Крепление груза — коэффициенты ускорений (доли g)

Все первоисточники сходятся на едином наборе для автодороги: **вперёд 0,8 g · назад 0,5 g · вбок 0,5 g · вертикально вниз (min) 1,0 g**. Ускорение выражается как `a = c · g`, где `c` — коэффициент ускорения, `g = 9,81 м/с²`.

## Сводная таблица

| Направление | Значение | EN 12195-1:2010 | CTU Code | IRU/EBP | ГОСТ 26653-2015 |
|---|---|---|---|---|---|
| Продольно **вперёд** (торможение) | **0,8 g** | ✓ | ✓ | ✓ | ✓ |
| Продольно **назад** (разгон) | **0,5 g** | ✓ | ✓ | ✓ | ✓ |
| **Поперечно** (поворот), скольжение | **0,5 g** | ✓ | ✓ | ✓ | ✓ |
| Поперечно, опрокидывание | **0,5/0,6 g** | ✓ | — | — | — |
| **Вертикально вниз** (min) | **1,0 g** | ✓ | ✓ | ✓ | ✓ |

## Источники

### EN 12195-1:2010 — «Load restraining on road vehicles — Calculation of securing forces»
Table 2: *forward 0,8; rearward 0,5; sliding 0,5; tilting 0,5/0,6; vertically down 1,0*.
Определение: *«acceleration coefficient — coefficient which when multiplied by the acceleration due to gravity g gives the acceleration a = c × g of the load»*.

Базовые коэффициенты 0,8/0,5/0,5 **не менялись** с редакции 2003 (менялись факторы наклона, трения и безопасности: введены fS = 1,1 и 1,25, fμ = 0,75).

- [Текст стандарта (SIST-перепечатка, PDF)](https://cdn.standards.iteh.ai/samples/32961/4592590bcf194f1a8ffa917a5db7d258/SIST-EN-12195-1-2011.pdf)
- [Подтверждение значений — sicurezzadelcarico.it](https://sicurezzadelcarico.it/index.php/en/laws-regulations/technical-standards/en-12195-1/)
- [Сравнение редакций 2003 vs 2010 — MariTerm (PDF)](http://en.mariterm.se/wp-content/uploads/2016/08/paper201209.pdf)

### CTU Code (IMO/ILO/UNECE, 2014), глава 5
*«accelerations are expressed as a product of gravitational acceleration (g) and a specific acceleration coefficient (c) e.g. a = 0.8 g»*. Road: forward **0.8** / rearward **0.5** / transverse **0.5** / vertical min **1.0**.

- [Текст CTU Code (UNECE, PDF)](https://www.unece.org/fileadmin/DAM/trans/doc/2014/wp24/CTU_Code_January_2014.pdf)
- [Quick Lashing Guide (imorules)](https://www.imorules.com/GUID-BF41A810-6C00-463E-AFD0-FBB4C03B506E.html)

### IRU International Guidelines on Safe Load Securing
Метод идентичен EN 12195-1:2010. Расчётный пример: *«cx,y = 0.5 sideways, 0.8 forward and 0.5 towards the rear… cz = 1.0… fs = 1.25 forward and 1.1 sideways and towards the rear»*.

- [PDF (8th ed.)](https://www.iru.org/sites/default/files/2016-01/en-safe-load-securing-8th.pdf)

### ГОСТ 26653-2015 «Подготовка генеральных грузов к транспортированию. Общие требования»
Таблица А.1 (автомобильный транспорт): вперёд **0,8 g**, назад **0,5 g**, вбок **0,5 g**, вертикаль ≥ **1,0 g**. Формула (п. 6): *«Fг = 0,8 · Q · g, где 0,8 — коэффициент горизонтальной динамичности; g = 9,81 м/с²»*. Это прямая калька CTU Code (Annex 7).

- [ГОСТ 26653-2015 (PDF)](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf)
- [Карточка Росстандарта](https://protect.gost.ru/gost/details/33fa95cc-d63b-4ccb-b53c-3abec237a447)

### ADR / ДОПОГ 7.5.7 (опасные грузы)
Собственных числовых значений не задаёт. Пункт 7.5.7.5: крепление считается достаточным, если выполнено **по EN 12195-1:2010** → те же 0,8 / 0,5 / 0,5 / 1,0.

- [ADR 7.5.7](https://adrbook.com/en/2017/ADR/7.5.7)

## Замечание
Указанные в исходном запросе **ГОСТ 33715/33716 к креплению груза отношения не имеют** (это стандарты по грузоподъёмным кранам). Российский профильный стандарт — **ГОСТ 26653-2015**.
