# How much value does a used car keep?

Machine Learning final project, DIS Stockholm, Fall 2026: Claire Carroll, Ben Parrack, Caitlin Brogden.

We predict a used car's **value retention ratio**: its advertised price divided by the entry-level new price of the same model in the year it was registered. It's a regression problem on 223,064 UK used-car adverts from the [DVM-CAR dataset](https://deepvisualmarketing.github.io/) (Huang et al., 2022). We model it in log, because cars lose a roughly constant percentage of their value each year.

The main question we tried to answer is whether we can predict this for a car model the model has **never seen**. So train, validation and test never share a car model.

Proposal: [Google Doc (view only)](https://docs.google.com/document/d/1s15pZi5cLb2GOl4LVGZxnm_1rtAuXFJo37_QhaX5ygs/edit?usp=sharing)

Final presentation: [Google Slides (view only)](https://docs.google.com/presentation/d/1txn4_abbOLGzqkiXDUC9wxkzvXcIH5QTiZIwKsouKn4/edit?usp=sharing)

## Setup

You need Python 3.12+.

```bash
git clone https://github.com/benparrack/ml-final-proj.git
cd ml-final-proj
python3 -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

## Data

The data isn't in the repo. Download the tables from [figshare](https://figshare.com/articles/figure/DVM-CAR_Dataset/19586296/2) (version 2) and put the CSVs in a `data/` folder at the top of the repo. The notebooks need `Ad_table (extra).csv` and `Price_table.csv`. Everything else in `data/` is created by the notebooks.

## Run

```bash
jupyter lab
```

Then open the notebooks in `notebooks/` and run them in this order (Run All):

1. **`Data_Cleaning.ipynb`**: cleans the adverts, joins each one to its new price, builds the target, does the EDA, and splits by car model. It saves `data/cars_clean.csv` (used for plots) and `data/train.csv` / `data/test.csv` (scaled and encoded, 96 features). Takes about a minute.
2. **`Data_Training.ipynb`**: baseline, Ridge, Lasso, Random Forest, Gradient Boosting and SVR, tuned with grouped cross-validation. Then the model comparison, overfitting check and result plots. The tuning cells are slow, so give it a while. SVR is tuned on a 10,000-row sample because the full grid would have taken days.

`Proposal.ipynb` is the notebook from our proposal (first look at the data and the target). The other two don't need it.

## Results

Test set: 50,022 adverts from 117 car models that none of the models saw during training. RMSE and MAE are on log retention.

| Model | RMSE | MAE | R² |
|---|---|---|---|
| **Gradient Boosting (chosen)** | **0.230** | **0.166** | **0.892** |
| SVR (10k-row sample) | 0.228 | 0.167 | 0.894 |
| Lasso | 0.236 | 0.171 | 0.886 |
| Random Forest (tuned) | 0.238 | 0.172 | 0.884 |
| Random Forest | 0.240 | 0.173 | 0.882 |
| Ridge | 0.241 | 0.176 | 0.881 |
| Boosting on age + mileage only | 0.296 | 0.208 | 0.821 |
| Mean baseline | 0.702 | 0.562 | -0.009 |

- We picked Gradient Boosting because it was best on the **validation** set (RMSE 0.249). SVR is 0.002 better on test, but that's within the noise, and picking on test would be cheating.
- Every model beats the mean baseline by about 67 %. The fairer comparison is boosting on just age and mileage: our model is 22 % better than that.
- In price terms, the median error is 12 %, and 72 % of test cars are within ±20 %. Near-identical adverts (same model, year, engine, gearbox, mileage within 10k) already differ by a median of about 7 %, so no model using these columns could get close to zero.
- The model works well for cars under 6 years old (about 10 % median error) and worst for cars over 10 (about 20 %). Older cars' prices depend on condition, which isn't in the data.
- Age and mileage make up about 90 % of Gradient Boosting's feature importance. All the tuned models end up within 0.01 RMSE of each other, so better data would help more than a fancier model.

**Limitations:** asking prices, not sale prices. Almost all adverts (94 %) are from 2018 in the UK. We used the entry-level new price, so about 10 % of cars have retention above 1. We only used one grouped split, so there are no error bars.

## Edits

For us (the team). In the .venv terminal:

```bash
git status                          # check what changed before you commit
git switch -c my-branch-name        # new branch (your uncommitted changes come with you)
git add -A                          # or: git add <path of the files you changed>
git commit -m "Short description of what you changed"
git pull origin main                # bring in teammates' latest main
git push -u origin my-branch-name   # create the branch on GitHub
```

For all new changes, we create a new branch to avoid merge issues (replace `my-branch-name` with your own) and push to it. Then open a pull request on GitHub, check it for merge conflicts, and either fix them together or merge.

## Project checklist

Clearly defined the problem (classification, regression, clustering, forecasting, etc.)
- [x] Specified the target variable
- [x] Identified key evaluation metrics (RMSE, MAE, R² on log retention)
- [x] Described the success criteria and what "good performance" means
- [x] Outlined assumptions and constraints (data limits, cost, fairness, real-time needs)
- [x] Found relevant literature on similar datasets and explored the approach
- [x] Discovered a novel approach to the dataset / problem

Explored the dataset (shape, types, distributions)
- [x] Identified data quality issues
- [x] Examined class balance (not needed: it's regression, and we log the target instead)
- [x] Investigated feature correlations or interactions
- [x] Visualized the data (histograms, boxplots, scatter, heatmap)
- [x] Handled missing values, outliers, and noise
- [x] Standardisation of numerical features
- [x] Encoding categorical variables
- [x] Feature engineering / dimensionality reduction (age feature, log1p on skewed features, PCA tested for SVR)
- [x] Time series-specific pre-processing (not applicable: the data is basically one 2018 snapshot)
- [x] Image / text data processing (not applicable: we didn't use the car photos)

Created train / test / validation splits (grouped by car model)
- [x] Implemented at least one simple baseline (mean predictor, plus boosting on age + mileage)
- [x] Compared performance of more complex models against the baseline
- [x] Tuned hyperparameters (GridSearch, RandomSearch)
- [x] Ensured reproducibility (random seeds, consistent preprocessing)
- [x] Evaluated using appropriate metrics for the task
- [x] Checked for overfitting/underfitting
- [x] Interpreted and visualised results (residuals, predicted vs actual, feature importance)
- [x] Noted limitations and future improvements
- [x] Compared results to previous work / research / state-of-the-art

## References

- **Dataset:** Huang, J., Chen, B., Luo, L., Yue, S., Ounis, I. (2022). DVM-CAR: A large-scale automotive dataset for visual marketing research and applications. IEEE Big Data 2022. Data: figshare, v2. Large and well documented, but UK-only asking prices from one scrape.
- Jia et al. (2026). VT-Bench, ICML. Images added almost nothing over strong tabular boosting, which supports our tabular-only choice. **Recommended reading.**
- Du et al. (2024). TIP: Tabular-Image Pre-training, ECCV. Uses DVM-CAR as a benchmark, but for car-model classification, not price.
- Abu Ghareebaih, Y. (2025). Car Price Prediction Using ML: Analyzing the DVM-CAR Dataset. MS thesis, ETSU. Same data and a price target; full results not openly available, so we can't compare numbers.
- Huang, D. (2025). Predicted Used Car Price in the UK Using Linear Regression and ML Models. IAMPA, SciTePress, pp. 534–540. RF R² 0.87 on 3,685 Kaggle cars with a random split; different data, smaller and easier.
- Pedregosa et al. (2011). Scikit-learn: Machine Learning in Python. JMLR 12. All models, pipelines and CV.

AI use: We used Claude to help debug code, review notebooks, and draft slide text. All numbers come from our notebooks and were checked by us. 
