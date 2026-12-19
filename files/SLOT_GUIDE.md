# دليل وضع العناصر فوق الخلفيات

## إعداد الصفحة (مرة واحدة لكل صفحة)

1. **Format page** ثم **Page size** = `16:9` (1280 x 720). الخلفيات مرسومة على القياس ده.
2. **Format page** ثم **Canvas background** ثم **Image** ثم Browse واختار صورة الصفحة.
3. **Image fit** = `Fit`، و**Transparency** = `0%`.
4. **Wallpaper**: سيبه فاضي عشان الخلفية تبان.
5. صفحات التنقل بتتخفى (Hide page)، وP08 بتتفتح بالـ drill-through بس.

## ضبط كل visual

- **Position / Size**: من `Format visual` ثم `General` ثم `Properties`. حط X و Y و Width و Height من الجداول تحت (px على كانفس 1280 x 720).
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
| Bookmark button (All / Active / Defunct) | All | 92 | 87 | 84 | 24 |
| Bookmark button (All / Active / Defunct) | Active | 182 | 87 | 84 | 24 |
| Bookmark button (All / Active / Defunct) | Defunct | 272 | 87 | 84 | 24 |
| Navigation button to P15 (transparent) | Data decisions | 694 | 88 | 176 | 22 |
| Page navigation button (transparent) | P03 Network Overview | 38 | 282 | 165 | 54 |
| Page navigation button (transparent) | P04 Country Summary | 38 | 341 | 165 | 54 |
| Page navigation button (transparent) | P09 Airport & Route Explorer | 38 | 400 | 165 | 54 |
| Page navigation button (transparent) | P10 Aircraft & Equipment | 38 | 459 | 165 | 54 |
| Page navigation button (transparent) | P02 Reviews By Date | 215 | 282 | 165 | 54 |
| Page navigation button (transparent) | P05 Reviews Analysis | 215 | 341 | 165 | 54 |
| Page navigation button (transparent) | P11 Traveller & Cabin | 215 | 400 | 165 | 54 |
| Page navigation button (transparent) | P06 Safety Analysis | 392 | 282 | 165 | 54 |
| Page navigation button (transparent) | P13 Safety Deep Dive | 392 | 341 | 165 | 54 |
| Page navigation button (transparent) | P14 Risk vs Reputation | 392 | 400 | 165 | 54 |
| Page navigation button (transparent) | P07 Airline Scorecard | 568 | 282 | 165 | 54 |
| Page navigation button (transparent) | P12 Airline Lifecycle | 568 | 400 | 165 | 54 |
| Page navigation button (transparent) | P01 Executive Summary | 745 | 282 | 165 | 54 |
| Page navigation button (transparent) | P15 Data Quality & Log | 745 | 341 | 165 | 54 |
| KPI card (value only, transparent) | All | 958 | 281 | 78 | 30 |
| KPI card (value only, transparent) | Active | 1058 | 281 | 78 | 30 |
| KPI card (value only, transparent) | Defunct | 1158 | 281 | 78 | 30 |

### P01  Executive Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Status | 100 | 87 | 158 | 24 |
| Slicer / control | Country | 268 | 87 | 158 | 24 |
| Slicer / control | Review year | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Airlines | 36 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Active | 243 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Defunct | 451 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Total routes | 658 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Airports served | 865 | 147 | 173 | 30 |
| KPI card (value only, transparent) | International % | 1073 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Total reviews | 36 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Matched reviews | 243 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Avg rating | 451 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Recommend % | 658 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Accidents | 865 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Fatalities | 1073 | 229 | 173 | 30 |
| Visual | V04 Reviews and rating by year | 32 | 334 | 471 | 334 |
| Visual | V02 Coverage of the three lenses | 531 | 334 | 345 | 136 |
| Visual | Smart narrative | 531 | 532 | 345 | 136 |
| Visual | V03 Active vs Defunct share per lens | 903 | 334 | 345 | 145 |
| Visual | Active vs Defunct | 903 | 541 | 345 | 127 |

### P02  Reviews By Date Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Start date | 100 | 87 | 158 | 24 |
| Slicer / control | End date | 268 | 87 | 158 | 24 |
| Slicer / control | Status | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Matched reviews | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Reviews old | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Reviews new | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Check | 969 | 147 | 277 | 30 |
| Visual | Top 8 airlines by reviews new · change arrows | 32 | 252 | 662 | 246 |
| Visual | V05 Old vs New dumbbell | 722 | 252 | 526 | 177 |
| Visual | V06 Monthly volume with cutoff line | 722 | 491 | 526 | 177 |

### P03  Network Overview

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Top N | 100 | 87 | 158 | 24 |
| Slicer / control | Status | 268 | 87 | 158 | 24 |
| Slicer / control | Drill-through P08 · airline | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Routes (Routes sheet) | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Σ routes_n (Airlines) | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Reconciliation | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Avg route length | 969 | 147 | 277 | 30 |
| Visual | V07 Top 10 airlines by routes | 32 | 252 | 442 | 143 |
| Visual | Airline ranking · routes, reach, international share | 32 | 457 | 442 | 211 |
| Visual | V09 Bubble map of home countries | 502 | 252 | 368 | 193 |
| Visual | V08 Routes by distance band | 502 | 507 | 368 | 161 |
| Visual | V10 Decomposition Tree: routes by country › airline | 898 | 252 | 350 | 253 |
| Visual | Distance band share | 898 | 567 | 350 | 101 |

