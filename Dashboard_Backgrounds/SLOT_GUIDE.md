# دليل وضع العناصر فوق الخلفيات

## إعداد الصفحة (مرة واحدة لكل صفحة)

1. **Format page** ثم **Page size** = `16:9` (1280 x 720). الخلفيات مرسومة على القياس ده.
2. **Format page** ثم **Canvas background** ثم **Image** ثم Browse واختار صورة الصفحة.
3. **Image fit** = `Fit`، و**Transparency** = `0%`.
4. **Wallpaper**: سيبه فاضي عشان الخلفية تبان.
5. P08 بتتفتح بالـ drill-through بس. صفحات الـ Tooltip مقاسها 320 x 200.

## ضبط كل visual

- **Position / Size**: من `Format visual` ثم `General` ثم `Properties`. حط X و Y و Width و Height من الجداول تحت (px على كانفس 1280 x 720).
- **Slicer**: `Style = Dropdown`، و`Slicer header = Off`، لأن الاسم مرسوم في الخلفية جنب المربع.
- **Display units**: `None` (الثيم بيعملها لوحده في الكروت الجديدة).
- **Title**: اقفله (`Off`)، لأن عناوين البانلز مرسومة في الخلفية.
- **Background** و**Border** بتوع الـ visual: `Off`.
- **Card visual** (الـ KPI): اقفل الـ `Category label`، والرقم بس يظهر. حجم الخط 22 لـ 24.
- **Buttons** (Home / التنقل / Bookmarks): خلّي الـ Fill شفاف (Transparency 100%) وحط عليه الـ Action.
- طبّق ملف الـ theme من `View` ثم `Themes` ثم `Browse for themes`.
- الـ visuals المطلوبة Custom من AppSource (حسب الـ brief): V05 dumbbell و V15 radar و V16 word cloud و V20 Sankey و N11 box and whisker.

## مواقع العناصر لكل صفحة

### P00  Home

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Page navigation button (transparent) | Executive Summary | 470 | 166 | 340 | 46 |
| Page navigation button (transparent) | Network Overview | 32 | 260 | 228 | 56 |
| Page navigation button (transparent) | Country Summary | 32 | 326 | 228 | 56 |
| Page navigation button (transparent) | Airport & Route Explorer | 32 | 392 | 228 | 56 |
| Page navigation button (transparent) | Aircraft & Equipment | 32 | 458 | 228 | 56 |
| Page navigation button (transparent) | Reviews By Date | 279 | 260 | 228 | 56 |
| Page navigation button (transparent) | Reviews Analysis | 279 | 326 | 228 | 56 |
| Page navigation button (transparent) | Traveller & Cabin | 279 | 392 | 228 | 56 |
| Page navigation button (transparent) | Safety Analysis | 526 | 260 | 228 | 56 |
| Page navigation button (transparent) | Safety Deep Dive | 526 | 326 | 228 | 56 |
| Page navigation button (transparent) | Risk vs Reputation | 526 | 392 | 228 | 56 |
| Page navigation button (transparent) | Airline Scorecard | 773 | 260 | 228 | 56 |
| Page navigation button (transparent) | Airline Lifecycle | 773 | 326 | 228 | 56 |
| Page navigation button (transparent) | Data Quality & Log | 1020 | 260 | 228 | 56 |
| KPI card (تحت الزرار) | All | 410 | 584 | 136 | 46 |
| Bookmark button (فوق الكارت) | All | 402 | 552 | 152 | 86 |
| KPI card (تحت الزرار) | Active | 572 | 584 | 136 | 46 |
| Bookmark button (فوق الكارت) | Active | 564 | 552 | 152 | 86 |
| KPI card (تحت الزرار) | Defunct | 734 | 584 | 136 | 46 |
| Bookmark button (فوق الكارت) | Defunct | 726 | 552 | 152 | 86 |

