# Part A - AI Use-Case Brief: Smallholder Crop Yield & Drought Risk Prediction

## The Problem
* **What it is:** Unpredictable rainfall patterns and prolonged droughts frequently lead to unexpected crop failures and post-harvest losses.
* **Who it affects:** Smallholder farmers across rural Kenya, agricultural cooperatives, and local food supply chains who rely on rain-fed farming for their livelihoods.

## The Prediction
* **What the AI will do:** Predict the expected maize yield (in kilograms per acre) and classify the likelihood of seasonal crop failure (Low, Medium, or High risk) for individual farms before the planting season ends.

## The Data
* **Data needed:** Historical rainfall and temperature records, soil moisture levels, satellite vegetation imagery (NDVI), planting dates, seed varieties used, and past harvest records.
* **Where it would come from:** Public weather databases (such as the Kenya Meteorological Department), open satellite feeds (Sentinel-2 or NASA Earthdata), and anonymized harvest logs from local agricultural extension officers and farming cooperatives.

## The Paradigm
* **Chosen paradigm:** **Supervised Learning** (specifically **Regression** for estimating exact yield weight, or **Classification** for categorizing drought risk levels).
* **Why:** We have historical records where past weather, soil, and farming inputs are paired with known, labeled harvest outcomes. The model learns from these past seasons to predict outcomes for the current growing season.

## The Risks
* **How it could go wrong or be unfair:** If historical training data comes mostly from large commercial farms or high-rainfall regions, the model will perform poorly for marginalized smallholder farmers in arid and semi-arid lands (ASALs). Inaccurate high-risk scores could also unfairly block smallholder farmers from accessing affordable agricultural loans or crop insurance.
