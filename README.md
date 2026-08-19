🌧️ Smart Localized Rainfall Intensity

📌 Project Overview

The Smart Localized Rainfall Intensity project is a Machine Learning and Deep Learning-based rainfall analysis and prediction system designed to estimate rainfall intensity at localized geographical levels.

The system analyzes rainfall observations associated with:

District

Taluka

Circle

Date

Historical rainfall conditions

The project converts the original rainfall dataset into a time-series format and generates several temporal and statistical features for rainfall forecasting.

Two prediction models are used:

Random Forest Regressor

Artificial Neural Network (ANN)

The project also includes an Artificial Immune System (AIS) based experimental approach for model optimization and comparison.

Apart from rainfall amount prediction, the system converts predicted rainfall values into meaningful rainfall intensity categories and estimates the corresponding agricultural risk.

🎯 Project Objectives

The main objectives of the project are:

Analyze localized rainfall patterns.

Predict rainfall amount in millimeters.

Classify rainfall into different intensity categories.

Estimate agricultural risk based on predicted rainfall.

Analyze historical rainfall patterns.

Generate time-series rainfall features.

Compare Random Forest and ANN models.

Apply AIS-based optimization.

Evaluate models using multiple performance metrics.

Generate CSV reports automatically.

Generate graphical visualizations automatically.

Provide location-specific rainfall predictions.

📊 Dataset

The project uses the dataset:

rainfall_0.csv

The dataset contains localized geographical information such as:

District
Taluka
Circle

The remaining columns represent rainfall observations recorded on different dates.

The dataset is converted from a wide format into a long time-series structure.

Original Format

District | Taluka | Circle | Date1 | Date2 | Date3 | ...

Converted Format

District | Taluka | Circle | Date | Rainfall

This structure makes the rainfall observations suitable for time-series feature engineering and machine learning.

⚙️ Data Preprocessing

The preprocessing pipeline performs the following operations:

Loads the rainfall CSV dataset.

Cleans column names.

Checks required geographical columns.

Identifies rainfall columns.

Converts rainfall values into numerical format.

Replaces missing rainfall values with 0.

Removes negative rainfall values.

Cleans geographical labels.

Converts the wide dataset into long format.

Parses rainfall dates.

Sorts rainfall observations according to location and date.

Encodes geographical information.

Creates temporal features.

Creates historical rainfall features.

Removes invalid rows before model training.

🗺️ Location Encoding

Since Machine Learning models require numerical input, geographical variables are converted into numerical codes using LabelEncoder.

The following encoded features are created:

District_Code
Taluka_Code
Circle_Code

🕒 Time-Based Features

Day
Month
Day_of_Year

🛠️ Feature Engineering

Several historical rainfall features are generated.

⏮️ Lag Features

Lag_1
Lag_2
Lag_3
Lag_4
Lag_5
Lag_6
Lag_7

📉 Rolling Mean Features

Rolling_3_Mean
Rolling_7_Mean

📈 Rolling Maximum Features

Rolling_3_Max
Rolling_7_Max

📊 Rolling Statistical Features

Rolling_7_Min
Rolling_7_Std

🌧️ Rainy Days Feature

Rainy_Days_Last_7

⛈️ Heavy Rain Days Feature

Heavy_Rain_Days_Last_7

Rainfall of approximately 64.5 mm or more is considered heavy rainfall for this feature.

💧 Previous Cumulative Rainfall

Previous_Cumulative_Rainfall

📋 Final Feature Set

District_Code
Taluka_Code
Circle_Code
Day
Month
Day_of_Year
Lag_1
Lag_2
Lag_3
Lag_4
Lag_5
Lag_6
Lag_7
Rolling_3_Mean
Rolling_7_Mean
Rolling_3_Max
Rolling_7_Max
Rolling_7_Min
Rolling_7_Std
Rainy_Days_Last_7
Heavy_Rain_Days_Last_7
Previous_Cumulative_Rainfall

🤖 Machine Learning Models

🌲 Random Forest Regressor

Number of Trees      : 300
Maximum Tree Depth   : 12
Minimum Sample Split : 2
Minimum Leaf Samples : 1
Random Seed          : 42

Advantages

Handles nonlinear rainfall relationships.

Works well with mixed feature types.

Resistant to overfitting compared with single decision trees.

Does not require feature scaling.

Handles complex interactions between rainfall variables.

🧠 Artificial Neural Network

ANN Architecture