### P04  Country Summary

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Min reviews | 100 | 87 | 158 | 24 |
| Slicer / control | Status | 268 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Top market by routes | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Most international | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Highest avg rating | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | All countries | 969 | 147 | 277 | 30 |
| Visual | Top 8 home countries by routes · data bars and colour scale | 32 | 252 | 696 | 302 |
| Visual | V11 Routes vs rating by home country | 756 | 252 | 492 | 235 |

### P05  Reviews Analysis

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Cabin class | 100 | 87 | 158 | 24 |
| Slicer / control | Review year | 268 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Avg rating | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Recommend % | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Before 2020 | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | 2020 onward | 969 | 147 | 277 | 30 |
| Visual | V13 Category scores with real-value n | 32 | 252 | 279 | 156 |
| Visual | V12 Satisfaction bands by cabin class | 32 | 470 | 279 | 198 |
| Visual | V14 Heat matrix: category × cabin class | 339 | 252 | 294 | 198 |
| Visual | By year | 339 | 512 | 294 | 156 |
| Visual | V15 Radar comparison | 661 | 252 | 279 | 177 |
| Visual | V16 Word cloud: dissatisfied vs satisfied | 661 | 491 | 279 | 177 |
| Visual | V17 Key Influencers | 969 | 252 | 279 | 188 |
| Visual | By cabin class | 969 | 502 | 279 | 166 |

### P06  Safety Analysis

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Metric (field parameter) | 100 | 87 | 158 | 24 |
| Slicer / control | Status | 268 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Events | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Fatal events | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Fatalities | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Hull losses | 969 | 147 | 277 | 30 |
| Visual | V18 Pareto of fatalities by event type | 32 | 252 | 387 | 166 |
| Visual | By event type | 32 | 480 | 387 | 188 |
| Visual | V19 Events and fatalities per 5-year period | 447 | 252 | 387 | 198 |
| Visual | By 5-year period | 447 | 512 | 387 | 156 |
| Visual | V20 Sankey: event type › fatal › hull loss | 861 | 252 | 387 | 235 |

### P07  Airline Scorecard

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Min reviews | 100 | 87 | 158 | 24 |
| Slicer / control | Min routes | 268 | 87 | 158 | 24 |
| Slicer / control | Status | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Airlines with routes | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | With ≥ 30 reviews | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | In all three lenses | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Median avg rating | 969 | 147 | 277 | 30 |
| Visual | V22 Scorecard: one row per airline, data bars + sparkline | 32 | 252 | 716 | 416 |
| Visual | V21 Quadrant: rating vs accidents per 1,000 routes | 776 | 252 | 472 | 241 |

### P08  Airline Profile

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Control / card | ← Back to Scorecard | 124 | 87 | 180 | 24 |
| Control / card | airline_id | 314 | 87 | 150 | 24 |
| Control / card | Airline | 474 | 87 | 300 | 24 |
| KPI card (value only, transparent) | Status | 36 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Years active | 243 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Routes | 451 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Airports | 658 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Countries | 865 | 147 | 173 | 30 |
| KPI card (value only, transparent) | International % | 1073 | 147 | 173 | 30 |
| KPI card (value only, transparent) | Avg km | 36 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Reviews | 243 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Avg rating | 451 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Recommend % | 658 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Accidents | 865 | 229 | 173 | 30 |
| KPI card (value only, transparent) | Fatalities | 1073 | 229 | 173 | 30 |
| Visual | Category scores · real values only | 32 | 334 | 272 | 334 |
| Visual | Rating by year · dash below 5 reviews | 332 | 334 | 272 | 204 |
| Visual | Routes | 632 | 334 | 315 | 334 |
| Visual | Accident list | 976 | 334 | 272 | 204 |

### P09  Airport and Route Explorer

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Airport (IATA or city) | 100 | 87 | 158 | 24 |
| Slicer / control | Routes Out / Routes In | 268 | 87 | 158 | 24 |
| Slicer / control | Status | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Airports served | 36 | 147 | 215 | 30 |
| KPI card (value only, transparent) | Unique city pairs | 285 | 147 | 215 | 30 |
| KPI card (value only, transparent) | Top airport | 534 | 147 | 215 | 30 |
| KPI card (value only, transparent) | Top 10 airport share | 782 | 147 | 215 | 30 |
| KPI card (value only, transparent) | Airlines at airport | 1031 | 147 | 215 | 30 |
| Visual | N01 Top airports by connectivity | 32 | 252 | 367 | 240 |
| Visual | N02 Route DNA: route type mix | 427 | 252 | 367 | 260 |
| Visual | Routes of the selected airport · drill-through to P08 | 823 | 252 | 425 | 416 |

