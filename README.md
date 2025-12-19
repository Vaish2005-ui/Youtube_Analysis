# YouTube Engagement Anomaly Detection

This project analyzes YouTube trending video data to identify unusual or anomalous engagement patterns using Python.

## Overview
The goal of this project is to understand how YouTube videos behave in terms of views, likes, comments, and time-to-trending, and to detect videos that show abnormal engagement using an unsupervised machine learning model.

## Dataset
- Source: Kaggle – YouTube Trending Video Statistics
- Data from multiple regions (US, IN, CA, JP, etc.)
- Includes views, likes, dislikes, comments, publish time, trending date, and metadata

## Key Steps
1. Loaded and combined multiple regional CSV files
2. Cleaned and preprocessed real-world noisy data
3. Engineered engagement-based features such as:
   - Engagement ratio
   - Like rate and comment rate
   - Days until trending
4. Removed duplicate video entries
5. Applied Isolation Forest for anomaly detection
6. Analyzed and visualized anomalous vs normal videos

## Techniques & Tools
- Python
- Pandas, NumPy
- Matplotlib, Plotly
- scikit-learn (Isolation Forest)

## Results
- Identified videos with unusually high or low engagement
- Analyzed regional and engagement-based behavior patterns
- Gained insights into how viral and suspicious videos differ from normal ones

## Notes
- Raw datasets are not included in this repository
- Analysis is primarily done in a Jupyter Notebook for learning and exploration

## Author
Vaishnavi Falle
