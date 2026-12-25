# Movie Recommendation System

Enter a film you like and get a list of similar ones.

## Example

Typing "iron man" returns Iron Man 2, Iron Man 3, Avengers: Age of Ultron and The Avengers near the top.

## How it works

1. Load 4,803 films.
2. Combine each film's genres, keywords, tagline, cast and director.
3. Turn that text into numbers with TF-IDF.
4. Compare every film using cosine similarity.
5. Match the typed title, allowing for small spelling differences, and list the closest films.

## Run it

Open `Movie_Recommended_System.ipynb` in Google Colab. The dataset is not included: add `movies.csv` and update the file path if needed.

## Next steps

- Leave the chosen film out of its own results.
- Show a clear message when no title matches.
- Add user ratings to improve suggestions.

**Tools:** Python, Pandas, scikit-learn
