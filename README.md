# Airlines Analysis

An interactive Power BI report that analyses the global airline market from three sides: the route network, passenger reviews and safety.

Graduation project for the Route Data Analysis Diploma.

<img width="1207" height="676" alt="Home_page" src="https://github.com/user-attachments/assets/fa0cff0b-1e3b-43f1-a57a-6d9058a860e1" />

<img width="1208" height="679" alt="Executive_Summary" src="https://github.com/user-attachments/assets/6070d2ab-fd69-4b2c-881c-9a3361190c73" />

## Key insights

- **Few airlines survive.** Only 21% of the 12,188 airlines are still active, but they operate 82.5% of the routes.
- **The network is concentrated.** Ten airlines operate 29% of all routes. Ryanair leads with 2,484.
- **Passenger ratings dropped.** The average rating was 5.60 out of 10 before 2020 and 3.32 from 2020 onwards.
- **Wi-Fi and ground service are the weakest areas.** They score 2.20 and 2.43 out of 5.
- **Crashes cause most of the deaths.** They are 36% of accident events but 64% of fatalities.
- **Accidents are falling.** Events dropped from 206 in 2005–2009 to 138 in 2020–2024, and fatalities from 2,586 to 816.

## Report pages

| Area | Pages |
| --- | --- |
| Overview | Home, Executive Summary |
| Network | Network Overview, Country Summary, Airport and Route Explorer, Aircraft and Equipment |
| Reviews | Reviews By Date Summary, Reviews Analysis, Traveller and Cabin |
| Safety | Safety Analysis, Safety Deep Dive, Risk vs Reputation |
| Airlines | Airline Scorecard, Airline Profile, Airline Lifecycle |
| Documentation | Data Quality and Documentation, QA |

The report also includes drill-through to a single airline, tooltip pages, and a health score with adjustable weights.

## Data

The data was provided with the diploma project as five Excel files.

| File | Rows | Content |
| --- | ---: | --- |
| `airlines_clean` | 12,188 | One row per airline, active and defunct |
| `routes_enriched` | 59,627 | Origin, destination, distance and aircraft |
| `skytrax_reviews` | 20,815 | Passenger ratings and comments, 2002 to 2025 |
| `accidents_events_clean` | 999 | Accident events, 2000 to 2026 |
| `airline_safety_summary` | 558 | Accident totals per airline, used for validation |

Airline-level results use only the records that match an airline: 19,876 reviews and 919 accident events.

## Data model

The model is a star schema built around the airline, with 12 relationships and 267 DAX measures.

```mermaid
flowchart LR
    Dim_Airlines --> Fact_Routes
    Dim_Airlines --> Fact_Reviews
    Dim_Airlines --> Fact_Accidents
    Dim_Airport --> Fact_Routes
    Dim_Date --> Fact_Reviews
    Dim_Year --> Fact_Accidents
```

This diagram shows the main tables only.

## Tools

- **Power BI Desktop:** report design and interactions
- **Power Query:** data cleaning and transformation
- **DAX:** measures and calculated tables

## How to open the report

1. Download `Airlines_Final.pbix`.
2. Open it in a recent version of Power BI Desktop.
3. Start from the Home page and use the buttons to move between pages.

The data is already loaded in the file, so no setup is needed.

## Team

- Mohammed Sherif Elsawaf ([@Sawaf22](https://github.com/Sawaf22))
- Youssef Hossam ([@youssefh755](https://github.com/youssefh755))
- Ibrahim Ashraf ([@hema-R9](https://github.com/hema-R9))
