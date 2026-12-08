# Movies & Shows — Data Analysis with pandas

My first data project: cleaning and exploring a dataset of movies and TV shows, with actors, genres and IMDb scores.

## What I did
- Loaded the data with pandas and inspected its structure with `.info()`
- Cleaned inconsistent column names (whitespace, capitalization) with `.rename()`
- Fixed a name corrupted by an encoding error (`In??s Prieto` → `Ines Prieto`) using `.loc[]`
- Filtered the data to find every title an actor appeared in and all movies rated above 9.0
- Wrote reusable functions:
  - `get_unique_top_movies(min_score)`: unique movies above a score threshold
  - `get_top_movies_from_decade(decade_start, min_score)`: best movies from a given decade
  - `get_actors_for_title(title)`: all actors in a movie or show, as one string
  - `categorize_imdb_score(title)`: labels a title *Excellent / Good / Average / Low*

## Example results
- Top movies from the 1990s with a high IMDb score: *GoodFellas, Se7en, Forrest Gump, Léon: The Professional*
- `categorize_imdb_score("Taxi Driver")` → **Good**

## How to run
```bash
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
The notebook expects the data at `/datasets/movies_and_shows.csv`. The data belongs to TripleTen, so it isn't included here.

## Tools
Python, pandas, Jupyter Notebook

## Files
- `requirements.txt`: Python packages needed
- `notebook.ipynb`: the full analysis

---
*Completed as part of the TripleTen bootcamp. The dataset was provided by TripleTen and is not included in this repository.*