### P01  Executive Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Status | 145 | 82 | 158 | 26 |
| Slicer | Country | 378 | 82 | 158 | 26 |
| Slicer | Review year | 634 | 82 | 158 | 26 |
| KPI card | Airlines | 36 | 148 | 173 | 32 |
| KPI card | Active | 243 | 148 | 173 | 32 |
| KPI card | Defunct | 450 | 148 | 173 | 32 |
| KPI card | Total routes | 657 | 148 | 173 | 32 |
| KPI card | Airports served | 864 | 148 | 173 | 32 |
| KPI card | International % | 1071 | 148 | 173 | 32 |
| KPI card | Total reviews | 36 | 218 | 173 | 32 |
| KPI card | Matched reviews | 243 | 218 | 173 | 32 |
| KPI card | Avg rating | 450 | 218 | 173 | 32 |
| KPI card | Recommend % | 657 | 218 | 173 | 32 |
| KPI card | Accidents | 864 | 218 | 173 | 32 |
| KPI card | Fatalities | 1071 | 218 | 173 | 32 |
| Visual | V04  Reviews and rating by year | 32 | 302 | 469 | 380 |
| Visual | V02  Coverage of the three lenses | 527 | 302 | 348 | 163 |
| Visual | Smart narrative | 527 | 519 | 348 | 163 |
| Visual | V03  Active vs Defunct share per lens | 901 | 302 | 347 | 163 |
| Visual | Active vs Defunct | 901 | 519 | 347 | 163 |

### P02  Reviews By Date Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Start date | 165 | 82 | 158 | 26 |
| Slicer | End date | 402 | 82 | 158 | 26 |
| Slicer | Status | 625 | 82 | 158 | 26 |
| KPI card | Matched reviews | 36 | 148 | 276 | 32 |
| KPI card | Reviews old | 346 | 148 | 276 | 32 |
| KPI card | Reviews new | 656 | 148 | 276 | 32 |
| KPI card | Check | 966 | 148 | 278 | 32 |
| Visual | Top 8 airlines by reviews new · change arrows | 32 | 232 | 656 | 450 |
| Visual | V05  Old vs New dumbbell | 714 | 232 | 534 | 198 |
| Visual | V06  Monthly volume with cutoff line | 714 | 484 | 534 | 198 |

### P03  Network Overview

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Top N | 142 | 82 | 158 | 26 |
| Slicer | Status | 365 | 82 | 158 | 26 |
| Slicer | Airline | 589 | 82 | 158 | 26 |
| KPI card | Routes (Routes sheet) | 36 | 148 | 276 | 32 |
| KPI card | Σ routes_n (Airlines) | 346 | 148 | 276 | 32 |
| KPI card | Reconciliation | 656 | 148 | 276 | 32 |
| KPI card | Avg route length | 966 | 148 | 278 | 32 |
| Visual | V07  Top 10 airlines by routes | 32 | 232 | 450 | 150 |
| Visual | Airline ranking · routes, reach, international share | 32 | 436 | 450 | 246 |
| Visual | V09  Bubble map of home countries | 508 | 232 | 357 | 222 |
| Visual | V08  Routes by distance band | 508 | 508 | 357 | 174 |
| Visual | V10  Decomposition Tree: routes by country › airline | 891 | 232 | 357 | 302 |
| Visual | Distance band share | 891 | 588 | 357 | 94 |

### P04  Country Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Min reviews | 178 | 82 | 158 | 26 |
| Slicer | Status | 401 | 82 | 158 | 26 |
| KPI card | Top market by routes | 36 | 148 | 276 | 32 |
| KPI card | Most international | 346 | 148 | 276 | 32 |
| KPI card | Highest avg rating | 656 | 148 | 276 | 32 |
| KPI card | All countries | 966 | 148 | 278 | 32 |
| Visual | Top 8 home countries by routes · data bars and colour scale | 32 | 232 | 697 | 450 |
| Visual | V11  Routes vs rating by home country | 755 | 232 | 493 | 450 |

