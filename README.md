# AgriBazaar

A marketplace that connects farmers and buyers across Pakistan, with crop price forecasts that respond to live weather.

## What it does

- Brings farmers and buyers together in one marketplace
- Analyzes crop prices in real time and forecasts them several months ahead
- Pulls live weather data and adjusts the forecasts for temperature, rainfall, and flood or drought risk
- Gives farmers, buyers and other agricultural stakeholders numbers to base their decisions on

## Tech stack

| Area | Technologies |
| --- | --- |
| Backend | Python, Django |
| Database | PostgreSQL |
| Data analysis and forecasting | Pandas, NumPy |
| Frontend | HTML, CSS, JavaScript |
| External data | Meteo Weather API |

## Getting started

```bash
git clone https://github.com/YOUR-USERNAME/agribazaar.git
cd agribazaar
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

Create a PostgreSQL database and add its credentials and your weather API details to the project settings. Then run:

```bash
python manage.py migrate
python manage.py runserver
```

Open http://localhost:8000 in your browser.

<!-- Add a screenshot here: ![AgriBazaar home page](docs/screenshot.png) -->

## Built by

[Abdul Moeed](https://www.linkedin.com/in/abdul-moeed21)
