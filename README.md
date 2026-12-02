# Grouping Netflix TV Shows with Clustering

Unsupervised learning project: grouping about 2,400 TV shows from a public Netflix catalogue snapshot into natural groups, using only numbers (no genre labels).

## Questions
1. Do the TV shows fall into a few natural groups?
2. How many groups make sense, and what are they?
3. Do two different methods agree, and which groups can be trusted?

## Data
- Public snapshot of the Netflix catalogue (`netflix_titles.csv`), 7,787 titles
- TV shows only: 2,410, of which 2,408 have an age rating
- It lists what was available, not what anyone watched. It is not what Netflix uses internally.

## Features (5 columns)
| Feature | Meaning |
|---|---|
| `seasons` | Number of seasons |
| `release_year` | Year released |
| `maturity` | Age level: 0 = kids, 1 = parental guidance, 2 = teens, 3 = adults |
| `n_genres` | Number of genre tags |
| `n_countries` | Number of countries |

Genre tags were never used to build the groups. The "Kids' TV" tag was used only afterwards to help name them.

## Methods
- **Scaling:** `StandardScaler`, shown to matter because unscaled K-Means is dominated by `release_year`
- **K-Means** (`k = 4`, `n_init=10`, `random_state=42`), with the elbow method for k = 1 to 8
- **Hierarchical clustering** (Ward linkage): a dendrogram on a 40-show sample, then `AgglomerativeClustering` on all shows
- **Comparison:** cross-table of K-Means vs hierarchical groups
- **Sensitivity check:** K-Means re-run without `n_countries`

## Key results (k = 4)
- K-Means group sizes: 1,586 / 596 / 160 / 66
- Elbow: no sharp corner, so the choice of k is a judgement
- One group is clearly separate in both methods: the small group of shows with about 3.5 countries (65 of 66 shows match)
- The largest adult group is fuzzy: hierarchical clustering splits it differently (454 of its 1,586 shows land elsewhere)
- Dropping `n_countries` changed the group sizes very little (1,594 / 593 / 162 / 59)

## Limitations
- Groups come from five numbers only, so they say nothing about what viewers watch or enjoy
- The number of groups is a choice, not a fact, and these are not "true" categories

## Tools
Python, pandas, NumPy, scikit-learn, SciPy, Matplotlib (Google Colab)

## Run it
1. Open the notebook in Google Colab
2. Upload `netflix_titles.csv` to the Colab files panel
3. Run all cells from top to bottom

Notebook: `your-notebook-name.ipynb`# netflix-tv-show-clustering