Input Layer
     ↓
Dense Layer - 128 neurons - ReLU
     ↓
Dropout - 0.20
     ↓
Dense Layer - 64 neurons - ReLU
     ↓
Dropout - 0.15
     ↓
Dense Layer - 32 neurons - ReLU
     ↓
Dense Layer - 16 neurons - ReLU
     ↓
Output Layer - 1 neuron - Linear

ANN Training Configuration

Optimizer        : Adam
Learning Rate    : 0.001
Loss Function    : Mean Squared Error
Metric           : Mean Absolute Error
Maximum Epochs   : 200
Batch Size       : 32
Validation Split : 20%

Early stopping is used with patience of 20 epochs.

🧬 Artificial Immune System (AIS)

The project also includes an Artificial Immune System (AIS) based approach.

AIS-generated outputs are stored using the ais_ prefix.

ais_accuracy_graph.png
ais_heatmap.png
ais_comparison_graph.png
ais_result.csv
ais_result_graph.png
ais_prediction.csv
ais_prediction_graph.png

🌦️ Rainfall Intensity Classification

Rainfall Amount

Rainfall Intensity

0 mm

No Rain

< 15.6 mm

Light Rain

15.6 – < 64.5 mm

Moderate Rain

64.5 – < 115.6 mm

Heavy Rain

≥ 115.6 mm

Very Heavy Rain

🌾 Agricultural Risk Assessment

Rainfall Amount

Agricultural Risk

< 15.6 mm

Low

15.6 – < 64.5 mm

Moderate

64.5 – < 115.6 mm

High

≥ 115.6 mm

Very High

⏳ Temporal Train-Test Split

80% → Training Dataset
20% → Testing Dataset

Earlier dates are used for training while later dates are used for testing.

📏 Feature Scaling

The ANN uses:

StandardScaler

The scaler is fitted on the training dataset and applied to both training and testing features.

📐 Model Evaluation Metrics

Mean Absolute Error

Lower MAE = Better Model

Root Mean Squared Error

Lower RMSE = Better Model

R² Score

Higher R² = Better Model

Rainfall Intensity Accuracy

Actual Rainfall Intensity
          vs
Predicted Rainfall Intensity

🏆 Best Model Selection

The best model is selected based on RMSE.

Random Forest RMSE <= ANN RMSE
             │
             ▼
   Select Random Forest

Otherwise:

ANN RMSE < Random Forest RMSE
             │
             ▼
          Select ANN

📊 AIS Model Comparison Visualization



The ais_comparison_graph.png visualization compares model performance under the AIS-based experimental approach.

🔥 Correlation Heatmap

The heatmap includes:

Rainfall
Lag_1
Lag_2
Lag_3
Rolling_3_Mean
Rolling_7_Mean
Rolling_7_Max
Previous_Cumulative_Rainfall
Rainy_Days_Last_7

📊 Comparison Graph

The model comparison graph evaluates Random Forest and ANN using:

MAE
RMSE

📄 Result CSV

result.csv

Contains:

Model
MAE
RMSE
R2_Score
Rainfall_Intensity_Accuracy

AIS version:

ais_result.csv

📄 Prediction CSV

prediction.csv

AIS version:

ais_prediction.csv

The file contains:

District
Taluka
Circle
Date
Actual_Rainfall_mm
RF_Predicted_Rainfall_mm
ANN_Predicted_Rainfall_mm
Best_Model_Prediction_mm
Actual_Intensity
Predicted_Intensity
Actual_Agricultural_Risk
Predicted_Agricultural_Risk

📂 Project Structure

Smart Localized Rainfall Intensity/
│
├── rainfall_0.csv
├── main.py
├── README.md
├── model.h5
├── model.pkl
├── config.yaml
├── metadata.json
│
├── accuracy_graph.png
├── heatmap.png
├── comparison_graph.png
├── result.csv
├── result_graph.png
├── prediction.csv
├── prediction_graph.png
│
├── ais_accuracy_graph.png
├── ais_heatmap.png
├── ais_comparison_graph.png
├── ais_result.csv
├── ais_result_graph.png
├── ais_prediction.csv
└── ais_prediction_graph.png

💻 Technologies Used

Python

NumPy

Pandas

Matplotlib

Scikit-learn

TensorFlow

Keras

Random Forest

Artificial Neural Networks

Artificial Immune System

📦 Required Libraries

pip install numpy pandas matplotlib scikit-learn tensorflow pyyaml joblib

