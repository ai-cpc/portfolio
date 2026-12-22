# 17 · AGALAROVREST | International Restaurant Performance & Revenue Growth

[← Все кейсы](../README.md) · **Кейс 17 / 18**

**Кратко:** Международная ресторанная стратегия: пилотные бюджеты, RevPASH, CRM/POS.

**Forte Bello · Beerbaşa Parliament · BeerVillage by Beerbaşa · Shore House Baku / Sea Breeze**

Москва · Баку · Nardaran · Buzovna / Mardakan

**Автор:** Даниил Смирнов | 09.09.2026  
**Формат:** самостоятельная стратегия в рамках тестового задания. Проектирование, не подтверждённое внедрение.

> Оптимизация не рекламного кабинета, а экономики ресторана: свободная посадочная ёмкость → реальные гости → оплаченный чек → выручка → contribution.

## 01 · Executive summary

Четыре ресторанные концепции требуют четырёх разных моделей оптимизации. Единый CPL не отражает ни дневную загрузку, ни размер компании, ни ценность поездки за город, ни премиальный чек.

| Бренд | Задача | Primary KPI |
|---|---|---|
| Forte Bello | Дополнительный поток гостей | Incremental covers, CPGuest, RevPASH |
| Beerbaşa Parliament | Посадка 12:00–16:00 | Daypart covers, occupancy, RevPASH |
| BeerVillage | Destination demand | Arrived groups, CPGuest, party size |
| Shore House | Рост среднего чека | Average/median check, revenue per table, ROAS |

## 02 · Международный медиабюджет

| Объект | Месячный сценарий | Base |
|---|---:|---:|
| Forte Bello, 2 подтверждённые точки | 350–450 тыс. RUB | — |
| Forte Bello, 3 точки условно | 500–700 тыс. RUB | 600 тыс. RUB |
| Parliament | 4–7 тыс. AZN | 5 тыс. AZN |
| BeerVillage | 7–10 тыс. AZN | 8 тыс. AZN |
| Shore House | 5–8 тыс. AZN | 6 тыс. AZN |
| **Баку, суммарно** | **16–25 тыс. AZN** | **19 тыс. AZN** |

Сумма по Баку — дополнительный арифметический свод исходных диапазонов. RUB и AZN не складываются. Бюджет третьей точки Forte Bello не добавляется к пилоту двух точек. Все значения сценарные.

## 03 · Forte Bello — Multi-location Restaurant Growth

В исходном исследовании на 09.09.2026 указаны две подтверждённые точки: Vegas City и Vegas Kuntsevo, при трёх в brief. Третья BLOCKED до подтверждения. Vegas City — 250 посадочных мест, четыре уровня; средний чек концепции около 2 000 ₽.

| Аудитория | Occasion | Продукт |
|---|---|---|
| High-intent nearby | Где поесть сейчас | Итальянская кухня, маршрут, бронь |
| Посетители ТРК | Шопинг, кино, мероприятия | Удобный визит по пути |
| Семьи | Выходной | Детская программа, семейный ужин |
| Локальные жители и сотрудники | Обед, вечер | Daypart-specific предложение |
| Возвратная аудитория | Повторный визит | Актуальные события |

Архитектура: Яндекс Директ Search отдельно по филиалам, брендовая и категорийная семантика, geo-intent; Яндекс Бизнес и Карты с отдельными карточками, меню, фото и отзывами; РСЯ и ретаргетинг по конкретным гипотезам. Геокольца 0,5–2 / 2–5 / 5–8 км, отдельные зоны ТРК и транспортные сценарии.

| Метрика | Сценарий |
|---|---:|
| CPC | 70–135 ₽ |
| CPBooking | 700–4 100 ₽ |
| CPGuest | 350–3 100 ₽ |

Масштабирование по свободной ёмкости и RevPASH, не по CTR. Не смешивать экономику филиалов.

## 04 · Beerbaşa Parliament — Daypart Revenue Management

В исходнике: 8A Parliament Ave, открытие в 12:00, терраса, азербайджанская и европейская кухня. Вечернее позиционирование требует отдельного дневного продукта.

**Beerbaşa Lunch:** сценарий 12:00–16:00, понятное меню и предсказуемая подача. Цена и SLA только после согласования кухни.

| Сегмент | География / мотив |
|---|---|
| Офисы | 1–2 км, ограниченное время обеда |
| Деловые встречи | Бронь и групповое меню |
| Туристы / отели | Терраса, локальная кухня, маршрут |
| Местные жители | 2–4 км, повторяемый weekday occasion |

