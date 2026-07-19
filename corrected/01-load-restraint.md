# A. Крепление груза — коэффициенты ускорений (доли g)

EN 12195-1, CTU Code и ГОСТ 26653 содержат дорожные расчётные коэффициенты **0,8 вперёд, 0,5 назад, 0,5 поперечно и `cz=1,0` минимум вниз**. ADR 7.5.7.1 для опасных грузов признаёт крепление по EN 12195-1 достаточным. Области применения документов различаются; EN 12195-1:2010 не охватывает ТС полной массой ≤3,5 т. Ускорение выражается как `a = c · g`, где `c` — коэффициент ускорения, `g = 9,81 м/с²`.

## Сводная таблица

| Направление | Значение | EN 12195-1:2010 | CTU Code | IRU | ГОСТ 26653-2015 |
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
- [Сравнение редакций 2003 vs 2010 — индексированная копия презентации](https://doczz.net/doc/2608457/en-12195-1-2010)

### CTU Code (IMO/ILO/UNECE, 2014), глава 5
*«accelerations are expressed as a product of gravitational acceleration (g) and a specific acceleration coefficient (c) e.g. a = 0.8 g»*. Road: forward **0.8** / rearward **0.5** / transverse **0.5** / vertical min **1.0**.

- [Текст CTU Code, глава 5 (UNECE)](https://wiki.unece.org/spaces/TransportSustainableCTUCode/pages/23101848/Chapter%2B5.%2BGeneral%2Btransport%2Bconditions)

### IRU International Guidelines on Safe Load Securing
Руководство IRU применяет EN 12195-1:2010 и не является самостоятельной обязательной нормой. Расчётный пример: *«cx,y = 0.5 sideways, 0.8 forward and 0.5 towards the rear… cz = 1.0… fs = 1.25 forward and 1.1 sideways and towards the rear»*.

- [PDF (8th ed.)](https://www.iru.org/sites/default/files/2016-01/en-safe-load-securing-8th.pdf)

### ГОСТ 26653-2015 «Подготовка генеральных грузов к транспортированию. Общие требования»
Таблица А.1 (автомобильный транспорт): вперёд **0,8 g**, назад **0,5 g**, вбок **0,5 g**, вертикаль ≥ **1,0 g**. Формула (п. 6): *«Fг = 0,8 · Q · g, где 0,8 — коэффициент горизонтальной динамичности; g = 9,81 м/с²»*. ГОСТ 26653 ссылается на CTU Code в библиографии и использует совпадающий набор коэффициентов; дословное происхождение текста по открытому источнику не установлено — **NON-VERIFIABLE**.

- [ГОСТ 26653-2015 (PDF)](https://gktgs.ru/assets/files/gost/gost-26653-2015-podgotovka-generalnyh-gruzov-k-transportirovaniyu-obshchie-trebovaniya.pdf)
- [Карточка Росстандарта](https://protect.gost.ru/gost/details/33fa95cc-d63b-4ccb-b53c-3abec237a447)

### ADR / ДОПОГ 7.5.7 (опасные грузы)
Собственных числовых значений не задаёт. В ADR ссылка на EN 12195-1:2010 находится в **7.5.7.1**; 7.5.7.5 относится к открыванию упаковок членами экипажа. Это подтверждается как открытым текстом ADR 2017, так и руководством по действующей редакции ADR 2025.

- [ADR 7.5.7 (ред. 2017)](https://adrbook.com/en/2017/ADR/7.5.7) · [Руководство WKO по ADR 2025](https://www.wko.at/oe/handel/energiehandel/leitfaden-gefahrguttransport.pdf)

## Замечание
ГОСТ 33715-2015 относится к эксплуатации грузозахватных приспособлений кранов (и заменён ГОСТ 33715-2025); ГОСТ 33716-2015 — к коробкам и пачкам. Ни один не задаёт коэффициенты расчёта крепления груза в автомобиле. Российский профильный стандарт — **ГОСТ 26653-2015**.
