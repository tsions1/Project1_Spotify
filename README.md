# DS 4320 Project 1: Spotify Song Popularity

## Executive Summary
This project analyzes Spotify track data to understand how audio features such as danceability, energy, and tempo relate to song popularity. The project includes a relational dataset, analysis pipeline, and visualizations.

## Name - Tsion Sahle

## NetID - cnb8jw

## DOI - https://github.com/tsions1/Project1_Spotify

## Press Release - [Press Release](press_release/press_release.md)

## Data - [Data Folder](data/)

## Pipeline - [Analysis code](pipeline/)

## License - [MIT License](LICENSE)



## Problem Definition

### General Problem
Understanding what factors contribute to a song’s popularity.

### Specific Problem
Analyzing how audio features such as danceability, energy, and tempo relate to song popularity.

### Rationale
The general problem is broad, as popularity can be influenced by many factors such as artist reputation, marketing, and listener preferences. To make the analysis more specific, it was refined to focus on measurable audio features such as danceability, energy, and tempo, which are included in the dataset. This allows for a clearer and more focused analysis of how song characteristics relate to popularity.

### Motivation
Artists, producers, and music labels are constantly trying to understand what makes a song appealing to listeners. While popularity is often influenced by trends and promotion, the underlying characteristics of a song may also have an important effect. By analyzing features such as danceability, energy, and tempo, this project aims to provide insights into what contributes to a song’s success and whether certain musical traits are associated with higher popularity.
### Press Release

**Headline:** What Makes a Song Popular? The Role of Danceability and Tempo  
[View Full Press Release](press_release/press_release.md)

## Domain Exposition

### Terminology

| Term | Definition |
|------|-----------|
| Danceability | How suitable a song is for dancing based on rhythm and tempo |
| Energy | Intensity and activity level of a song |
| Popularity | A score representing how popular a song is on Spotify |
| Tempo | Speed of the song (beats per minute) |
| Audio Features | Quantitative characteristics extracted from songs such as danceability, energy, and tempo |

### Domain

This project lies in the domain of music analytics, where data is utilized to understand listener behavior and song characteristics. Streaming platforms, such as Spotify, use audio features and user interaction data to recommend music and measure popularity. By analyzing relationships between these features and popularity, this project explores how data can be used to understand trends in music preferences and give artists an insight.

### Background Reading

- Music Popularity and Audio Features  
  [Article link](https://pmc.ncbi.nlm.nih.gov/articles/PMC12453869/)

- Effects of Music Tempo on Behavior  
  [Article link](https://pmc.ncbi.nlm.nih.gov/articles/PMC10497766/)

- Predicting Music Popularity  
  [Article link](https://arxiv.org/abs/2108.02370)

- Why Songs Make People Want to Dance  
  [Article link](https://www.scientificamerican.com/article/why-some-songs-makes-everyone-want-to-dance/)

- Music Popularity Analysis (Thesis)  
  [Article link](https://essay.utwente.nl/fileshare/file/75422/NIJKAMP_BA_IBA.pdf)

### Table

| Title | Brief Description | Link |
|------|------------------|------|
| Music Popularity and Audio Features | Examines how song characteristics relate to popularity | https://pmc.ncbi.nlm.nih.gov/articles/PMC12453869/ |
| Effects of Music Tempo on Behavior | Shows how tempo influences emotional response and behavior | https://pmc.ncbi.nlm.nih.gov/articles/PMC10497766/ |
| Predicting Music Popularity | Uses data to analyze factors influencing song success | https://arxiv.org/abs/2108.02370 |
| Why Songs Make People Want to Dance | Explains how rhythm and tempo affect listener response | https://www.scientificamerican.com/article/why-some-songs-makes-everyone-want-to-dance/ |
| Music Popularity Analysis (Thesis) | Explores relationships between music features and popularity | https://essay.utwente.nl/fileshare/file/75422/NIJKAMP_BA_IBA.pdf |

## Data Creation

### Provenance

The dataset was obtained from a Spotify tracks dataset containing song metadata, audio features, and popularity scores. The data was provided in CSV format and includes variables such as track name, artist, danceability, energy, tempo, and popularity. The dataset was stored locally and used for transformation and analysis.

### Code Table

| File | Description | Link |
|------|------------|------|
| spotify_pipeline.ipynb | Loads data, transforms it, creates relational tables, and performs analysis | [Pipeline](pipeline/spotify_pipeline.ipynb) |

### Bias Identification

The dataset may contain bias because it only includes songs available on Spotify, which may not represent all music or artists equally. Popularity scores can also be influenced by external factors such as artist reputation, marketing, and current trends rather than just audio features.

### Bias Mitigation

Bias can be reduced by focusing on overall trends across many songs rather than individual cases. Additionally, consistent data collection methods and clearly defined variables help improve reliability. It is also important to recognize that popularity is influenced by multiple factors beyond the features included in the dataset.

### Rationale

Danceability, energy, and tempo were selected because they are key audio features that may influence listener engagement. The dataset was structured into multiple relational tables to simplify analysis, improve organization, and support efficient querying.