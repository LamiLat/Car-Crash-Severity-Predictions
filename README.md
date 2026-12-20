# Car Crash Severity Predictions 🚗

Predicting whether a Chicago traffic crash results in no injury, injury, or a fatality, using machine learning in Python on 640,414 crashes.

## My role
Team project for CIS 8695 (Machine Learning) at Georgia State University. I built the random forest model.

**Team:** Lami Latinwo, Anudnya Khandekar, Nidhi Dahiya, Vibha Polisetty

## Results
The tuned random forest had the best overall balance, with the highest macro F1.

| Model | Accuracy | Macro F1 | Injury recall | Fatal crashes found |
|---|---|---|---|---|
| **Random forest, tuned** | 80.3% | **0.459** | 58% | 2 of 141 |
| Random forest, class-weighted | 73.9% | 0.433 | 61% | 35 of 141 |
| Logistic regression, class-weighted | 67.8% | 0.396 | 47% | 86 of 141 |

**Why not just accuracy?** Always guessing "no injury" would be right 84% of the time and catch nothing serious, so we compared models on macro F1.

**Key finding:** Crash type was the strongest predictor. Fatal crashes were the hardest to predict because they are only 0.11% of the data. Weighted logistic regression found the most, but over 99% of its fatal flags were false alarms.

## Project files
- [Random forest model](Modelling_with_Random_Forest.ipynb)
- [Presentation slides](TrafficSeverity_Slides.pdf)
- The other notebooks cover data cleaning, exploratory analysis, and seasonality

## Data
City of Chicago Traffic Crashes, from the Chicago Data Portal (data.cityofchicago.org), 2021 onward. The data files are too large for GitHub, so they aren't included here.