### P05  Reviews Analysis

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Cabin class | 175 | 82 | 158 | 26 |
| Slicer | Review year | 431 | 82 | 158 | 26 |
| KPI card | Avg rating | 36 | 148 | 276 | 32 |
| KPI card | Recommend % | 346 | 148 | 276 | 32 |
| KPI card | Before 2020 | 656 | 148 | 276 | 32 |
| KPI card | 2020 onward | 966 | 148 | 278 | 32 |
| Visual | V13  Category scores with real-value n | 32 | 232 | 284 | 198 |
| Visual | V12  Satisfaction bands by cabin class | 32 | 484 | 284 | 198 |
| Visual | V14  Heat matrix: category × cabin class | 342 | 232 | 284 | 198 |
| Visual | By year | 342 | 484 | 284 | 198 |
| Visual | V15  Radar comparison | 652 | 232 | 284 | 198 |
| Visual | V16  Word cloud: dissatisfied vs satisfied | 652 | 484 | 284 | 198 |
| Visual | V17  Key Influencers | 962 | 232 | 286 | 198 |
| Visual | By cabin class | 962 | 484 | 286 | 198 |

### P06  Safety Analysis

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Metric | 145 | 82 | 158 | 26 |
| Slicer | Status | 368 | 82 | 158 | 26 |
| KPI card | Events | 36 | 148 | 276 | 32 |
| KPI card | Fatal events | 346 | 148 | 276 | 32 |
| KPI card | Fatalities | 656 | 148 | 276 | 32 |
| KPI card | Hull losses | 966 | 148 | 278 | 32 |
| Visual | V18  Pareto of fatalities by event type | 32 | 232 | 388 | 198 |
| Visual | By event type | 32 | 484 | 388 | 198 |
| Visual | V19  Events and fatalities per 5-year period | 446 | 232 | 388 | 198 |
| Visual | By 5-year period | 446 | 484 | 388 | 198 |
| Visual | V20  Sankey: event type › fatal › hull loss | 860 | 232 | 388 | 450 |

### P07  Airline Scorecard

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Min reviews | 178 | 82 | 158 | 26 |
| Slicer | Min routes | 426 | 82 | 158 | 26 |
| Slicer | Status | 649 | 82 | 158 | 26 |
| KPI card | Airlines with routes | 36 | 148 | 276 | 32 |
| KPI card | With ≥ 30 reviews | 346 | 148 | 276 | 32 |
| KPI card | In all three lenses | 656 | 148 | 276 | 32 |
| KPI card | Median avg rating | 966 | 148 | 278 | 32 |
| Visual | V22  Scorecard: one row per airline, data bars + sparkline | 32 | 232 | 717 | 450 |
| Visual | V21  Quadrant: rating vs accidents per 1,000 routes | 775 | 232 | 473 | 450 |

### P08  Airline Profile

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Back button | Back to Scorecard | 34 | 82 | 170 | 26 |
| Card | Airline name | 220 | 82 | 300 | 26 |
| KPI card | Status | 36 | 148 | 173 | 32 |
| KPI card | Years active | 243 | 148 | 173 | 32 |
| KPI card | Routes | 450 | 148 | 173 | 32 |
| KPI card | Airports | 657 | 148 | 173 | 32 |
| KPI card | Countries | 864 | 148 | 173 | 32 |
| KPI card | International % | 1071 | 148 | 173 | 32 |
| KPI card | Avg km | 36 | 218 | 173 | 32 |
| KPI card | Reviews | 243 | 218 | 173 | 32 |
| KPI card | Avg rating | 450 | 218 | 173 | 32 |
| KPI card | Recommend % | 657 | 218 | 173 | 32 |
| KPI card | Accidents | 864 | 218 | 173 | 32 |
| KPI card | Fatalities | 1071 | 218 | 173 | 32 |
| Visual | Category scores · real values only | 32 | 302 | 284 | 380 |
| Visual | Rating by year · dash below 5 reviews | 342 | 302 | 284 | 380 |
| Visual | Routes | 652 | 302 | 284 | 380 |
| Visual | Accident list | 962 | 302 | 286 | 380 |

