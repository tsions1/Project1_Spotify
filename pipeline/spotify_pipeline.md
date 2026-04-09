## Data Loading 


```python
# 1. Load data
import pandas as pd
df = pd.read_csv("../data/spotify-tracks-dataset.csv")
```

The dataset was loaded from a CSV file, originally from Kaggle, containing Spotify track information, including audio features and popularity.

## Data Transform 


```python
# select relevant columns
df = df[[
    "track_id",
    "track_name",
    "artists",
    "danceability",
    "energy",
    "tempo",
    "popularity"
]]

# remove duplicates
df = df.drop_duplicates()

# drop missing values
df = df.dropna()
```

The dataset was cleaned by selecting relevant columns, removing duplicates, and handling missing values to ensure consistency and accuracy.

## Table Creation


```python
# create tables
songs = df[["track_id", "track_name", "artists"]]

artists = df[["artists"]].drop_duplicates().reset_index(drop=True)
artists["artist_id"] = artists.index

features = df[["track_id", "danceability", "energy", "tempo"]]

popularity = df[["track_id", "popularity"]]

```


```python
# Save tables
songs.to_csv("../data/songs.csv", index=False)
artists.to_csv("../data/artists.csv", index=False)
features.to_csv("../data/features.csv", index=False)
popularity.to_csv("../data/popularity.csv", index=False)
```

The dataset was split into multiple relational tables, including songs, artists, audio features, and popularity, to support structured analysis.

## DuckDB Integration


```python
import duckdb

con = duckdb.connect("../data/spotify.duckdb")

con.execute("CREATE OR REPLACE TABLE songs AS SELECT * FROM read_csv_auto('../data/songs.csv')")
con.execute("CREATE OR REPLACE TABLE artists AS SELECT * FROM read_csv_auto('../data/artists.csv')")
con.execute("CREATE OR REPLACE TABLE features AS SELECT * FROM read_csv_auto('../data/features.csv')")
con.execute("CREATE OR REPLACE TABLE popularity AS SELECT * FROM read_csv_auto('../data/popularity.csv')")
```




    <_duckdb.DuckDBPyConnection at 0x1286fdbb0>



The tables were loaded into DuckDB to enable efficient querying and analysis using SQL

## SQL Queries


