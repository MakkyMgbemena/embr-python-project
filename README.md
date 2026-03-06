# Embr Activations — Python Profitability Analysis

A Python migration of real activation data logic from Embr Events Inc., rebuilt as a reproducible, version-controlled analysis portfolio project.

## Business Question
Which GTA cities generate the strongest profit margins for brand activation events, and which regions require a pricing or operational review?

## What This Project Does
- Generates an anonymized sample dataset of 200 activation events across 6 GTA cities
- Applies real business logic: $22/hr labor rate, $15 mileage surcharge for distances over 25km
- Filters cancelled events and calculates net profit and margin per activation
- Aggregates results by city to surface regional performance gaps
- Visualizes average profit margin against a 30% target threshold

## Key Findings
| City | Avg Margin | Events |
|------|-----------|--------|
| Mississauga | 55.3% | 20 |
| Downtown Toronto | 53.9% | 51 |
| North York | 51.5% | 38 |
| Vaughan | 50.7% | 15 |
| Hamilton | 46.9% | 17 |
| Brampton | 45.3% | 33 |

Brampton activations consistently underperform due to high mileage costs on nearly every event. A minimum booking fee adjustment of approximately 12% would bring the city in line with the regional average.

## Tools Used
- Python 3.14 | Pandas | NumPy | Matplotlib | Seaborn
- Jupyter Notebook | Git | GitHub

## Author
MakkyMgbemena — Business Analyst in training | Toronto, ON
