# دليل وضع العناصر فوق الخلفيات

- Format page: Canvas 16:9 (1280×720)، Image fit = Fit، Transparency = 0%.
- الأماكن من `Format > General > Properties`: اكتب X و Y و W و H زي ما في الجدول.
- كل visual: Title و Background و Border = Off (العنوان مرسوم في الخلفية). الـ Slicer: Dropdown و Slicer header = Off.
- مقاس الرسمة قد المربع كله تحت العنوان. لو محتاجة مساحة أكتر كبّرها حتى لو عدّت حدود المربع، المهم متغطيش كلام أو رسمة جنبها. متغيرش الخلفية.
- الجداول الطويلة (Scorecard، Routes، Accident list، Routes of airport، Health table، Decision log) صفوفها أكتر من أي مربع: اعمل Filter Top N أو سيب السكرول الرأسي.
- صفحات Home لحد Network Overview خلصانة: الأرقام اللي تحت هي الأماكن الحالية في الملف.

## P00 Home

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| actionButton | 470 | 166 | 340 | 46 |
| actionButton | 32 | 260 | 228 | 56 |
| actionButton | 279 | 260 | 228 | 56 |
| actionButton | 526 | 260 | 228 | 56 |
| actionButton | 773 | 260 | 228 | 56 |
| actionButton | 1020 | 260 | 228 | 56 |
| actionButton | 32 | 326 | 228 | 56 |
| actionButton | 279 | 326 | 228 | 56 |
| actionButton | 526 | 326 | 228 | 56 |
| actionButton | 773 | 326 | 228 | 56 |
| actionButton | 279 | 392 | 228 | 56 |
| actionButton | 526 | 392 | 228 | 56 |
| actionButton | 32 | 393 | 228 | 56 |
| actionButton | 32 | 458 | 228 | 56 |
| actionButton | 402 | 552 | 152 | 86 |
| actionButton | 564 | 552 | 152 | 86 |
| actionButton | 727 | 552 | 152 | 86 |
| cardVisual Airlines | 410 | 584 | 136 | 46 |
| cardVisual Active Airlines | 572 | 584 | 136 | 46 |
| cardVisual Defunct Airlines | 734 | 584 | 136 | 46 |

## P01 Executive Summary

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| actionButton | 1146 | 20 | 108 | 30 |
| slicer status | 145 | 82 | 158 | 26 |
| slicer Country (Valid) | 378 | 82 | 158 | 26 |
| slicer Year | 634 | 82 | 158 | 26 |
| cardVisual Airlines | 36 | 148 | 173 | 32 |
| cardVisual Active Airlines | 243 | 148 | 173 | 32 |
| cardVisual Defunct Airlines | 450 | 148 | 173 | 32 |
| cardVisual Total Routes | 657 | 148 | 173 | 32 |
| cardVisual Airports Served | 864 | 148 | 173 | 32 |
| cardVisual International % | 1071 | 148 | 173 | 32 |
| cardVisual Total Reviews | 36 | 218 | 173 | 32 |
| cardVisual Matched Reviews | 243 | 218 | 173 | 32 |
| cardVisual Avg Rating | 450 | 218 | 173 | 32 |
| cardVisual Recommend % | 657 | 218 | 173 | 32 |
| cardVisual Accidents | 864 | 218 | 173 | 32 |
| cardVisual Fatalities | 1071 | 218 | 173 | 32 |
| clusteredBarChart Coverage | 522 | 277 | 359 | 197 |
| hundredPercentStackedBarChart Lens | 881 | 277 | 372 | 207 |
| lineClusteredColumnComboChart Year | 20 | 300 | 487 | 388 |
| tableEx status | 894 | 512 | 359 | 176 |
| textbox | 527 | 519 | 348 | 163 |

## P02 Reviews By Date

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| actionButton | 1146 | 20 | 108 | 30 |
| slicer Date | 165 | 82 | 158 | 26 |
| slicer Date | 402 | 82 | 158 | 26 |
| cardVisual Cutoff Caption | 571 | 83 | 430 | 32 |
| cardVisual Matched Reviews | 36 | 148 | 173 | 32 |
| cardVisual Reviews Old | 346 | 148 | 173 | 32 |
| cardVisual Reviews New | 656 | 148 | 173 | 32 |
| cardVisual Old + New Check | 966 | 148 | 173 | 32 |
| DumbbellChart1716000000001 airline | 704 | 212 | 550 | 224 |
| tableEx airline | 25 | 277 | 666 | 347 |
| clusteredColumnChart Month Start | 705 | 461 | 549 | 231 |

