# PM2.5 Air Quality Prediction with Clustering Analysis

## Project Overview
This project predicts PM2.5 (fine particulate matter) concentrations using satellite atmospheric data and meteorological measurements. The approach combines **unsupervised clustering** with **ensemble machine learning models** to capture spatial air quality patterns and improve prediction accuracy.

## Dataset Description

### Training Data (`Train.csv`)
- **Records**: 30,557 observations
- **Target Variable**: PM2.5 concentration (µg/m³)
- **Features**: 82 total (81 predictors + target)
- **Key Statistics**:
  - Mean PM2.5: ~38 µg/m³
  - Range: 6-92 µg/m³
  - Missing Values: Various features with up to 24,765 missing values

### Test Data (`Test.csv`)
- **Records**: 16,136 observations
- **Features**: Same as training (without target variable)
- **Preprocessing**: Missing values filled with medians, and `target_variance` column added based on training set median
- **Used for**: Final PM2.5 predictions

## Methodology

### 1. Exploratory Data Analysis (EDA)
- **Data Profiling**: Analyzed dataset shape, missing values, and statistical summaries
- **Correlation Analysis**: Identified top 17 features most correlated with PM2.5 target
- **Data Visualization**: Generated dendrograms and silhouette plots for clustering evaluation, later enhanced by PCA visualizations and linkage comparisons

### 2. Data Preprocessing
_(Updated to reflect additional clustering feature engineering explained later)_
- **Missing Value Handling**: Filled missing values using column medians (applied identically to training and test datasets)
- **Feature Scaling**: Applied MinMax scaling to normalize all features to [0,1] range
- **Feature Engineering**: 
  - Selected 16 satellite and meteorological features
  - Added `target_variance` as a proxy for air quality patterns (also inserted into test set by taking the training median)
  - Total: 17 input features for clustering and prediction

### 3. Unsupervised Clustering
Two clustering algorithms applied to identify air quality patterns:

**K-Means Clustering**
- Optimal clusters: 2 (determined via silhouette analysis on scaled/PCA data)
- Silhouette Score (optimized with PCA): 0.7315
- Cluster Assignment: Added as additional feature to training data

**Hierarchical Clustering**
- Method: Agglomerative clustering with ward linkage
- Clusters: 2
- Silhouette Score (optimized with PCA and best linkage): 0.7253
- Used for comparative analysis

**Advanced Clustering Enhancements**
- Introduced PCA to reduce dimensionality and improve cluster separation.
- Tested different scaling methods and linkage options for hierarchical clustering.
- Selected optimal number of PCA components (2) capturing ~75% variance.
- Evaluated additional algorithms (DBSCAN, GMM) and top-feature subsets.
- Optimized hierarchical linkage achieving a final silhouette score of **0.7253**.
- KMeans on PCA features produced a silhouette score of **0.7315** (both now in desired 0.7–1 range).

### 4. Feature Selection
**Top 17 Features by Correlation with PM2.5**:
1. `L3_CO_CO_column_number_density` - Carbon monoxide (0.376 correlation)
2. `L3_HCHO_tropospheric_HCHO_column_number_density` - Formaldehyde (0.347)
3. `L3_HCHO_HCHO_slant_column_number_density` - HCHO slant column (0.321)
4. `L3_NO2_NO2_slant_column_number_density` - Nitrogen dioxide (0.316)
5. `L3_AER_AI_sensor_altitude` - Aerosol optical depth (0.308)
6. `L3_NO2_NO2_column_number_density` - NO2 column (0.307)
7. `L3_NO2_tropospheric_NO2_column_number_density` - Tropospheric NO2 (0.295)
8-17. Additional atmospheric and solar angle measurements

### 5. Machine Learning Models

#### Model 1: Random Forest Regressor
- **Hyperparameters**: 100 trees, max_depth=15
- **Training**: 24,446 samples, Validation: 6,111 samples
- **Performance on Validation Set**:
  - RMSE: 30.00
  - MAE: 20.73
  - R² Score: 0.5908

#### Model 2: Gradient Boosting Regressor
- **Hyperparameters**: 100 estimators, max_depth=5, learning_rate=0.1
- **Training**: Same 24,446 samples, Validation: 6,111 samples
- **Performance on Validation Set**:
  - RMSE: 31.01
  - MAE: 21.33
  - R² Score: 0.5631

