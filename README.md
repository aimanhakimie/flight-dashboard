# Flight Status Dashboard 2015 (Power BI)

<img width="629" height="338" alt="flight status dashboard" src="https://github.com/user-attachments/assets/126bc093-c200-4f24-b08d-c93ea470e57d" />



## Business Problem

Airport and airline operations teams need a single view of flight performance across months and cities, so they can see how many flights run on time, which cities suffer the most delays, and what causes cancellations, and decide where to focus operational improvements.

## Dataset

- **Source:** Kaggle
- **Scope:** ~2M flights in 2015 across 10 major US cities
- **Key columns:** Date / Month, City, Flight Status (On-Time, Delayed, Canceled), Cancellation Reason

## Tools

- Power BI (data modelling, DAX measures, visuals, slicer)

## Dashboard Overview

| Metric | Value |
|---|---|
| Total Flights | 2M |
| % On-Time | 58% |
| % Delayed | 40.54% |
| % Canceled | 1.47% |

**Visuals:** Total Flights by Month, Flight by City, Delayed Flight by City (% delayed), Canceled Flight by Cancellation Description, and Total Flights by Status.

## Key Findings

1. **Only 58% of flights were on time**, and 40.54% were delayed. Cancellations were low at 1.47%.
2. **Atlanta is the busiest city** (0.35M flights), followed by Chicago (0.29M) and Dallas-Fort Worth (0.24M). Minneapolis is the lowest of the top 10 (0.11M).
3. **Denver has the highest delay rate at 45.49%**, followed by Las Vegas (42.80%), Chicago (42.46%) and Los Angeles (42.08%).
4. **Busiest does not mean most delayed.** Atlanta handles the most flights but has a lower delay rate (37.42%) than most other cities.
5. **Weather causes the most cancellations** (about 16K, 57.3%), followed by Airline/Carrier issues (about 8K) and National Air System (about 4K, 14.39%). Security is negligible.
6. **Flight volume peaks in the summer**, with July highest (191K) and February lowest (156K).

## Recommendations

1. Prioritise delay reduction at **Denver, Las Vegas, Chicago and Los Angeles**, where more than 42% of flights are delayed.
2. Study how **Atlanta** keeps delays lower at the highest volume, and apply those practices to other hubs.
3. Build **weather contingency plans** (de-icing, rescheduling buffers), since weather drives over half of cancellations.
4. Plan extra capacity and staffing for **summer months**, when volume peaks.

## How to Use the Dashboard

- Use the **Status** slicer (All / On-Time / Delayed / Canceled) to filter all visuals.
- Example questions the dashboard can answer:
  - Which cities have the highest share of delayed flights?
  - What are the main reasons flights get canceled?
  - Which months are busiest?

## Files

- `Flight_Status.pbix`: Power BI report file
- `images/flight_status_dashboard.png`: dashboard screenshot

