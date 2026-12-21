# Egypt Food Prices

This repository was built to showcase and try the whole process of an MLOps project.

The project is about forecasting food prices in Egypt. As prices shift quickly due to inflation and economy collapses, this system will forecast the staple prices, retrain automatically as new data arrives, and alert when the data or model accuracy drifts.

## Dataset Details and my Decisions

The dataset originally comes from The Humanitarian Data Exchange (https://data.humdata.org/). The dataset contains 3,720 instances from August 2010 to the present, December 2026. The data updates every month on the 15th, having a large number of comodities.

You can find the data at `data/raw/`, or in the website itself at https://data.humdata.org/dataset/wfp-food-prices-for-egypt/resource/561cea27-29af-40b8-bf3f-633c734cecb2.

After performing some explorations on the data, I found that out of all the commodities listed, `Fava Beans`, `Lentils`, and `Tomatoes` had 192 months recorded out of 195. Those will be the commodities I tackle under the unit `KG`. All prices are under the `Retail` price type, so there won't be any filtering done on the price type, and the market types are identical, just a name change mid-way the price recordings.

## Repository Architecture

```text
EgyptFoodPrices/
├── .github/
│   └── workflows/
│       └── ci.yml               # CI/CD pipeline configuration
├── data/
│   ├── processed/               # Cleaned and transformed datasets
│   └── raw/
│       └── wfp_food_prices_egy.csv
├── models/                      # Trained model artifacts
├── notebooks/
│   └── Exploration.ipynb        # Exploratory data analysis
├── src/
│   ├── api/
│   │   └── main.py              # API endpoints for inference
│   ├── __init__.py
│   ├── evaluate.py              # Model evaluation scripts
│   ├── ingest.py                # Data ingestion pipeline
│   ├── prepare.py               # Feature engineering & preprocessing
│   └── train.py                 # Model training script
├── tests/
│   └── test_prepare.py          # Unit tests for data preparation
├── .dockerignore
├── .env.example                 # Environment variable template
├── .gitignore
├── Dockerfile                   # Container build instructions
├── dvc.yaml                     # Data Version Control pipeline stages
├── LICENSE
├── params.yaml                  # Hyperparameters and pipeline settings
├── README.md
└── requirements.txt             # Python dependencies
```

## Repository Setup

To set up this project and run everything you need: *coming soon*

## How to Run this Repository

*coming soon*

## Approach and Methods

After a lot of exploring in `notebooks/Exploration.ipynb`, there are features that add no value to the data and would be useless if we kept them in training. The features are listed below with the reasons:

| Feature | Reason |
| --- | --- |
| `Admin1` | Has 70.11% of it's instance `NaN`. The first thing I noticed, then, after checking in the count plot that there was only one unique value in the filled instances, I figured it wouldn't add much value to the training. |
| `Admin2` | Same reason as `Admin1`. 70.11% of the instances were `NaN`, and has only one unique value in its filled instances. |
| `Latitude` | 70.11% of instances are `NaN`, and the values present do not add value to the data. |
| `Longitude` | Same reason as `Latitude`. 70.11% of the instances were `NaN`, and the values present do not add value to the data. |
| `Market` | The two values are `National Average` and `Cairo (National Average)`, which after exploring ended up being the same market, just named differently. This won't affect training in a way where the model is learning two different market prices, so it will be dropped. |
| `MarketID` | Same reason as `Market`. `MarketID` ties to the `Market`. |
| `PriceType` | Only a single value, doesn't add anything to training. |
| `Currency` | Based in Egypt, price is in EGP. Won't affect training. |

## Limitations of the Project

*coming soon*

## Results

*coming soon*

## Credits and Acknowledgements

*coming soon*