## P03 Network Overview

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| actionButton | 1146 | 20 | 108 | 30 |
| slicer Value | 144 | 82 | 150 | 26 |
| slicer status | 365 | 82 | 158 | 26 |
| cardVisual Total Routes | 36 | 148 | 380 | 32 |
| cardVisual Routes (Airlines Table) | 450 | 148 | 380 | 32 |
| cardVisual Routes Reconciliation | 864 | 148 | 380 | 32 |
| clusteredBarChart airline | 28 | 216 | 364 | 231 |
| decompositionTreeVisual Total Routes | 675 | 216 | 579 | 231 |
| treemap Country (Valid) | 411 | 229 | 246 | 218 |
| clusteredColumnChart distance_band | 603 | 491 | 272 | 196 |
| tableEx airline | 28 | 492 | 558 | 196 |
| pivotTable distance_band | 874 | 492 | 405 | 196 |

## Country Summary (P04)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Min reviews | 180 | 79 | 170 | 32 |
| Card Min Reviews Caption | 720 | 18 | 420 | 30 |
| Top 8 home countries by routes | 26 | 150 | 612 | 320 |
| All countries table (measures only) | 154 | 478 | 484 | 72 |
| Text: All countries | 28 | 511 | 124 | 34 |
| V11 Routes vs rating by home country | 648 | 144 | 608 | 574 |

## Reviews Analysis (P05) · الشارتات

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Button Charts | 802 | 20 | 108 | 30 |
| Button Tables | 916 | 20 | 108 | 30 |
| Button Influencers | 1030 | 20 | 108 | 30 |
| Slicer Cabin class | 177 | 79 | 170 | 32 |
| Slicer Review year | 494 | 79 | 300 | 40 |
| Card Avg rating before 2020 | 30 | 148 | 602 | 32 |
| Card Avg rating 2020 and later | 650 | 148 | 602 | 32 |
| V12 | 26 | 224 | 402 | 224 |
| V13 | 439 | 224 | 402 | 224 |
| V14 | 852 | 224 | 402 | 224 |
| V15 Radar | 26 | 486 | 604 | 230 |
| V16 Dissatisfied | 650 | 486 | 300 | 230 |
| V16 Satisfied | 954 | 486 | 300 | 230 |

## Reviews Analysis - Tables (مخفية، خلفيتها P05b)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Button Charts | 802 | 20 | 108 | 30 |
| Button Tables | 916 | 20 | 108 | 30 |
| Button Influencers | 1030 | 20 | 108 | 30 |
| Slicer Cabin class | 177 | 79 | 170 | 32 |
| Slicer Review year | 494 | 79 | 300 | 40 |
| Card Avg rating before 2020 | 30 | 148 | 602 | 32 |
| Card Avg rating 2020 and later | 650 | 148 | 602 | 32 |
| By year | 32 | 226 | 592 | 262 |
| By category | 656 | 226 | 592 | 262 |
| By cabin class | 32 | 534 | 1216 | 178 |

## Reviews Analysis - Influencers (مخفية، خلفيتها P05c)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Button Charts | 802 | 20 | 108 | 30 |
| Button Tables | 916 | 20 | 108 | 30 |
| Button Influencers | 1030 | 20 | 108 | 30 |
| Slicer Cabin class | 177 | 79 | 170 | 32 |
| Slicer Review year | 494 | 79 | 300 | 40 |
| V17 Key Influencers | 32 | 156 | 1216 | 552 |

