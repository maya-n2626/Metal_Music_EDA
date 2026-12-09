# Metal Music Analysis – Exploratory Data Analysis (EDA)

## Project Overview

This project presents an Exploratory Data Analysis (EDA) of musical characteristics across four metal subgenres using the Spotify Tracks Dataset.

The main objective is to investigate musical positivity (valence), energy, and track duration, identify relationships between these variables, and examine differences across metal subgenres.

This project was developed as part of the Introduction to Data Science course at Sapir Academic College.

### Research Questions

1. How does valence differ across the four selected metal subgenres?
2. Is track duration associated with energy in the selected metal tracks?
3. Is energy associated with valence, and does this association differ across the four metal subgenres?

## Dataset Description

**Dataset:** Spotify Tracks Dataset

**Source:** Kaggle

**Dataset link:** [Spotify Tracks Dataset](https://www.kaggle.com/datasets/yashdev01/spotify-tracks-dataset)

The dataset contains information about music tracks, including audio characteristics, track metadata, popularity, and genre classification.

Four metal subgenres were selected for this analysis:

- Heavy Metal
- Death Metal
- Black Metal
- Metalcore

### Dataset Dimensions

| Stage | Observations | Variables |
|---|---:|---:|
| Before cleaning | 4,000 | 22 |
| After cleaning | 3,994 | 20 |

### Main Variables

| Variable | Description |
|---|---|
| energy | Perceived musical intensity and activity, measured between 0 and 1. |
| valence | Musical positivity, measured between 0 and 1. |
| duration_ms | Track duration in milliseconds. |
| track_genre | Musical genre classification. |
| popularity | Track popularity score. |
| tempo | Estimated tempo in beats per minute (BPM). |
| loudness | Overall track loudness in decibels. |
| explicit | Indicates whether a track is labeled as explicit. |
| time_signature | Estimated musical time signature. |
| danceability | How suitable a track is for dancing. |

## Tools and Libraries

The project was developed using Python in Google Colab.

- **Python:** Programming language.
- **Pandas:** Data manipulation, cleaning, and statistical analysis.
- **NumPy:** Numerical operations.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical visualization.
- **Google Colab:** Notebook development and execution.

## Analysis

### 1. Data Understanding

- Examination of dataset structure and dimensions.
- Identification of variable types.
- Initial descriptive statistics.
- Examination of unique values and variable characteristics.

### 2. Data Quality and Cleaning

- Missing value analysis.
- Duplicate detection and removal.
- Identification of redundant columns.
- Examination of suspicious and extreme values.
- Comparison of statistical measures before and after cleaning.

Six duplicate observations and two redundant index columns were removed. Repeated track identifiers associated with different genres were retained.

### 3. Descriptive Statistics

Numerical and categorical variables were examined using:

- Mean and median.
- Minimum, maximum, and range.
- Standard deviation and variance.
- Quartiles and interquartile range (IQR).
- Frequency and relative frequency distributions.
- Histograms, box plots, and count plots.

### 4. Outlier Analysis

Three statistical methods were used to identify track duration outliers:

| Method | Number of Outliers |
|---|---:|
| IQR | 246 |
| Z-score | 55 |
| MAD | 154 |

A total of 55 observations were identified as outliers by all three methods.

Outliers were retained in the main analysis because unusual track durations do not necessarily represent incorrect observations.

### 5. Relationships Between Variables

Relationships between musical characteristics were investigated using:

- Scatter plots.
- Pearson correlation.
- Spearman correlation.
- Box plots across musical genres.
- Stratified correlation analysis.

### 6. Robustness Analysis

The relationship between track duration and energy was examined under two alternative conditions:

- Excluding track duration outliers identified using the IQR method.
- Using Kendall's Tau as an alternative correlation measure.

Both experiments supported the original conclusion of a weak negative association.

### 7. Manual Statistical Calculations

The mean, population variance, and population standard deviation of energy were calculated manually using Python.

The results were compared with the corresponding Pandas calculations to verify the accuracy of the manual implementation.

## Key Findings

### 1. High Energy Does Not Necessarily Indicate High Valence

The relationship between energy and valence was weaker than initially expected.

| Correlation Method | Result |
|---|---:|
| Pearson | 0.0023 |
| Spearman | -0.1762 |

The results indicate an almost nonexistent linear relationship and a weak negative monotonic relationship.

High musical intensity is therefore not necessarily associated with greater musical positivity.

### 2. Valence Differs Across Metal Subgenres

Heavy Metal exhibited the highest median valence, while Black Metal exhibited the lowest.

The observed order of median valence was:

1. Heavy Metal
2. Metalcore
3. Death Metal
4. Black Metal

Heavy Metal also exhibited the widest interquartile range of valence values.

### Valence Distribution Across Metal Subgenres

![Valence Distribution Across Metal Subgenres](figures/valence_by_genre.png)

### 3. The Relationship Between Energy and Valence Differs Across Subgenres

| Metal Subgenre | Pearson | Spearman |
|---|---:|---:|
| Heavy Metal | 0.0821 | -0.0674 |
| Death Metal | -0.0818 | -0.2439 |
| Black Metal | 0.0247 | -0.1469 |
| Metalcore | -0.0027 | -0.1862 |

Death Metal exhibited the strongest negative monotonic association, while Heavy Metal exhibited the weakest.

The overall correlation therefore conceals differences between individual subgenres.

### 4. Track Duration and Energy Exhibit a Weak Negative Association

The Pearson correlation between track duration and energy was -0.1909, while the Spearman correlation was -0.1600.

The original conclusion remained supported after excluding duration outliers and using Kendall's Tau as an alternative correlation measure.

## Practical Recommendation

Music streaming platforms such as Spotify could investigate personalized mood-based recommendation systems that combine multiple musical characteristics with individual listener preferences.

Instead of relying exclusively on a single musical metric, recommendation systems could consider:

- Valence.
- Energy.
- Tempo.
- Preferred music genres.
- Individual listening history.

A track with low musical valence may still generate positive emotions in a listener who enjoys that particular genre.

Additional listener data and user testing would be required to determine whether this approach improves recommendation quality.

## How to Run

1. Download the [Spotify Tracks Dataset](data/spotify-tracks-dataset.csv) from this repository or from the original Kaggle source linked above.
2. 2. Download the `Metal_Genres_EDA (2).ipynb` notebook from this repository.
3. Open [Google Colab](https://colab.research.google.com/).
4. Upload the notebook to Google Colab.
5. Run the notebook from the beginning.
6. Upload the downloaded CSV file when prompted.
7. Execute all remaining cells to reproduce the analysis, statistical calculations, and visualizations.

The required libraries are generally preinstalled in Google Colab. No additional installation is normally required.

## Limitations

- The analysis focuses on only four metal subgenres.
- The findings may not generalize to other musical genres.
- The dataset does not contain direct information about listeners' emotional responses.
- Musical valence does not necessarily represent an individual listener's emotional experience.
- Some tracks appear under multiple genre classifications.
- The dataset does not include a time variable suitable for temporal analysis.
- Statistical significance was not formally tested.
- Correlation does not establish causation.

## Conclusion

This exploratory analysis identified differences in musical positivity across metal subgenres and demonstrated that musical energy is not necessarily associated with higher valence.

The results also highlighted the importance of examining relationships across individual groups rather than relying exclusively on overall statistical measures.

The project demonstrates how data cleaning, descriptive statistics, visualization, correlation analysis, and robustness testing can support evidence-based conclusions and practical recommendations.

