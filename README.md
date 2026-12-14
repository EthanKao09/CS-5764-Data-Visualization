# Snow and Cancelled Flights: US Flight Delays × Weather

**CS 5764 Information Visualization · Team "Deicers": Arjun Sivakumar, Pratham Jangra, Ethan (Shin Shyang) Kao**

🌐 **Live site: [heller1729.github.io/flight-delays-weather](https://heller1729.github.io/flight-delays-weather)**

An interactive D3 dashboard joining **21.6 million arriving flights** (BTS on-time data: 341 airports, 21 airlines, 2022–2024) with NOAA monthly weather from the station at each airport.

## Key finding

> **When snow comes, flights get cancelled, not just delayed.**
> In winter months, cancellation rates climb from 1.8% with no snow to **8.9% with 24+ inches**. Delay minutes per flight rise only modestly (about 14 → 17), so delay data alone hides the impact: a cancelled flight records no delay minutes at all.
>
> *Monthly data shows association, not cause.*

## How we built it

- **Data pipeline (Python + pandas):** matched each airport to its nearest NOAA station, cleaned and validated the data, and spot-checked 740 raw values.
- **Stakeholder-driven design:** three LLM-played personas reviewed every claim across 3 interview rounds, generating 31 tracked follow-up requests:
  - an FAA grants manager
  - a corporate travel manager
  - a skeptical former BTS analyst
- **Changes the review forced:**
  - The main claim moved from delay minutes to cancellations.
  - We dropped a planned airline ranking after finding that Endeavor (Delta's regional carrier) cancelled more than Delta in 69% of 492 airport-months.
- **Honest charts:**
  - Each airport is compared with itself in snowier vs. less-snowy years.
  - Missing snowfall shows as "not measured", never zero.
  - Every rate shows its flight count.

**Tech:** D3.js v7 · TopoJSON · Python · pandas · GitHub Pages

## Repo layout

```
Dashboard Project Part 1/    Question ladder and measurable questions
Dashboard Project Part 2/    Notebooks, stakeholder rounds, requirements spec
Dashboard Project Part 3/    Site source, data pipeline and final report (zip)
Dashboard Project Slides/    Final presentation
Assignment 1, 2/             Earlier visualization assignments (Altair, pandas)
```