### P10  Aircraft and Equipment

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Aircraft family | 100 | 87 | 158 | 24 |
| Slicer / control | Status | 268 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Aircraft types used | 36 | 147 | 381 | 30 |
| KPI card (value only, transparent) | Fleet coverage % | 451 | 147 | 381 | 30 |
| KPI card (value only, transparent) | Known aircraft % in accidents | 865 | 147 | 381 | 30 |
| Visual | N03 Top aircraft codes by routes | 32 | 252 | 387 | 220 |
| Visual | Airlines × top 5 aircraft codes | 447 | 252 | 387 | 416 |
| Visual | Accidents by aircraft type | 861 | 252 | 387 | 232 |

### P11  Traveller and Cabin

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Cabin class | 100 | 87 | 158 | 24 |
| Slicer / control | Traveller type | 268 | 87 | 158 | 24 |
| Slicer / control | Verified | 436 | 87 | 158 | 24 |
| Slicer / control | Reviewer country | 604 | 87 | 158 | 24 |
| Slicer / control | Review year | 772 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Premium cabin uplift | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Unknown traveller type | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Reviewer countries | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Avg review words | 969 | 147 | 277 | 30 |
| Visual | N04 Satisfaction by traveller type | 32 | 252 | 283 | 234 |
| Visual | N05 Reviewer geography | 343 | 252 | 283 | 253 |
| Visual | N06 Seasonality by month flown | 654 | 252 | 283 | 416 |
| Visual | N11 Rating distribution by cabin class | 965 | 252 | 283 | 416 |

### P12  Airline Lifecycle

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Founding decade | 100 | 87 | 158 | 24 |
| Slicer / control | Status | 268 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Airlines missing start year | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Avg years active | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Median lifespan (Defunct) | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Time axis | 969 | 147 | 277 | 30 |
| Visual | N07 Airlines operating, started and ended | 32 | 252 | 425 | 416 |
| Visual | N08 Survival by founding decade | 485 | 252 | 367 | 416 |
| Visual | N09 Accidents per airline by years active | 881 | 252 | 367 | 220 |

### P13  Safety Deep Dive

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Safety metric | 100 | 87 | 158 | 24 |
| Slicer / control | Accidents / Excl. shared | 268 | 87 | 158 | 24 |
| Slicer / control | Status | 436 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Shared events | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Hull loss without fatalities | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Max fatalities in one event | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Avg airline age at event | 969 | 147 | 277 | 30 |
| Visual | N10 Matrix heat map: event type × period | 32 | 252 | 406 | 215 |
| Visual | N15 Event mix: Active vs Defunct | 32 | 529 | 406 | 139 |
| Visual | N16 Airline age at the time of the event | 466 | 252 | 348 | 239 |
| Visual | Decomposition Tree: Fatalities › Status › Event type › Country › Airline | 842 | 252 | 406 | 416 |

### P14  Risk vs Reputation

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Reputation weight | 100 | 87 | 158 | 24 |
| Slicer / control | Safety weight | 268 | 87 | 158 | 24 |
| Slicer / control | Network weight | 436 | 87 | 158 | 24 |
| Slicer / control | Min reviews | 604 | 87 | 158 | 24 |
| KPI card (value only, transparent) | Airlines scored | 36 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Top airline | 347 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Safety score rule | 658 | 147 | 277 | 30 |
| KPI card (value only, transparent) | Weights in use | 969 | 147 | 277 | 30 |
| Visual | N12 Airline Health Score · weighted components | 32 | 252 | 413 | 235 |
| Visual | N17 Routes vs rating (airlines with both) | 473 | 252 | 374 | 416 |
| Visual | Health score table | 874 | 252 | 374 | 416 |

### P15  Data Quality and Documentation

| النوع | العنصر | X | Y | W | H |
|---|---|---:|---:|---:|---:|
| Home button (transparent, page navigation) | Home | 1148 | 14 | 108 | 30 |
| Slicer / control | Data through | 100 | 87 | 210 | 24 |
| Slicer / control | Min reviews | 320 | 87 | 130 | 24 |
| Slicer / control | Checks | 460 | 87 | 130 | 24 |
| Validation banner (value only, transparent) | Validation banner | 36 | 147 | 278 | 30 |
| Check card (value only, transparent) | Airlines | 344 | 147 | 81 | 30 |
| Check card (value only, transparent) | Routes | 447 | 147 | 81 | 30 |
| Check card (value only, transparent) | Reviews | 550 | 147 | 81 | 30 |
| Check card (value only, transparent) | Accidents | 653 | 147 | 81 | 30 |
| Check card (value only, transparent) | Fatal events | 756 | 147 | 81 | 30 |
| Check card (value only, transparent) | Fatalities | 860 | 147 | 81 | 30 |
| Check card (value only, transparent) | Hull losses | 963 | 147 | 81 | 30 |
| Check card (value only, transparent) | Status split | 1066 | 147 | 81 | 30 |
| Check card (value only, transparent) | Old + New | 1169 | 147 | 81 | 30 |
| Visual | Data decision log · the short note for submission | 32 | 252 | 437 | 416 |
| Visual | V25 Review matching | 497 | 252 | 362 | 246 |
| Visual | V26 Imputation rate by column | 886 | 252 | 362 | 416 |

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
