# Mary Balemba | AI Applications Portfolio

**Houston Community College · Fall 2026**

I worked on PinkMap, a four-person capstone that helps Houston students and residents compare routes when traffic changes. My coursework focused on exploring traffic data, checking baselines, comparing Random Forest settings, and preparing a route-planner contribution for team review.

| Coursework | What to review |
| --- | --- |
| **PinkMap capstone** | [Case study, my role, and results](01_PINKMAP_CASE_STUDY.md) |
| **Data acquisition** | [Notebook 1 · Collect route observations](01_Collect_Route_Data.ipynb) |
| **Preprocessing and exploratory data analysis** | [Notebook 2 · Clean, explore, and establish a baseline](02_Explore_Traffic_Data.ipynb) |
| **Model training and evaluation** | [Notebook 3 · Compare regression models](03_Evaluate_Delay_Models.ipynb) |
| **Application and testing** | [MVP and weather experiments](03_PROTOTYPE_AND_TESTING.md) · [Prototype source and tests](PinkMap_Prototype_Work.zip) |
| **Topic notes and resources** | [ML, mapping, and privacy notes](02_COURSE_NOTES_AND_RESOURCES.md) |
| **Employer presentation** | [5-slide presentation (PDF)](Mary_Balemba_PinkMap_AI_Applications_Portfolio.pdf) · [Presentation handout](04_PRESENTATION_HANDOUT.md) |

## Try the notebooks

Clone or download this repository and start Jupyter or open the notebooks from the repository directory in Colab. Install the [Python dependencies](requirements.txt) if your environment needs them.

- Notebook 1 shows the Mapbox collection workflow. It makes requests only when you configure **MAPBOX_TOKEN** in the environment or Colab Secrets.
- Run Notebooks 2 and 3 from the repository root. The included [synthetic practice data](pinkmap_practice_routes.csv) lets you reproduce the workflow offline. Set **PINKMAP_ROUTE_CSV** to use your own compatible observations.
- Use the [case study](01_PINKMAP_CASE_STUDY.md#historical-results) for the course results. Scores from the synthetic notebook runs are practice results.

## Contact

[MaryBalemba618 on GitHub](https://github.com/MaryBalemba618)
