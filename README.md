# Stack Overflow in the cloud

Assignment 1 (Data Analytics) for CA675 Cloud Technologies. It takes highly viewed Stack Overflow posts, loads them onto a Google Cloud cluster and asks who the top users are and what they write about.

## How it works

1. **Extract.** Four SQL queries on the Stack Exchange Data Explorer, each for up to 50,000 of the most viewed posts.
2. **Clean.** pandas drops unused columns and strips HTML and punctuation from the post text.
3. **Load and query.** The data goes into a Hive table on a three-node Dataproc cluster.
4. **Analyse.** TF-IDF finds the ten most distinctive terms for each of the ten top-scoring users.

## What it found

- **Top post by score:** "Why is processing a sorted array faster than processing an unsorted array?", with 25,933
- **Users in the dataset who mentioned "cloud":** 321
- **Most common thread:** "python" is among the most distinctive terms for six of the ten top users

## Files

| File | What it is |
|---|---|
| `Data_extraction_SQL.txt` | The four extraction queries |
| `data_clean.ipynb` | Cleaning in pandas |
| `HiveQueries.txt` | Table set-up and the Hive queries |
| `TF_Idf.ipynb`, `tf-idf.pdf` | The TF-IDF analysis, as a notebook and as a PDF |
| `Dataset.txt` | Link to the datasets |
| `CA675_Screenshoots/` | Screenshots of each step |

The cluster was a temporary one for the 2021 assignment, so `TF_Idf.ipynb` won't connect to it now. The PDF shows the full output.
