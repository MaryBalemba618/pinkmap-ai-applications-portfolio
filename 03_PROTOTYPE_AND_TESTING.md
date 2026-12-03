# Prototype and testing

The [PinkMap prototype archive](PinkMap_Prototype_Work.zip) contains the course MVP contribution, candidate datasets, mock tests, and the optional weather module with its tests. The [team repository](https://github.com/jamf020999/pink-map-demo-test) is the source referenced by the final team presentation.

## Weeks 11–13 contribution

- **Week 11** — Built a standalone workflow for two Houston places, driving and walking modes, route cards, and browser-local saved or recent routes.
- **Week 12** — Checked CSV structure and candidate coordinates for basic numeric and Houston-area bounds. Mock API tests covered profile selection, invalid input, history, useful error messages, and responsive widths.
- **Week 13** — Prepared a team review and deployment checklist for coordinate verification, API behavior, live maps, real devices, and a small user test.

The November verification report recorded **4 of 4 data checks** and **5 of 5 mocked browser checks** passing. The package used **20 candidate public places** and **100 proposed origin–destination pairs**. These candidate coordinates still need entrance-level verification. The live Mapbox request was **unverified** because the test environment could not reach the endpoint. Physical-phone testing, participant testing, and deployment of this proposed contribution remained open in that report. The separate final capstone app reported 518 searchable places.

### Reproduce the MVP checks

Extract the archive and open its `mvp` folder. Run these commands from that folder.

```bash
python -m unittest tests.test_data -v
node --check app.js
# After installing Python Playwright and its Chromium browser
python -m playwright install chromium
python -m unittest tests.test_browser_mock -v
```

For the actual route interface, serve the folder with `python -m http.server 8000` and open `http://localhost:8000/PinkMap_MVP.html`. It needs your own Mapbox public token and network access. The package includes the live smoke-test source and the original acceptance checklist.

## Optional weather extension

The proposed extension added nearby temperature, precipitation and wind context with separate driving and walking guidance. It used an approximate route midpoint for weather lookup and kept the route choices available when the weather service failed. The archived report records mocked logic checks, a historical join fixture, and simulated desktop and mobile viewport checks. There is no measured improvement in traffic prediction from adding weather. The archive includes the weather module, tests, and integration notes. Full browser integration requires the team's application files.

## Applying the work

A campus team could use this approach for travel between facilities. A logistics team could use it to check where delivery windows need more time. A city transportation team could use the observations as a starting point for selecting corridors to study. In each case, I would confirm the relevant data, measure performance on later trips, and track which groups or situations have the largest errors.
