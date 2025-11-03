# URL Classification Project with Feature Selection

This project focuses on analyzing and classifying URLs using machine learning techniques, with a special emphasis on feature selection and model comparison. The project uses both a complete dataset and a feature-selected dataset to evaluate the performance of various machine learning models.

## Project Structure

```
├── dataset.csv              # Original dataset with all features
├── dataset_filtrado.csv    # Filtered dataset after feature selection
├── featurewiz.ipynb       # Feature selection notebook using FeatureWiz
├── dataset_completo.ipynb # Analysis using the complete dataset
├── dataset_filtrado.ipynb # Analysis using the filtered dataset
└── comparacao.ipynb       # Comparison of model performances
```

## Features

The original dataset contains 31 features related to URL characteristics, which include:
- URL structure (length, domain, subdomains)
- Security indicators (SSL certificates, HTTPS)
- Domain information (age, DNS records)
- Traffic and reputation metrics (web traffic, page rank, Google index)
- HTML and JavaScript elements (iframes, right-click behavior, pop-ups)

After feature selection using FeatureWiz, the dataset was reduced to 17 key features while maintaining model performance.

## Feature Selection

The `featurewiz.ipynb` notebook implements feature selection using the FeatureWiz library with:
- Correlation limit of 0.7
- SULOV (Searching for Uncorrelated List Of Variables) method
- Recursive feature selection

Key selected features include:
- SSL certificate status
- URL anchor information
- Web traffic metrics
- Domain prefix/suffix
- Link characteristics
- Domain age and registration

## Model Comparison

The project compares several machine learning models including:
- Extreme Gradient Boosting (XGBoost)
- Random Forest Classifier
- Extra Trees Classifier
- Light Gradient Boosting Machine (LightGBM)
- Decision Tree Classifier
- Ensemble Methods (Stacking, Voting)

Models were evaluated using metrics such as:
- F1 Score
- Accuracy
- Precision
- Recall
- Training Time

## Results

The comparison between the complete dataset and the filtered dataset shows that:
- Both datasets achieve high F1 scores (>0.95)
- The filtered dataset maintains competitive performance with fewer features
- Stacking Classifier achieved the best performance on the filtered dataset (F1 ≈ 0.965)
- Training times were generally reduced with the filtered dataset

## Dependencies

- Python 3.10
- pandas
- scikit-learn
- featurewiz
- xgboost
- lightgbm
- matplotlib
- PyCaret (for model comparison and evaluation)

## Usage

1. Start with `featurewiz.ipynb` to understand the feature selection process
2. Run `dataset_completo.ipynb` for analysis with all features
3. Run `dataset_filtrado.ipynb` for analysis with selected features
4. Use `comparacao.ipynb` to see the comparative analysis of both approaches

## Conclusions

The project demonstrates that effective feature selection can maintain high model performance while reducing computational complexity and improving model interpretability. The filtered dataset with 17 features performs comparably to the complete dataset with 31 features across various machine learning algorithms.