```python
con.execute("""
SELECT *
FROM songs
LIMIT 5
""").fetchdf()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>track_id</th>
      <th>track_name</th>
      <th>artists</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>5SuOikwiRyPMVoIQDJUgSV</td>
      <td>Comedy</td>
      <td>Gen Hoshino</td>
    </tr>
    <tr>
      <th>1</th>
      <td>4qPNDBW1i3p13qLCt0Ki3A</td>
      <td>Ghost - Acoustic</td>
      <td>Ben Woodward</td>
    </tr>
    <tr>
      <th>2</th>
      <td>1iJBSr7s7jYXzM8EGcbK5b</td>
      <td>To Begin Again</td>
      <td>Ingrid Michaelson;ZAYN</td>
    </tr>
    <tr>
      <th>3</th>
      <td>6lfxq3CG4xtTiEg7opyCyx</td>
      <td>Can't Help Falling In Love</td>
      <td>Kina Grannis</td>
    </tr>
    <tr>
      <th>4</th>
      <td>5vjLSffimiIP26QG5WcN2K</td>
      <td>Hold On</td>
      <td>Chord Overstreet</td>
    </tr>
  </tbody>
</table>
</div>




```python
con.execute("""
SELECT s.track_name, f.danceability, f.energy, p.popularity
FROM songs s
JOIN features f ON s.track_id = f.track_id
JOIN popularity p ON s.track_id = p.track_id
LIMIT 10
""").fetchdf()
```




<div>
<style scoped>
    .dataframe tbody tr th:only-of-type {
        vertical-align: middle;
    }

    .dataframe tbody tr th {
        vertical-align: top;
    }

    .dataframe thead th {
        text-align: right;
    }
</style>
<table border="1" class="dataframe">
  <thead>
    <tr style="text-align: right;">
      <th></th>
      <th>track_name</th>
      <th>danceability</th>
      <th>energy</th>
      <th>popularity</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <th>0</th>
      <td>Comedy</td>
      <td>0.676</td>
      <td>0.4610</td>
      <td>73</td>
    </tr>
    <tr>
      <th>1</th>
      <td>Ghost - Acoustic</td>
      <td>0.420</td>
      <td>0.1660</td>
      <td>55</td>
    </tr>
    <tr>
      <th>2</th>
      <td>To Begin Again</td>
      <td>0.438</td>
      <td>0.3590</td>
      <td>57</td>
    </tr>
    <tr>
      <th>3</th>
      <td>Can't Help Falling In Love</td>
      <td>0.266</td>
      <td>0.0596</td>
      <td>71</td>
    </tr>
    <tr>
      <th>4</th>
      <td>Hold On</td>
      <td>0.618</td>
      <td>0.4430</td>
      <td>82</td>
    </tr>
    <tr>
      <th>5</th>
      <td>Days I Will Remember</td>
      <td>0.688</td>
      <td>0.4810</td>
      <td>58</td>
    </tr>
    <tr>
      <th>6</th>
      <td>Say Something</td>
      <td>0.407</td>
      <td>0.1470</td>
      <td>74</td>
    </tr>
    <tr>
      <th>7</th>
      <td>I'm Yours</td>
      <td>0.703</td>
      <td>0.4440</td>
      <td>80</td>
    </tr>
    <tr>
      <th>8</th>
      <td>Lucky</td>
      <td>0.625</td>
      <td>0.4140</td>
      <td>74</td>
    </tr>
    <tr>
      <th>9</th>
      <td>Hunger</td>
      <td>0.442</td>
      <td>0.6320</td>
      <td>56</td>
    </tr>
  </tbody>
</table>
</div>



SQL queries were used to join the relational tables and explore relationships between song features and popularity

## Model


```python
from sklearn.linear_model import LinearRegression, Ridge

# features (X) and target (y)
X = features[["danceability", "energy", "tempo"]]
y = popularity["popularity"]

# train model
model = Ridge(alpha=1.0)
model.fit(X, y)

# print coefficients
print("Coefficients:", model.coef_)
print("Intercept:", model.intercept_)
```

    Coefficients: [7.45298802e+00 1.31611183e-01 5.14118519e-03]
    Intercept: 28.328556327401063


A ridge regression model was used to analyze how audio features such as danceability, energy, and tempo relate to song popularity. The model coefficients indicate that danceability has the strongest positive relationship with popularity, while energy has a very small positive effect and tempo has minimal impact. The intercept suggests a baseline popularity level when all features are zero.

## Visualization


```python
merged = features.merge(popularity, on="track_id")

X = merged[["danceability", "energy", "tempo"]]
y = merged["popularity"]
```

### Scatter Plot with Trend Line


```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.regplot(
    x="danceability",
    y="popularity",
    data=merged,
    scatter_kws={"alpha": 0.2},
    line_kws={"color": "red"}
)
plt.title("Danceability vs Popularity with Trend Line")
plt.show()
```


    
![png](spotify_pipeline_files/spotify_pipeline_23_0.png)
    


### Average Popularity by Danceability (Binned)


```python
merged["dance_bin"] = merged["danceability"].round(1)

avg_pop = merged.groupby("dance_bin")["popularity"].mean()

avg_pop.plot(marker='o')
plt.xlabel("Danceability (binned)")
plt.ylabel("Average Popularity")
plt.title("Average Popularity by Danceability")
plt.show()
```


    
![png](spotify_pipeline_files/spotify_pipeline_25_0.png)
    


The scatter plot shows a weak and highly variable relationship between danceability and popularity, with a nearly flat trend line. To better understand the pattern, the data was grouped into bins, revealing that popularity increases at moderate levels of danceability before declining at higher levels. This suggests that while danceability has some influence, it is not a strong or consistent predictor of song popularity.
