| Name | Data Type | Description | Example |
|------|----------|-------------|--------|
| track_id | string | Unique identifier for each track | 7GhIk7Il098yCjg4BQjzvb |
| track_name | string | Name of the song | Blinding Lights |
| artists | string | Artist name | The Weeknd |
| danceability | float | How suitable a song is for dancing (0–1) | 0.80 |
| energy | float | Measure of intensity and activity | 0.65 |
| tempo | float | Speed of the song in beats per minute | 120.5 |
| popularity | int | Popularity score (0–100) | 85 |

## Uncertainty for Numerical Features
Danceability, tempo, and popularity are numerical features that may contain some uncertainty. Spotify uses algorithms to estimate audio attributes, and popularity can change over time as listening behavior changes. In addition, changes in how streams are counted or measured may affect these values, so they should be interpreted as estimates rather than exact measurements.
