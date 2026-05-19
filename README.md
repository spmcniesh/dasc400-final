# DASC 400: Data Mining and Machine Learning — Final Project

## Overview
Final project for DASC 400 (Data Mining and Machine Learning) at the University of St. Thomas,
Spring 2026. This project applies four data mining techniques to a combined Spotify and YouTube
dataset of 20,594 tracks to investigate whether audio features can predict streaming performance
and platform preference.

**Research Questions:**
- Can audio features predict Spotify stream count? (Multiple Linear Regression)
- Can audio features classify whether a track is most played on Spotify or YouTube? (Decision Tree)
- Do tracks naturally cluster by audio profile? (K-Means Clustering)
- Can audio features and streaming data predict YouTube view counts? (K-Nearest Neighbors)

**Authors:** Sean McNiesh & Joshua Mburu

## Project Expectations
This project was the final deliverable for DASC 400 and required:
- Applying a minimum of four data mining and machine learning methods to a real dataset
- Written research paper with exploratory data analysis, model results, diagnostics, and conclusions
- Class presentation summarizing methodology and findings for a general audience
- All analysis conducted in JMP (Student Edition)

## Key Findings
- Audio features are statistically significant but weak predictors of streaming success.
  The regression model was significant (F = 138.59, p < .0001) but explained only 6.5% of
  variance in Spotify stream count (R² = 0.065).
- The decision tree achieved 76.2% accuracy but exposed a class imbalance problem — it correctly
  identified only 10 of 4,900 YouTube-dominant tracks (specificity = 0.2%).
- K-means clustering identified four interpretable audio profiles: Mainstream Pop, Acoustic/
  Instrumental, High Speech/Live Feel, and Mid-Energy Acoustic.
- The k-NN model (k = 6) explained 29.4% of variance in YouTube view counts on the validation
  set, the strongest predictive result across all four models.

## Dataset
- **Source:** Kaggle — Spotify & YouTube Combined Dataset
- **Size:** 20,594 tracks, 24 columns (6 categorical, 15 numeric, 3 derived)
- **Key variables:** Danceability, Energy, Valence, Loudness, Tempo, Acousticness, Speechiness,
  Instrumentalness, Liveness, Stream count, Views, Likes, Comments

## Files
- `DataMiningFinalPaper.pdf` — Full written research paper
- `DASC400_PresentationSubmission.pptx` — Class presentation slide deck

## Course Information
- **Course:** DASC 400 — Data Mining and Machine Learning
- **Institution:** University of St. Thomas, St. Paul, MN
- **Semester:** Spring 2026
- **Tools:** JMP Student Edition
