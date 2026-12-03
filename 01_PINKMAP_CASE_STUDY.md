# PinkMap capstone case study

**Mary Balemba · AI Applications coursework · Houston Community College**

## The problem

A student can know where they need to go and still have trouble choosing a route when Houston traffic changes. Our team built PinkMap so users could pick two public places, compare driving routes, or switch to walking. For example, someone going from Hermann Park to Rice University can compare the current traffic-aware driving estimate with the typical travel time shown for that route.

## My role and the team’s work

My Phase 3 sections covered training-data exploration, the baseline and model design, and controlled Random Forest tuning. I showed how delay varied by hour and why I needed to look at sample counts before treating a pattern as reliable. I compared a simple typical-time baseline with learned models and used validation results to explain why deeper trees did not consistently improve the score. I also prepared a proposed Week 11–13 contribution for driving and walking, saved trips, and testing. The team worked together on the capstone. Phu Nguyen, Jose Moreno, and Christian Mpabuka contributed alongside me.

## How the work developed

| Course phase | Work and evidence |
| --- | --- |
| Proposal | Focused on students and nearby public destinations. The early proposal considered several mapping and deployment options. |
| Weeks 4–6 | Collected repeated Mapbox route observations, used OpenStreetMap and Overpass Turbo for public-place data, checked missing and duplicate records, built time features, plotted traffic delays, and compared baselines. See [collection](01_Collect_Route_Data.ipynb) and [EDA](02_Explore_Traffic_Data.ipynb). |
| Phase 3 | Compared linear regression and Random Forest settings using past runs for training and later runs for validation and test. Checked whether dropping route ID changed performance. See the [model notebook](03_Evaluate_Delay_Models.ipynb). |
| Weeks 11–13 and final | Brought route choices, driving and walking, experimental driving forecasts, browser-local history, moving navigation markers, and a simulated navigation mode into the project story. Prepared and tested a proposed MVP contribution separately. See [prototype and testing](03_PROTOTYPE_AND_TESTING.md). |

## Historical results

The two experiments used different historical snapshots. Times below measure error against Mapbox-derived traffic estimates.

| Evidence | Scope | Result |
| --- | --- | --- |
| Phase 3 classroom experiment | 1,455 observations, 15 routes, 315 later test observations | Zero-delay baseline MAE **55.08 s** and RMSE **80.79 s**. The selected Random Forest had MAE **48.53 s** and RMSE **74.08 s**, about **11.9%** lower MAE on that split. |
| Final team capstone | 2,595 observations across 15 historical routes | About **52 s** held-out MAE for predicted driving delay. The updated collector listed 50 routes, a separate count from the 15 routes represented in the historical data. |
| Final browser prototype | 518 searchable public places plus additional address lookup when available | Driving and walking options, GPS with permission, route simulation, and recent searches saved in the browser. The 518 places describe search coverage. |

In the Phase 3 classroom run, the training observations showed an average signed delay of about **99 seconds at 5 p.m.**, based on **90** records for that hour. On the later test split, average absolute error was about **109 seconds** for the rush-hour segment and **38 seconds** for the remaining observations. Those results helped me see why I should inspect errors by time period even when an overall score improves.

## What I would verify next

I would measure error on a later holdout, check performance on routes that never appeared in training, and compare predictions with observed journeys. On the application side, I would verify destination entrances, driving and walking responses in the deployed browser, mobile behavior on actual devices, and whether students can understand the difference between the route estimate and the experimental forecast.

## Project links

- [Team repository cited in the final capstone](https://github.com/jamf020999/pink-map-demo-test)
- [Earlier PinkMap classroom implementation](https://github.com/phunguyenm/PinkMap)
- [Earlier team demo link recorded in the Phase 3 notes](https://phunguyenm.github.io/PinkMap/PinkMap_App.html)