### P09  Airport and Route Explorer

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Airport | 149 | 82 | 158 | 26 |
| Slicer | Out / In | 377 | 82 | 158 | 26 |
| Slicer | Status | 600 | 82 | 158 | 26 |
| KPI card | Airports served | 36 | 148 | 214 | 32 |
| KPI card | Unique city pairs | 284 | 148 | 214 | 32 |
| KPI card | Top airport | 532 | 148 | 214 | 32 |
| KPI card | Top 10 airport share | 780 | 148 | 214 | 32 |
| KPI card | Airlines at airport | 1028 | 148 | 216 | 32 |
| Visual | N01  Top airports by connectivity | 32 | 232 | 388 | 450 |
| Visual | N02  Route DNA: route type mix | 446 | 232 | 388 | 450 |
| Visual | Routes of the selected airport · drill-through to P08 | 860 | 232 | 388 | 450 |

### P10  Aircraft and Equipment

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Aircraft family | 190 | 82 | 158 | 26 |
| Slicer | Status | 413 | 82 | 158 | 26 |
| KPI card | Aircraft types used | 36 | 148 | 380 | 32 |
| KPI card | Fleet coverage % | 450 | 148 | 380 | 32 |
| KPI card | Known aircraft % in accidents | 864 | 148 | 380 | 32 |
| Visual | N03  Top aircraft codes by routes | 32 | 232 | 388 | 450 |
| Visual | Airlines × top 5 aircraft codes | 446 | 232 | 388 | 450 |
| Visual | Accidents by aircraft type | 860 | 232 | 388 | 450 |

### P11  Traveller and Cabin

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Cabin class | 175 | 82 | 126 | 26 |
| Slicer | Traveller type | 409 | 82 | 126 | 26 |
| Slicer | Verified | 609 | 82 | 126 | 26 |
| Slicer | Reviewer country | 865 | 82 | 126 | 26 |
| Slicer | Review year | 1089 | 82 | 126 | 26 |
| KPI card | Premium cabin uplift | 36 | 148 | 276 | 32 |
| KPI card | Unknown traveller type | 346 | 148 | 276 | 32 |
| KPI card | Reviewer countries | 656 | 148 | 276 | 32 |
| KPI card | Avg review words | 966 | 148 | 278 | 32 |
| Visual | N04  Satisfaction by traveller type | 32 | 232 | 284 | 450 |
| Visual | N05  Reviewer geography | 342 | 232 | 284 | 450 |
| Visual | N06  Seasonality by month flown | 652 | 232 | 284 | 450 |
| Visual | N11  Rating distribution by cabin class | 962 | 232 | 286 | 450 |

### P12  Airline Lifecycle

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Founding decade | 208 | 82 | 158 | 26 |
| Slicer | Status | 431 | 82 | 158 | 26 |
| KPI card | Airlines missing start year | 36 | 148 | 276 | 32 |
| KPI card | Avg years active | 346 | 148 | 276 | 32 |
| KPI card | Median lifespan (Defunct) | 656 | 148 | 276 | 32 |
| KPI card | Time axis | 966 | 148 | 278 | 32 |
| Visual | N07  Airlines operating, started and ended | 32 | 232 | 431 | 450 |
| Visual | N08  Survival by founding decade | 489 | 232 | 367 | 450 |
| Visual | N09  Accidents per airline by years active | 882 | 232 | 366 | 450 |

