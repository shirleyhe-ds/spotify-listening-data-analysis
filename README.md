# Billboard Hot 100 Music Data Analysis

An exploratory data analysis project using R to investigate trends, artist performance, and chart behavior within the Billboard Hot 100 dataset.

---

## Project Overview

Music streaming and chart performance generate large amounts of data that can reveal patterns in artist popularity, song success, and listener behavior.

In this project, I used R to clean, transform, and analyze Billboard Hot 100 chart data. The analysis focuses on understanding chart positions, artist performance, and song popularity through data wrangling and visualization.

---

## Objective

Explore trends in Billboard Hot 100 chart data and identify patterns related to:

- Song performance
- Artist popularity
- Chart rankings
- Music industry trends

---

## Dataset

The dataset contains Billboard Hot 100 chart records, including:

- Song Title
- Performer
- Chart Date
- Chart Debut Date
- Chart Position
- Peak Position
- Worst Position

### Dataset Features

| Variable | Description |
|-----------|-------------|
| song | Song title |
| performer | Artist name |
| chart_date | Weekly chart date |
| chart_debut | Date first appearing on chart |
| chart_position | Current chart ranking |
| peak_position | Best chart ranking achieved |
| worst_position | Lowest chart ranking recorded |

---

## Technologies Used

### Programming Language

- R

### Libraries

- dplyr
- ggplot2

---

## Methodology

### 1. Data Cleaning

- Examined dataset structure
- Converted variables to appropriate data types
- Checked for missing values
- Processed date variables

### 2. Data Wrangling

Used dplyr functions to:

- Filter records
- Select relevant variables
- Sort observations
- Group data by songs and artists
- Calculate summary statistics

### 3. Exploratory Data Analysis (EDA)

Analyzed:

- Artist performance trends
- Average chart positions
- Song popularity metrics
- Distribution of chart rankings

### 4. Artist Analysis

Investigated individual artists by:

- Filtering artist-specific records
- Measuring chart performance
- Comparing song success across releases

### Example Analysis

- Ariana Grande song chart performance
- Average chart ranking of specific songs
- Artist-level summary statistics

---

## Key Analyses

### Song Performance

Calculated average chart positions for individual songs and evaluated long-term chart success.

### Artist Performance

Grouped records by performer to analyze:

- Number of charting songs
- Average ranking performance
- Popularity trends

### Ranking Trends

Examined relationships between:

- Peak position
- Worst position
- Overall chart performance

---

## Visualizations

### Artist Performance Visualization

The project includes visualizations created using ggplot2 to illustrate artist chart performance and ranking trends.

Example:

```r
ggplot(data, aes(x, y)) +
  geom_col()
```

Potential visualizations include:

- Bar Charts
- Ranking Comparisons
- Artist Performance Summaries
- Song Popularity Analysis

---

## Project Structure

```text
billboard-hot100-analysis/
│
├── Shirley Notebook.Rmd
├── README.md
└── Hot 100.csv
```

---

## Key Findings

- Certain artists consistently achieve stronger chart performance than others.
- Peak chart position provides a useful measure of song success.
- Grouping and aggregation techniques reveal trends that are difficult to identify from raw chart data.
- Data visualization improves the interpretation of artist and song performance metrics.

---

## Future Improvements

- Analyze trends over time
- Incorporate Spotify streaming data
- Compare genres and artist categories
- Build predictive models for chart success
- Create interactive dashboards using Shiny

---

## Author

Maya, Shirley
