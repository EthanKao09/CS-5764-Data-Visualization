# Snow and cancelled flights (CS 5764 Information Visualization)

Group project with Arjun Sivakumar and Pratham Jangra. Live site: https://heller1729.github.io/flight-delays-weather

![cancellations and delays by snowfall](Dashboard%20Project%20Slides/cancellations_by_snowfall.png)

Slide from our final presentation. Cancellations climb sharply with snowfall, while delay minutes rise much less.

We joined BTS on-time data for 21.6 million arriving flights with NOAA monthly weather from the station at each airport. That covers 341 airports, 21 airlines and 2022 to 2024.

## What we found

We started out asking how much weather causes delays. The answer turned out to be that it mostly causes cancellations.

- In winter, the cancellation rate goes from 1.8% in months with no snow to 8.9% in months with 24+ inches.
- Delay minutes per flight only go from about 14 to 17.
- A cancelled flight doesn't record any delay minutes, so looking at delays alone hides most of the impact.

This is monthly data, so it shows association, not cause.

We also dropped an airline ranking we had planned. Endeavor, Delta's regional carrier, cancelled more than Delta itself in 69% of the 492 airport-months we checked. Ranking them as separate airlines would have been misleading.

## How it was built

- Data cleaning and the airport-to-weather-station matching in Python/pandas.
- The site uses D3 v7 and TopoJSON and is hosted on GitHub Pages.
- Every rate on the site shows its flight count.
- Months where snow wasn't measured say "not measured" instead of zero.

## Folders

- `Dashboard Project Part 1`, `Part 2`, `Part 3`: questions, analysis notebooks and requirements, then the site source and final report (zip)
- `Dashboard Project Slides`: final presentation
- `Assignment 1`, `Assignment 2`: earlier assignments
