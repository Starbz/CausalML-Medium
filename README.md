# Synthetic data for uplift modeling

[Run the notebook](01_uplift_model_with_causalML.ipynb) to generate 10,000 observations with eight features each. CausalML also returns outcomes, treatment flags, individual treatment effects, expected outcomes and treatment probabilities. The notebook stops before model fitting or evaluation.

## Run locally

Create and activate a Python 3.12 virtual environment. From the repository root, run these commands.

```sh
python -m pip install -r requirements.txt
python -m jupyter nbconvert --to notebook --execute 01_uplift_model_with_causalML.ipynb --output executed
```

Open `executed.ipynb` to see the result. The last cell checks all six array shapes and displays `(10000, 8)` for the feature matrix.

## Related articles in Towards Data Science (2024)

- [From Insights to Impact: Leveraging Data Science to Maximize Customer Value](https://towardsdatascience.com/from-insights-to-impact-leveraging-data-science-to-maximize-customer-value-9c9af354e192/)
- [Causal Machine Learning for Customer Retention: A Practical Guide with Python](https://medium.com/data-science/causal-machine-learning-for-customer-retention-a-practical-guide-with-python-6bd959b25741)
