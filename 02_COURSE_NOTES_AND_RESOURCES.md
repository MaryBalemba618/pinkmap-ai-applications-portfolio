# Course notes and resources

| Topic | What I learned |
| --- | --- |
| Collection and provenance | Record route ID, collection time, distance, typical duration, and traffic-aware duration together. Document where estimates come from. A list of proposed routes is for planning collection. |
| Cleaning and feature engineering | Parse timestamps, check required fields, filter impossible values, and deduplicate by route and time. Use hour, weekday, distance, and typical duration as features. For modeling, keep observed traffic time and speed derived from it out of the inputs because they reveal the answer. |
| Exploratory data analysis | An hourly mean makes more sense next to its observation count. A small number of routes or observations can make a traffic pattern look stronger than it is. |
| Baselines | Predict zero extra delay as a starting point. That is equivalent to using the typical travel time. Compare simple baselines and learned models on the same time period and target. |
| Tuning and model choice | A Decision Tree splits the data using feature values to predict a delay. A Random Forest averages across several trees. Changing tree depth, tree count, and leaf size changes what the forest can learn. Pick settings on validation data before reviewing the later test split. |
| Metrics | MAE gives the average absolute miss in seconds. RMSE gives more weight to larger misses. Check both overall and for groups such as rush-hour trips. |
| Browser delivery | Mapbox provides directions and traffic estimates. A separate experimental model can estimate driving delay. Driving and walking need different routing profiles and interface cues. |
| Location privacy and testing | Ask permission for GPS, limit what is saved, and document local browser storage. A simulated browser test can cover route cards, history, and error messages. Live routing, phone GPS, and usability need their own checks. |

## Resources used in the work

- [Mapbox Directions API](https://docs.mapbox.com/api/navigation/directions/) and [Geocoding API](https://docs.mapbox.com/api/search/geocoding/) for routing and address lookup
- [OpenStreetMap](https://www.openstreetmap.org/about) and [Overpass Turbo](https://overpass-turbo.eu/) for discovering public places
- [Google Colab](https://colab.research.google.com/), [pandas](https://pandas.pydata.org/docs/), and [Matplotlib](https://matplotlib.org/stable/) for notebooks and charts
- [Scikit-learn pipelines](https://scikit-learn.org/stable/modules/compose.html), [Random Forest Regressor](https://scikit-learn.org/stable/modules/generated/sklearn.ensemble.RandomForestRegressor.html), and [regression metrics](https://scikit-learn.org/stable/modules/model_evaluation.html#regression-metrics) for model comparison
- [MDN Geolocation API](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation_API) and [Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API) for browser behavior
- [GitHub Pages](https://docs.github.com/en/pages) and [GitHub Actions](https://docs.github.com/en/actions) for static publishing and scheduled collection planning
- [Open-Meteo](https://open-meteo.com/en/docs) for the optional weather prototype