## Safety Analysis (P06)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Metric | 147 | 79 | 150 | 32 |
| Slicer Status | 368 | 79 | 158 | 32 |
| Card Safety note | 30 | 138 | 600 | 36 |
| Card Partial period | 650 | 138 | 602 | 36 |
| V18 Pareto of fatalities by event type | 24 | 204 | 406 | 240 |
| V19 Events and fatalities per period | 438 | 204 | 406 | 240 |
| V20 Sankey: event type, fatal, hull loss | 852 | 204 | 404 | 514 |
| By event type | 24 | 472 | 500 | 246 |
| By 5-year period | 532 | 472 | 312 | 246 |

## Airline Scorecard (P07)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Min reviews | 180 | 79 | 160 | 32 |
| Slicer Min routes | 427 | 79 | 160 | 32 |
| Card Min Reviews Caption | 720 | 18 | 420 | 30 |
| V22 Scorecard table | 24 | 144 | 832 | 574 |
| V21 Quadrant: rating vs accident rate | 864 | 144 | 392 | 574 |

## Airline Profile (P08)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Back button | 34 | 82 | 170 | 26 |
| Card Profile Title (airline - country) | 480 | 18 | 640 | 34 |
| Card Status | 30 | 138 | 157 | 36 |
| Card Years active | 207 | 138 | 157 | 36 |
| Card Routes | 385 | 138 | 157 | 36 |
| Card Airports | 562 | 138 | 157 | 36 |
| Card Countries | 740 | 138 | 157 | 36 |
| Card Intl % | 917 | 138 | 157 | 36 |
| Card Avg km | 1095 | 138 | 157 | 36 |
| Card Reviews | 30 | 198 | 157 | 36 |
| Card Avg rating | 207 | 198 | 157 | 36 |
| Card Recommend % | 385 | 198 | 157 | 36 |
| Card Accidents | 562 | 198 | 157 | 36 |
| Card Fatalities | 740 | 198 | 157 | 36 |
| Card Routes rank | 917 | 198 | 157 | 36 |
| Card Rating rank | 1095 | 198 | 157 | 36 |
| Reviews and rating by year (dash below 5 reviews) | 24 | 264 | 756 | 212 |
| Category scores · real values | 788 | 264 | 468 | 212 |
| Routes | 24 | 504 | 620 | 214 |
| Accident list | 652 | 504 | 604 | 214 |

## Airport and Route Explorer (P09)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Airport | 151 | 79 | 170 | 32 |
| Slicer Origin / Destination | 465 | 79 | 170 | 32 |
| Card Airports served | 30 | 140 | 228 | 44 |
| Card Unique city pairs | 278 | 140 | 228 | 44 |
| Card Top airport | 527 | 140 | 228 | 44 |
| Card Top 10 airport share | 775 | 140 | 228 | 44 |
| Card Airlines at airport | 1024 | 140 | 228 | 44 |
| Card Avg distance international | 428 | 674 | 176 | 40 |
| Card Avg distance domestic | 622 | 674 | 176 | 40 |
| N01 Top airports by connectivity | 24 | 214 | 390 | 504 |
| N02 Route DNA | 422 | 214 | 380 | 436 |
| Routes of the selected airport | 810 | 214 | 446 | 504 |

## Aircraft and Equipment (P10)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Card Aircraft types used | 30 | 102 | 394 | 44 |
| Card Fleet coverage % | 444 | 102 | 394 | 44 |
| Card Known aircraft % in accidents | 858 | 102 | 394 | 44 |
| N03 Top aircraft codes by routes | 24 | 176 | 372 | 542 |
| Airlines × top 5 aircraft codes | 404 | 176 | 478 | 542 |
| Accidents by aircraft type | 890 | 176 | 366 | 542 |

## Traveller and Cabin (P11)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Cabin class | 177 | 79 | 135 | 32 |
| Slicer Traveller type | 415 | 79 | 135 | 32 |
| Slicer Verified | 619 | 79 | 130 | 32 |
| Slicer Reviewer country | 878 | 79 | 135 | 32 |
| Slicer Review year | 1107 | 79 | 140 | 32 |
| Card Premium cabin uplift | 30 | 140 | 290 | 44 |
| Card Home country reviewer % | 340 | 140 | 290 | 44 |
| Card Reviewer countries | 651 | 140 | 290 | 44 |
| Card Avg review words | 962 | 140 | 290 | 44 |
| N04 Satisfaction by traveller type | 24 | 214 | 612 | 237 |
| N05 Reviewer geography | 644 | 214 | 612 | 237 |
| N06 Seasonality by month flown | 24 | 479 | 612 | 239 |
| N11 Rating distribution by cabin class | 644 | 479 | 612 | 239 |

