# Nurassyl Molshin · Data science portfolio

I use Python and SQL to study customer behaviour, compare markets and build predictive models. These four case studies are based on Yandex Practicum projects. Each notebook includes the analysis, saved outputs and a discussion of what the data supports.

| Project | Question | Methods |
| --- | --- | --- |
| [Green sea turtle mass](notebooks/sea_turtle_mass_prediction_model.ipynb) | How accurately can body measurements estimate mass? | Linear regression, regularisation, holdout evaluation |
| [Yandex Afisha](notebooks/analysis_loyalty_users_Yandex_Afisha.ipynb) | Which customers place a second ticket order? | PostgreSQL, window functions, segmentation, statistical tests |
| [Moscow food service](notebooks/moscow_food_service_market_eda.ipynb) | Which districts merit a closer look for a new venue? | Data joins, missing-data analysis, visualisation, Phi-K |
| [Video game releases](notebooks/videogames_market_preprocessing.ipynb) | Which platforms had the most releases in 2000–2013? | pandas, data cleaning, imputation, feature engineering |

## Estimating green sea turtle mass

A rehabilitation centre wants to monitor turtles without lifting them onto a scale. I used 13 body measurements and growth indicators to estimate mass. The project required a linear model that could run as a simple formula.

I corrected tenfold measurement errors in eight records and split 2,483 observations into training, validation and test sets. I fitted imputation and scaling on the training set and compared 13 model configurations against a median baseline. Standardised SGD with Huber loss reduced validation MAE from 28.88 to 3.84 kg. Ridge finished within 0.02 kg.

| Held-out measure | Result | Project target |
| --- | ---: | ---: |
| MAE for turtles weighing 50–150 kg | **3.33 kg** | ≤ 5 kg |
| R² across all 497 test cases | **0.9768** | ≥ 0.97 |

![Predicted versus measured mass and prediction errors for 497 held-out observations](reports/turtle_mass_test.png)

The model tends to underestimate heavier turtles. In the target group, 91 of 447 predictions missed by more than 5 kg despite meeting the average error target. I recommend paired measurements during a pilot to quantify these larger errors before field use. [Read the modelling decisions and prediction function](notebooks/sea_turtle_mass_prediction_model.ipynb)

## Analytics projects

### Repeat ticket purchases

I joined four PostgreSQL tables and used a window function to track purchases over time. Just 216 high-volume accounts placed 51.1% of cleaned orders. After excluding them, **61.3% of 21,622 users** placed at least two orders during June–October 2024. The mobile segment had a lower repeat-order rate than desktop (60.8% versus 63.8%), making it a candidate for a follow-up experiment. [Explore the Afisha analysis](notebooks/analysis_loyalty_users_Yandex_Afisha.ipynb)

### Venue pricing in Moscow

I joined venue listings to partial price records from summer 2022. Central and West both had a **median reported bill of RUB 1,000**. Only 3,148 of 8,399 venues had a numeric bill estimate, so I treated the district comparison as a starting point for location research. [Explore the market analysis](notebooks/moscow_food_service_market_eda.ipynb)

### Video game data quality

I standardised categories, resolved duplicates and documented where I imputed regional sales or preserved missing scores. The resulting 2000–2013 sample contains **12,781 platform releases**. PlayStation 2 led Nintendo DS by seven releases. [Explore the preprocessing workflow](notebooks/videogames_market_preprocessing.ipynb)

## Run locally

GitHub displays the saved notebook results without installation. To reproduce the analysis, clone the repository and create a virtual environment from the project root.

```sh
git clone https://github.com/1adamata/My_Data_Science_Projects.git
cd My_Data_Science_Projects
python -m venv .venv
```

Activate it with `.venv\Scripts\Activate.ps1` in Windows PowerShell or `source .venv/bin/activate` on macOS and Linux.

```sh
python -m pip install -r notebooks/requirements.txt
python -m jupyterlab
```

Open a notebook in [notebooks](notebooks/) and run the cells in order. The turtle, venue and game projects read files from [datasets](datasets/). I ran these notebooks with Python 3.14, pandas 3.0.5 and scikit-learn 1.9.1.

The Afisha notebook includes saved aggregate results. Reproducing the analysis requires an authorised order export (`AFISHA_ORDERS_CSV`) or a PostgreSQL connection (`AFISHA_DATABASE_URL`) and network access to the exchange-rate file. The notebook includes the query and required columns.

[MIT licence](LICENSE)
