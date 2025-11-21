# 🛵 Smart "Just-in-Time" Food Dispatch System

This project uses Machine Learning to solve a common logistics problem: optimizing the timing of food delivery driver dispatch to minimize wait times and ensure fresh food.

## 🎯 The Problem
Traditional dispatch systems are inefficient:
1.  **Drivers wait too long:** Arriving before the food is prepared.
2.  **Food gets cold:** Arriving long after the food is packed.

## 💡 The Solution
We built a dual-model AI system:
1.  **Proactive (Hotspot Detection):** Uses **K-Means Clustering** to identify high-demand zones and position drivers nearby before orders are placed.
2.  **Reactive (Prep-Time Prediction):** Uses a **Decision Tree Regressor** to predict the exact preparation time of a restaurant based on traffic, weather, and time of day.

## 🛠️ Tech Stack
* **Python**
* **Pandas** (Data Manipulation)
* **Scikit-Learn** (K-Means, Decision Tree)
* **Matplotlib** (Visualization)

## 📊 Results
* **Hotspots Identified:** 3 Major demand clusters found in the city.
* **Prediction Accuracy:** The model predicts restaurant prep time with a Mean Absolute Error (MAE) of **~3.5 minutes**.
* **Outcome:** The simulated "Smart Dispatch" logic successfully assigns drivers to arrive "Just-in-Time," significantly reducing idle wait times compared to standard dispatching.

## 📂 Files
* `Assignment3.ipynb`: The complete Jupyter Notebook containing data cleaning, model training, and the simulation logic.
* `Zomato Dataset.csv`: The dataset used for training.