## Airline Lifecycle (P12)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Founding decade | 210 | 79 | 180 | 32 |
| Card Airlines missing start year | 30 | 140 | 394 | 44 |
| Card Avg years active | 444 | 140 | 394 | 44 |
| Card Median lifespan (defunct) | 858 | 140 | 394 | 44 |
| N07 Airlines operating, started and ended | 24 | 214 | 1232 | 250 |
| N08 Survival by founding decade | 24 | 492 | 612 | 226 |
| N09 Accidents per airline by years active | 644 | 492 | 612 | 226 |

## Safety Deep Dive (P13)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Safety metric | 188 | 79 | 180 | 32 |
| Slicer Shared events | 510 | 79 | 180 | 32 |
| Card Hull loss without fatalities | 30 | 140 | 290 | 44 |
| Card Max fatalities in one event | 340 | 140 | 290 | 44 |
| Card Avg airline age at event | 651 | 140 | 290 | 44 |
| Card Day-precision events % | 962 | 140 | 290 | 44 |
| N10 Matrix heat map: event type × period | 24 | 214 | 420 | 248 |
| Fatalities: status › event type › country › airline | 452 | 214 | 804 | 248 |
| N15 Event mix: Active vs Defunct | 24 | 490 | 780 | 228 |
| N16 Airline age at the time of the event | 812 | 490 | 444 | 228 |

## Risk vs Reputation (P14)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Slicer Reputation weight | 215 | 79 | 160 | 32 |
| Slicer Safety weight | 489 | 79 | 160 | 32 |
| Slicer Network weight | 767 | 79 | 135 | 32 |
| Slicer Min reviews | 994 | 79 | 160 | 32 |
| Card weights (subtitle) | 720 | 18 | 420 | 30 |
| N12 Airline Health Score | 24 | 144 | 380 | 574 |
| N17 Routes vs rating | 412 | 144 | 366 | 272 |
| Quadrant: rating vs accident rate | 412 | 444 | 366 | 274 |
| Airline, lens badge, quadrant, health score, rank | 786 | 144 | 470 | 574 |

## Data Quality and Documentation (P15)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Home button | 1146 | 20 | 108 | 30 |
| Card Validation status | 30 | 140 | 212 | 44 |
| Card Airlines | 260 | 140 | 96 | 44 |
| Card Routes | 372 | 140 | 96 | 44 |
| Card Reviews | 484 | 140 | 96 | 44 |
| Card Accidents | 596 | 140 | 96 | 44 |
| Card Fatal accidents | 708 | 140 | 96 | 44 |
| Card Fatalities | 820 | 140 | 96 | 44 |
| Card Hull losses | 932 | 140 | 96 | 44 |
| Card Status split | 1044 | 140 | 96 | 44 |
| Card Old + New | 1156 | 140 | 96 | 44 |
| Card Min reviews caption | 30 | 674 | 610 | 40 |
| Card Unmatched reviews | 658 | 674 | 280 | 40 |
| Data decision log: trap, finding, decision | 24 | 214 | 620 | 436 |
| V25 Review matching | 652 | 214 | 290 | 436 |
| V26 Imputation rate by column | 950 | 214 | 306 | 504 |

## T1 Airline Tooltip (320×200)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Airline name, country, status | 6 | 4 | 308 | 34 |
| Line: rating by year | 6 | 38 | 308 | 94 |
| Card Avg rating | 12 | 152 | 146 | 34 |
| Card Matched reviews | 164 | 152 | 146 | 34 |

## T2 Airport Tooltip (320×200)

| العنصر | X | Y | W | H |
|---|---:|---:|---:|---:|
| Airport label | 6 | 4 | 308 | 34 |
| Card Routes out | 12 | 152 | 72 | 34 |
| Card Routes in | 86 | 152 | 72 | 34 |
| Card Destinations served | 162 | 152 | 74 | 34 |
| Card Airlines at airport | 238 | 152 | 74 | 34 |
