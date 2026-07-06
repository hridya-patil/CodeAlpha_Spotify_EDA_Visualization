# Spotify Tracks: EDA \& Data Visualization

## Overview

Exploratory data analysis and visualization of 114,000 Spotify tracks to understand
what actually drives song popularity — audio characteristics or genre/context.

## Dataset

* Source: Spotify Tracks Dataset (Kaggle)
* 113,549 tracks after cleaning (1 row with missing values and 450 duplicates removed)
* 20 features including popularity, danceability, energy, tempo, valence, and genre

## Key Findings

1. **Audio features barely affect popularity.** Correlations between popularity and
features like danceability, energy, and tempo all fall between -0.09 and 0.05 —
essentially no linear relationship.
2. **Genre matters far more.** Average popularity swings by 50+ points across genres
— pop-film tops the list (\~59), while genres like iranian and romance average
under 4.
3. **Explicit tracks are slightly more popular** on average (36.5 vs 33.0 for non-explicit).
4. **The dataset has a long-tail distribution** — nearly 14% of tracks have a
popularity score of 0, while a small number of hits pull the average up.
5. Audio features correlate strongly with *each other* — energy and loudness (0.76),
energy and acousticness (-0.73) — even though none of them predict popularity well.

## Visualizations

* Distribution of song popularity (histogram)
* Top 15 genres by average popularity (bar chart)
* Correlation heatmap of audio features

## Tools Used

Python, pandas, matplotlib, seaborn, Jupyter Notebook

## Conclusion

Popularity on Spotify appears to be driven more by genre, cultural context, and
possibly marketing/promotion than by the acoustic properties of a track itself.