▶️ How to Run the Project

Step 1: Download the Project

Place all project files inside:

Smart Localized Rainfall Intensity

Step 2: Add the Dataset

rainfall_0.csv

Step 3: Configure Dataset Path

DATASET_PATH = (
    r"C:\Users\sagni\Downloads\Smart Localized Rainfall Intensity"
    r"\rainfall_0.csv"
)

OUTPUT_DIR = (
    r"C:\Users\sagni\Downloads\Smart Localized Rainfall Intensity"
)

Step 4: Run the Project

python main.py

📂 Generated Files

accuracy_graph.png
heatmap.png
comparison_graph.png
result.csv
result_graph.png
prediction.csv
prediction_graph.png
ais_accuracy_graph.png
ais_heatmap.png
ais_comparison_graph.png
ais_result.csv
ais_result_graph.png
ais_prediction.csv
ais_prediction_graph.png

🔄 Project Workflow

Rainfall Dataset
       │
       ▼
Data Cleaning
       │
       ▼
Wide-to-Long Transformation
       │
       ▼
Date Parsing
       │
       ▼
Location Encoding
       │
       ▼
Time Feature Extraction
       │
       ▼
Feature Engineering
       │
       ├── Lag Features
       ├── Rolling Statistics
       ├── Rainy Days
       ├── Heavy Rain Days
       └── Cumulative Rainfall
       │
       ▼
Temporal Train-Test Split
       │
       ├────────────────────────┐
       ▼                        ▼
Random Forest                  ANN
       │                        │
       └──────────┬─────────────┘
                  ▼
          Model Evaluation
                  │
        ┌─────────┼─────────┐
        ▼         ▼         ▼
       MAE       RMSE       R²
                  │
                  ▼
         Best Model Selection
                  │
                  ▼
          Rainfall Prediction
                  │
        ┌─────────┴─────────┐
        ▼                   ▼
Rainfall Intensity    Agricultural Risk
                  │
                  ▼
          AIS Optimization
                  │
                  ▼
       Reports & Visualizations

🌍 Applications

Agricultural planning

Irrigation management

Local rainfall monitoring

Agricultural risk assessment

Water resource management

Rainfall pattern analysis

Heavy rainfall detection

🚀 Future Enhancements

Real-time weather API integration

Live rainfall monitoring

GPS-based location detection

LSTM rainfall prediction

GRU rainfall prediction

Transformer-based forecasting

Satellite rainfall data

Radar rainfall data

Temperature and humidity features

Atmospheric pressure

Wind speed

Soil moisture

Flood-risk prediction

Mobile application

Web dashboard

GIS-based rainfall maps

Automated weather alerts

Cloud deployment

AIS optimization

CSA optimization

PSO optimization

QPSO optimization

✨ Key Features

Localized rainfall prediction

District/Taluka/Circle-level analysis

Time-series preprocessing

Historical lag features

Rolling rainfall statistics

Cumulative rainfall analysis

Random Forest regression

Artificial Neural Network regression

Artificial Immune System optimization

Rainfall intensity classification

Agricultural risk classification

Temporal train-test split

Automatic best-model selection

MAE, RMSE, R² and accuracy evaluation

Correlation heatmap

Confusion matrix

Model comparison graph

Prediction graph

CSV result generation

Automatic visualization generation

📌 Conclusion

The Smart Localized Rainfall Intensity project provides an end-to-end Machine Learning solution for localized rainfall prediction and analysis.

The system combines geographical information, time-series processing, historical rainfall data, lag features, rolling statistical features, Random Forest, Artificial Neural Networks, and Artificial Immune System optimization.

The visualization:

ais_comparison_graph.png

provides a clear comparison of model performance under the AIS-based experimental approach.

Overall, the project demonstrates how Machine Learning, Deep Learning, and nature-inspired optimization techniques can be applied to localized rainfall forecasting, agricultural decision support, and weather-risk analysis.

👨‍💻 Project Information

Project Name: Smart Localized Rainfall Intensity
Domain: Machine Learning / Deep Learning / Rainfall Analytics
Programming Language: Python
Machine Learning Model: Random Forest
Deep Learning Model: Artificial Neural Network
Optimization Algorithm: Artificial Immune System (AIS)
Visualization: Matplotlib
Dataset: rainfall_0.csv

📜 License

This project is intended for educational, academic, research, and Machine Learning experimentation purposes.
