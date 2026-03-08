# FraudDetectionProject
This project focuses on building and analyzing machine learning models for fraud detection using ensemble learning algorithms. The work includes the development of a complete ML pipeline, model evaluation, explainability analysis, and robustness experiments.

The goal of this project is to detect fraudulent transactions by training and evaluating two powerful ensemble models:
- Random Forest
- XGBoost

The project emphasizes not only model performance but also interpretability and robustness, which are critical in fraud detection systems.
A full end-to-end machine learning pipeline was implemented, including:
- Data preprocessing
- Feature handling and preparation
- Model training
- Model evaluation
This pipeline ensures reproducibility and structured experimentation.

The models were evaluated using several standard classification metrics:
- Accuracy
- ROC–AUC Score
- Confusion Matrix
These metrics provide insights into both the overall performance and the model’s ability to correctly identify fraudulent transactions.

To better understand the model decisions, Explainable AI (XAI) techniques were applied:
- SHAP (SHapley Additive exPlanations): used to analyze feature importance and understand how each feature contributes to predictions;
- LIME (Local Interpretable Model-agnostic Explanations): used to explain individual predictions and analyze model behavior locally.
These tools help improve transparency and trust in the models.

Several experiments were conducted to test the robustness of the models:
- Different data preprocessing strategies
- Outlier handling techniques
- Model architecture modifications
These experiments helped assess how sensitive the models are to changes in data preparation and configuration.

An in-depth analysis was performed to study:
- Model decision patterns
- Feature influence on predictions
- Consistency between model performance and explainability results
This analysis provides deeper insights into how the models detect fraudulent behavior.


