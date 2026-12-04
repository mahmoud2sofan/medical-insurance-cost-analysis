# Medical Insurance Cost Analysis

A team-based exploratory data analysis (EDA) project using Python, Pandas, NumPy and Matplotlib.

## Research question

Which factors are most associated with higher insurance costs?

## Dataset and methodology

The original dataset contains 1,346 records and eight variables: age, gender, BMI, children, smoker, region, charges and wellness score. After removing duplicates, 1,338 records remain. The notebook covers data understanding, cleaning, univariate analysis, bivariate analysis and factor comparison.

Missing or invalid numeric values were handled using median imputation where appropriate. Missing smoker and region values were labeled unknown. Missing wellness scores were retained.

## Key findings

- Average charges: $16,938.02; median: $15,522.42.
- Smokers have substantially higher average charges than non-smokers.
- Age and BMI have positive correlations with charges; children has almost no linear correlation.
- Smoking status, age and BMI are the three strongest factors in the final comparison.

The final comparison uses 368 complete records and separate measures of variation accounted for. These measures are not additive and do not establish causation. Missing wellness scores (69.43%) and imputation may affect results.

## Project structure

- `insurance_analysis.ipynb`: complete analysis, including outputs
- `data/`: original and cleaned datasets
- `reports/`: project report and presentation
- `visualizations/`: plots exported from the executed notebook
- `requirements.txt`: Python dependencies

## Run locally

From the repository root:

```bash
python -m pip install -r requirements.txt
python -m notebook
```

Open `insurance_analysis.ipynb` and select Restart Kernel and Run All Cells. The notebook recreates the cleaned CSV.

## Team contribution

This is a collaborative university project. All team members participated in cleaning and preprocessing. Analysis was divided across age/gender/BMI, children/smoker/region, and charges/wellness score.

## Publication note

The dataset source and redistribution license have not been verified. Confirm permission to publish the dataset and team materials before making the repository public.