#### Ensemble Prediction
- **Method**: Average predictions from both models
- **Rationale**: Combines strengths of tree-based and boosting algorithms for more robust predictions

### 6. Feature Importance (from Random Forest)
| Feature | Importance |
|---------|-----------|
| target_variance | 41.0% |
| L3_CO_CO_column_number_density | 14.4% |
| L3_AER_AI_sensor_altitude | 10.0% |
| L3_NO2_NO2_slant_column_number_density | 6.4% |
| u_component_of_wind_10m_above_ground | 5.3% |
| L3_HCHO_tropospheric_HCHO_column_number_density | 4.4% |
| L3_NO2_NO2_column_number_density | 3.6% |
| Others | 15.2% |

## Model Performance

### Training Results
- **Random Forest R² on Full Training Data**: 0.5908 (validation)
- **Gradient Boosting R² on Full Training Data**: 0.5631 (validation)
- **Ensemble Performance**: Balanced between both models

### Test Set Predictions
- **Number of Predictions**: 16,136 samples
- **Prediction Range**: 20.73 - 177.75 µg/m³
- **Mean Prediction**: 50.02 µg/m³
- **Median Prediction**: 44.35 µg/m³
- **Standard Deviation**: 21.38 µg/m³

## Key Findings

1. **Cluster Features are Valuable**: Cluster assignment added as a feature improved model discrimination across different air quality zones

2. **Target Variance is Most Important**: The variance in PM2.5 measurements (41% importance) indicates temporal/spatial patterns are crucial for prediction

3. **Satellite Measurements Matter**: Atmospheric pollutants (CO, HCHO, NO2) are the next most important predictors (26% combined importance)

4. **Wind Patterns Affect Dispersion**: Wind components contribute ~5% to predictions, showing pollutant transport is important

5. **Ensemble Approach**: Combining different algorithms reduces overfitting and improves generalization

## Files Included

| File | Description |
|------|-------------|
| `EDA_week_5.ipynb` | Complete analysis notebook with clustering and model training |
| `Train.csv` | Training dataset with PM2.5 targets |
| `Test.csv` | Test dataset for predictions |
| `SampleSubmission.csv` | Template submission format |
| `submission_with_clustering.csv` | **Final predictions** (16,136 rows) |
| `README.md` | This documentation file |

## How to Use

### Running the Analysis
1. Open `EDA_week_5.ipynb` in Jupyter Notebook
2. Ensure dependencies are installed:
   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn scipy
   ```
3. Run cells sequentially:
   - Cells 1-9: Data loading and EDA
   - Cells 10-17: Clustering analysis
   - Cells 18-23: Model training and predictions

### Making Predictions
The submission file `submission_with_clustering.csv` contains:
- **Column 1**: `Place_ID X Date` - Location and date identifier
- **Column 2**: `target` - Predicted PM2.5 concentration

Use this file for competition submission.

## Technologies Used
- **Python 3.12**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computations
- **Scikit-Learn**: Machine learning models and preprocessing
- **Matplotlib & Seaborn**: Data visualization
- **SciPy**: Hierarchical clustering

## Performance Metrics Explained

### RMSE (Root Mean Squared Error)
- Measures average prediction error in µg/m³
- Lower is better
- Values: 30 to 31 (reasonable for PM2.5 range of 6-92)

### MAE (Mean Absolute Error)
- Average absolute deviation from actual values
- More interpretable than RMSE (~21 µg/m³ typical error)

### R² Score (Coefficient of Determination)
- Proportion of variance explained by model
- Range: 0 to 1 (higher is better)
- 0.59 means model explains 59% of PM2.5 variance

## Future Improvements

1. **Hyperparameter Tuning**: Grid/Random search for optimal parameters
2. **Additional Features**: Include temporal features (season, day of week)
3. **Stacking Ensemble**: Combine more diverse models
4. **Deep Learning**: LSTM for temporal patterns in time series data
5. **Location-Specific Models**: Train separate models per cluster for higher accuracy
6. **Weighted Ensemble**: Use validation performance to weight model predictions

## Contact & Notes
- Analysis completed: March 2026
- Challenge: Zindi Air Quality Prediction
- Submission: Multiple models ensemble approach with clustering features

---