Google Search + location assets / Maps, расписание примерно 10:30–15:30; Meta Reels/Stories 9:16 с тремя углами — business lunch, terrace/local cuisine, small-group lunch; Tripadvisor profile hygiene и Restaurant Ads после проверки доступности. Исходный репутационный срез: 3,6/5 и 72 отзыва, не актуализирован.

| Метрика | Сценарий |
|---|---:|
| CPC | 0,55–1,20 AZN |
| CPBooking | 7–48 AZN |
| Pilot CPBooking | 15–35 AZN |
| CPGuest | 4,5–46 AZN |

Primary KPI: дополнительные пришедшие гости 12:00–16:00 и Daypart RevPASH.

## 05 · BeerVillage by Beerbaşa — Destination Marketing

Buzovna–Mardakan highway. Национальная кухня, приватные кабинеты, две террасы, детская комната. Поездка становится частью продукта, а не барьером, компенсируемым скидкой.

| Сегмент | Destination trigger |
|---|---|
| Семьи | Несколько часов вне города |
| Друзья | Длинная групповая встреча |
| Праздники | Приватные кабинеты |
| Buzovna / Mardakan | Local repeat |
| Баку | Weekend destination |

Три геослоя: 0–7 км local catchment; северный коридор и пригороды; Баку с отдельным Thu–Sun прогревом. Meta discovery: город → дорога → прибытие → атмосфера → маршрут/бронь. Google Search/Maps — family restaurant, kids room, terrace, private room, Mardakan/Buzovna. Tripadvisor — карточка и review flywheel до PPC. Sunday Lotto — событийная гипотеза из исходного исследования.

CPBooking 7–60 AZN, pilot 18–45 AZN; CPGuest 2–33 AZN, planning corridor 7–25 AZN. Масштабировать по arrived groups и route-to-arrival, не по кликам маршрута. Трансфер не обещать без подтверждения.

## 06 · Shore House Baku — Premium Dining & Check Growth

Sea Breeze Resort, Nardaran. Исходный средний чек 100 AZN, режим 24/7. High-value категории: икра, морепродукты, рыбное ассорти, пловы, садж, тандыр, целый ягнёнок. Цель — revenue/contribution per reservation, не минимальный CPL.

| Occasion | Измерение |
|---|---|
| Residents / hotel guests | Average check, repeat, SKU attach |
| Couples / celebrations | Revenue per booking, premium attach |
| Families / groups | Party size, table revenue |
| Business / private meeting | Booking value, revenue/table |
| Late dining | Daypart check, RevPASH |

Google Search/Maps — Sea Breeze, Nardaran, ресторан у моря, dinner near me; Meta — sea-view, celebrations, group feast, premium seafood; Tripadvisor — туристический слой. Исходник отмечает риск качества сервиса по отзывам августа 2026: не масштабировать спрос без операционного контроля.

CPC 0,8–1,6 AZN; CPBooking 45–120 AZN. Гипотеза +10–15% среднего/медианного чека против сопоставимого контроля. ROMI BLOCKED до contribution margin / COGS.

## 07 · Media architecture & compliance

| Платформа | Роль |
|---|---|
| Яндекс Директ | Search, geo-intent, РСЯ, ретаргетинг |
| Яндекс Бизнес / Карты | Branch-level local discovery |
| Google Ads | Search, location assets, Maps |
| Meta Ads | Discovery, Reels, Stories, occasion-led creative |
| Tripadvisor | Reputation hygiene, туристический PPC при доступности |
| CRM / POS | Подтверждение визита и оплаченного чека |

В документе от 09.09.2026 зафиксирован отдельный policy gate для алкогольной рекламы в Азербайджане и ожидаемое изменение Google policy 30.09.2026. Это историческое состояние, не актуальная правовая проверка. Перед запуском обязательна повторная проверка; food/restaurant/occasion-led creative не освобождает от соблюдения правил.

## 08 · Funnel economics & sensitivity

| Метрика | Формула |
|---|---|
| Clicks | Spend / CPC |
| Qualified actions | Clicks × action CVR |
| Confirmed bookings | Actions × booking CVR |
| Arrived guests | Bookings × show rate × party size |
| CPBooking | Spend / confirmed bookings |
| CPGuest | Spend / attributed arrived guests |
| ROAS | Attributed revenue / spend |
| RevPASH | Revenue / available seat-hours |
| ROMI | (Incremental contribution − marketing cost) / marketing cost |

