# Groundwater Level Time-Series Forecast with AI - Microsoft

> **Break Through Tech AI Studio**  
> **Host Company: Microsoft**

---

### 👥 **Team Members**


| Name             | GitHub Handle     | Contribution                                                           |
|------------------|-------------------|------------------------------------------------------------------------|
| Rutvi Karnik     | [@rutvikarnik5](https://github.com/rutvikarnik5)     | - One-hot encoded categorical features.<br>- Exploratory Visualizations: Correlation Heatmap that guided feature selection.<br>- Built Linear Regression models using sklearn including train-test split, scaling, feature selection, and feature importance analysis.<br>- Built Feed-Forward Neural Networks using Pytorch.                                                                       |
| Simran Maharajh  | [@simran-maharajh](https://github.com/simran-maharajh)  | - Data Cleaning: Removed columns without values and interpolated the rest of the columns with missing values.                                                                       |
| Johnson K C      | [@JOhnsonKC201](https://github.com/JOhnsonKC201)     | Feature engineering: time, rainfall, and water level history features for both datasets<br>Daily and monthly EDA visualizations<br>LSTM model: one model across all 53 wells, reads 90 days and predicts the next 30 days of water level change<br>Model evaluation framework: every model reported against a persistence baseline, RMSE per forecast day<br>Hyperparameter search and permutation feature importance for the LSTM                                                                        |

---

## 🎯 **Project Highlights**

- Developed several machine learning models including linear regression, decision tree, long short-term memory, and feed-forward neural network to predict the 7-day water level for groundwater wells.
- LSTM achieved lowest RMSE of 0.59, beating persistence by 22%.
- Generated predictions within 30% of the ground truth to help communities manage water supplies, prevent flooding, and design safer infrastructure.
- Identified vegetation and precipitation as the most influential environmental factors affecting groundwater elevation.

---

## 👩🏽‍💻 **Setup and Installation**

To get started, clone the repository to your local machine:
* `git clone https://github.com/Break-Through-Tech/Microsoft-4B-groundwater-timeseries-prediction-using-AI.git`
* `cd Microsoft-4B-groundwater-timeseries-prediction-using-AI`

### **Set Up Python Environment**
Create and activate a Python virtual environment:

**On macOS/Linux:**
* `python -m venv .venv`
* `source .venv/bin/activate`

**On Windows:**
* `python -m venv .venv`
* `.venv\Scripts\activate`

### **Install Dependencies:**
Install the required Python dependencies by running:
* `pip install pandas matplotlib seaborn numpy scikit-learn torch`

### Access the Dataset:
The datasets used for this project can be found under the `data` folder. For more information on the data, and to access the entire dataset, navigate to this link: https://zenodo.org/records/15149480

### Run Notebooks and Scripts:
Navigate to the notebooks directory and open the notebooks (e.g., `data_visualization.ipynb`, `feature_engineering.ipynb`) to begin analysis.

---

## 🏗️ **Project Overview**
This project was conducted through the Break Through Tech AI Program as part of AI Studio. From August to December 2026, we collaborated on a Challenge Project presented by Microsoft and concluded the project with a final presentation to company stakeholders, Break Through Tech staff, and fellow peers.

The primary objective was to predict the 7-day water level for groundwater wells using time-series data on 53 wells and their characteristic information, with the goal of remaining within 30% of the ground truth. 

Predicting groundwater elevation helps communities manage water supplies effectively, prevent flooding, and design safer infrastructure.

---

## 📊 **Data Exploration**
We analyzed two data files, but our primary focus was the daily dataset:
* Daily Dataset: Daily information on 53 wells from 2019-2023
  * 96,000+ rows
  * 65 variables
* Monthly Dataset: Monthly information from 2012-2022

**Key Preprocessing Steps:**
* Imputed missing values
* One-hot encoded categorical features (trend direction and soil texture)
* Created new features including lag features (past groundwater levels), rolling sums, and recharge season flag.

**Key Insights from EDA:**
* Evapotranspiration, days with snow cover, vegetation, pastures fraction, and cropland fraction were highly correlated with groundwater elevation, signaling their importance in being able to predict water levels.
![Correlation Heatmap showing feature correlations with groundwater elevation](images/CorrelationHeatmap.png)

* Wells have different groundwater elevation baselines, suggesting one model per well over one overall model as a model-building guideline.
![Groundwater Elevations for All Wells](images/GroundwaterBaselineForWells.png)

* Groundwater elevation patterns differ, both across wells and across years for the same well, with no discernible seasonal pattern. Predicting the change in elevation instead of the raw water level would result in more accurate results.

---

## 🧠 **Model Development**
We selected and compared four main models:
* Linear Regression: assumes a linear relationship in the data, good for initial modeling purposes and feature importance analysis
  * One model per well → 53 models total 
  * Keep features with only more than one unique value (predictive usefulness)
  * Remove lag features due to overfitting
  * Sequential train-test split: 2023 as test dataset
  * Scale features using MinMaxScaler() for reliable results
* Decision Tree: flowchart-like model that makes decisions based on a series of questions, also good for initial modeling and for capturing non-linearity
  * One model per well → 53 models total
* LSTM: type of recurrent neural network that uses memory cells and gates to remember context over long sequences of data. Our preferred model for time-series data.
  * 90 days of history as input, 30 days of forecast as output
  * One model for all wells
  * Huber Loss for optimization because of low outlier impact
* Feed-Forward Neural Network: captures non-linearity in the data through hidden layers and activation functions, but cannot remember information over long sequences like LSTM
  * Hidden Layer 1 (64 neurons)
  * Hidden Layer 2 (32 neurons)
  * ReLU activation
  * Include lag features

We used RMSE (root mean squared error) as the evaluation metric to compare all models and also calculated a persistence baseline (model that simply predicts yesterday's water level).

### **Key Functions**

| Function | What It Does                                    | 
|------------------------------------------------------|-------------------------------------------------------|
| `pd.get_dummies()` | Converts categorical variables into binary dummy (one-hot encoded) columns     |
| `df.group('GROW_ID')`  | Groups the data by well, allowing other operations to be performed per well     |
| `grouped_daily['precip_mm'].transform(lambda x: x.rolling(30, min_periods=1).sum())`  | Calculates the rolling cumulative sum of precipitation over a 30-day window, computed independently for each well group.     |
| `nn.HuberLoss()`  |  Computes the Huber Loss, useful for LSTM optimization       |
| `mean_squared_error()`  | Calculates the average squared difference between the predicted groundwater change (or elevation) and the ground truth     |

---

## 📈 **Results & Key Findings**

* LSTM outperformed all other models and achieved a lowest RMSE of 0.5933 on the 7-day forecast for well "GROW-18108201772", 22% better than persistence.
* Vegetation and precipitation were the primary environmental factors driving groundwater elevation.
* Lag features were particularly useful for LSTM predictions

![Model Comparison Results](images/ModelComparison7DayForecast.png)

---

## 📝 **Discussion & Reflection**

### What Worked Well
* Predicting the change in elevation rather than elevation directly resulted in more accurate and trustworthy results
* A sequential train-test split and scaling only on the training dataset prevented data leakage and allowed us to conduct actual time-series analysis

### What Didn't Work
* Including lag features in linear regression led to overfitting because lag features exposed data to the model it should not have access to
* Initally, LSTM could not outperform the persistence baseline which was hard to beat since groundwater elevation does not undergo extreme changes day over day.

---

## 🚀 **Next Steps**
Future next steps could include:
* For LSTM model, drop features with negative permutation importance and retrain
* Per-well scaling on the target
* Fine-tune hyperparameters further for both LSTM and FNN
* Train on the monthly dataset

---

## 📝 **License**

[Under Review]

---

## 📄 **References**

Dataset Paper: https://www.nature.com/articles/s41597-026-06966-1

---

## 🙏 **Acknowledgements**

Special thanks to our Challenge Advisor, Aarti, and our AI Studio Coach, Alexandra, for their support and mentorship! We are grateful to the team at Microsoft, and to the Break Through Tech AI Program, for this opportunity and for providing guidance throughout this project.
