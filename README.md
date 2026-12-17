# Egypt Food Prices

This repository was built to showcase and try the whole process of an MLOps project.

The project is about forecasting food prices in Egypt. As prices shift quickly due to inflation and economy collapses, this system will forecast the staple prices, retrain automatically as new data arrives, and alert when the data or model accuracy drifts.

## Dataset Details

The dataset originally comes from The Humanitarian Data Exchange (https://data.humdata.org/). The dataset contains 3,720 instances from August 2010 to the present, December 2026. The data updates every month on the 15th, having a large number of comodities for each market and price type.

You can find the data at `data/raw/`, or in the website itself at https://data.humdata.org/dataset/wfp-food-prices-for-egypt/resource/561cea27-29af-40b8-bf3f-633c734cecb2.

## Repository Architecture

|--`EgyptFoodPrices`

     |--`.github/workflows/`

          |--`ci.yml`

     |--`data/`

          |--`processed/`

          |--`raw/`

               |--`wfp_food_prices_egy.csv`

     |--`models/`

     |--`notebooks/`

          |--`Exploration.ipynb`

     |--`src/`

          |--`api/`

               |--`main.py`

          |--`__init__.py`

          |--`evaluate.py`

          |--`ingest.py`

          |--`prepare.py`

          |--`train.py`

     |--`tests/`

          |--`test_prepare.py`

     |--`.dockerignore`

     |--`.env.example`

     |--`.gitignore`

     |--`Dockerfile`

     |--`dvc.yaml`

     |--`LICENSE`

     |--`params.yaml`

     |--`README.md`

     |--`requirements.txt`