Low/base/upside калибруются по Keyword Planner, Яндекс forecast, CRM, POS и hourly occupancy. Не считать диапазоны рыночными benchmark. Первые 7–14 дней — проверка коэффициентов.

## 09 · Сквозная аналитика: Ad → Booking → Guest → POS

```mermaid
flowchart LR
 A[Ad click / UTM / Click ID] --> B[Lead / booking ID]
 B --> C[Confirmed reservation]
 C --> D[Hostess: arrived or no-show]
 D --> E[POS: check ID / items / revenue]
 E --> F[Warehouse / BI / QA]
 F --> G[Offline conversion feedback]
```

| Слой | Контракт данных |
|---|---|
| Acquisition | UTM, yclid, gclid, platform click ID, ClientID |
| Booking | lead_id, booking_id, source, status, expected party size |
| Visit | arrived/no-show, actual party size, table, time |
| POS | check_id, revenue, discount, items/categories |
| BI | campaign → booking → visit → check, currency, timezone, dedupe |
| Feedback | arrived/purchase/revenue при поддержке платформы |

Яндекс Метрика: ClientID/Yclid/PurchaseID, offline conversions и revenue. Google local actions — вспомогательные сигналы; Store Visits не гарантируются для Азербайджана. Meta Conversions API / offline feed — при наличии разрешений и поддерживаемого стека. iiko / R-Keeper — возможные системы для проверки, не подтверждённые интеграции.

## 10 · Data quality & revenue governance

Отдельно измерять attribution coverage, unmatched checks, no-show, дубли, возвраты. Не считать заявку бронью, бронь визитом, маршрут фактом прихода. RUB/AZN раздельно, daypart по локальному времени. Сравнение одинаковых weekdays и dayparts. Holdout или staggered rollout при достаточных данных. ROMI только по инкрементальной марже.

## 11 · Экспериментальная матрица

| Объект | Эксперимент | Критерий |
|---|---|---|
| Forte Bello | Branch × daypart × occasion / geo rings | CPGuest, RevPASH |
| Parliament | Lunch A/B, office vs tourist | Incremental lunch covers |
| BeerVillage | Local vs destination, Thu–Sun vs weekday | Arrived groups |
| Shore House | Premium occasion vs generic, matched daypart | Check/revenue lift |

## 12 · 30-day launch roadmap

| Период | Работа | Exit criteria |
|---|---|---|
| D0–3 | Точки, capacity, CRM/POS, меню, policy, baseline 6–8 недель | Нет критических UNKNOWN |
| D4–7 | Naming, geo, creative, tracking, POS join | End-to-end conversion tests |
| Week 2 | Ограниченный пилот | Достаточно сигналов для первого review |
| Week 3 | Search terms, geo, daypart, show rate, unmatched checks | Закрыты очевидные waste/measurement defects |
| Week 4 | Scale / hold / kill по гипотезам | Решение по CPGuest/RevPASH/check lift |

## 13 · Data readiness

Запросить активные точки и вместимость; hourly covers/occupancy/revenue; средний и медианный чек, party size, table turns, no-show, walk-in; CRM/POS API/export; исторические рекламные расходы; contribution margin; меню и операционные ограничения; доступы к GBP, Tripadvisor, Meta; актуальные policy и юридические ограничения.

## 14 · Источники и границы

Основа: авторский документ AGALAROVREST_Performance_Strategy_TOP_2026-09-09.docx, 11 страниц, разделы 1–10. В нём перечислены официальный сайт AGALAROVREST, Beerbaşa, Tripadvisor, Google Ads Help/Policies, Яндекс Direct/Business/Metrica Help. Точные URL в исходнике отсутствуют; не подменяем их выдуманными ссылками. Публичные сведения относятся к исследованию 09.09.2026, повторно не проверялись. Оригинальный DOCX не публикуется без отдельного разрешения. Все бюджеты, прогнозы и lift — планирование, не фактические результаты; трудоустройство и внедрение не заявляются.

**Компетенции:** HoReCa, Hospitality, Multi-location PPC, Local Search, Destination Marketing, Revenue Management, CRM/POS, Offline Conversions, Attribution Engineering, Incrementality, Unit Economics.

[Назад в портфолио](../)

[Вернуться к портфолио](../README.md)