### P13  Safety Deep Dive

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Safety metric | 186 | 82 | 158 | 26 |
| Slicer | Shared events | 455 | 82 | 158 | 26 |
| Slicer | Status | 678 | 82 | 158 | 26 |
| KPI card | Shared events | 36 | 148 | 276 | 32 |
| KPI card | Hull losses without fatalities | 346 | 148 | 276 | 32 |
| KPI card | Max fatalities in one event | 656 | 148 | 276 | 32 |
| KPI card | Avg airline age at event | 966 | 148 | 278 | 32 |
| Visual | N10  Matrix heat map: event type × period | 32 | 232 | 388 | 246 |
| Visual | N15  Event mix: Active vs Defunct | 32 | 532 | 388 | 150 |
| Visual | N16  Airline age at the time of the event | 446 | 232 | 388 | 450 |
| Visual | Decomposition Tree: Fatalities › Status › Event type › Country › Airline | 860 | 232 | 388 | 450 |

### P14  Risk vs Reputation

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Slicer | Reputation weight | 213 | 82 | 158 | 26 |
| Slicer | Safety weight | 479 | 82 | 158 | 26 |
| Slicer | Network weight | 757 | 82 | 158 | 26 |
| Slicer | Min reviews | 1013 | 82 | 158 | 26 |
| KPI card | Airlines scored | 36 | 148 | 276 | 32 |
| KPI card | Top airline | 346 | 148 | 276 | 32 |
| KPI card | Safety score rule | 656 | 148 | 276 | 32 |
| KPI card | Weights in use | 966 | 148 | 278 | 32 |
| Visual | N12  Airline Health Score · weighted components | 32 | 232 | 388 | 450 |
| Visual | N17  Routes vs rating (airlines with both) | 446 | 232 | 388 | 450 |
| Visual | Health score table | 860 | 232 | 388 | 450 |

### P15  Data Quality and Documentation

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button | Home | 1148 | 20 | 108 | 30 |
| Card | Data through | 183 | 82 | 210 | 26 |
| Slicer | Min reviews | 491 | 82 | 130 | 26 |
| Card | Validation Status | 36 | 148 | 256 | 32 |
| Check card | Airlines | 322 | 148 | 82 | 32 |
| Check card | Routes | 428 | 148 | 82 | 32 |
| Check card | Reviews | 534 | 148 | 82 | 32 |
| Check card | Accidents | 640 | 148 | 82 | 32 |
| Check card | Fatal events | 746 | 148 | 82 | 32 |
| Check card | Fatalities | 852 | 148 | 82 | 32 |
| Check card | Hull losses | 958 | 148 | 82 | 32 |
| Check card | Status split | 1064 | 148 | 82 | 32 |
| Check card | Old + New | 1170 | 148 | 78 | 32 |
| Visual | Data decision log · the short note for submission | 32 | 232 | 438 | 450 |
| Visual | V25  Review matching | 496 | 232 | 363 | 450 |
| Visual | V26  Imputation rate by column | 885 | 232 | 363 | 450 |

### Tooltip T1 (airline trend)

Page size = Custom 320 x 200، و`Allow use as tooltip` = On. الخلفية 640 x 400 (نفس النسبة).

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Card | Airline name | 12 | 10 | 200 | 24 |
| Card | Status and years active | 12 | 34 | 200 | 16 |
| Line chart | trend | 10 | 56 | 300 | 88 |
| KPI card | Avg rating | 20.0 | 164 | 132.0 | 22 |
| KPI card | Reviews | 172.0 | 164 | 132.0 | 22 |

### Tooltip T2 (airport)

Page size = Custom 320 x 200، و`Allow use as tooltip` = On. الخلفية 640 x 400 (نفس النسبة).

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Card | Airport (IATA and city) | 12 | 10 | 200 | 24 |
| Card | Routes out and in | 12 | 34 | 200 | 16 |
| Line chart | trend | 10 | 56 | 300 | 88 |
| KPI card | Routes out | 20.0 | 164 | 81.33333333333333 | 22 |
| KPI card | Routes in | 121.33333333333333 | 164 | 81.33333333333333 | 22 |
| KPI card | Balance | 222.66666666666666 | 164 | 81.33333333333333 | 22 |
