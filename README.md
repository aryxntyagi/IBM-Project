🏨 Expedia Hotel Recommendation System
📌 Project Overview

This project was developed as part of the IBM Internship and focuses on building a Hotel Recommendation System using machine learning techniques. By analyzing the Expedia dataset, the system predicts user preferences and booking behavior to deliver personalized hotel recommendations.

The solution combines XGBoost and Random Forest models, achieving 95% accuracy with XGBoost. A Streamlit web app provides an interactive interface where users can input preferences and receive real-time hotel recommendations.

🚀 Features

✅ Data preprocessing & feature engineering on Expedia dataset

✅ Addressed class imbalance in booking data

✅ Built & compared two ML models: Random Forest vs XGBoost

✅ Achieved 95% accuracy & F1-score of 0.93 with XGBoost

✅ Interactive Streamlit web app for real-time recommendations

✅ Visualizations for insights into booking behavior

🛠️ Tech Stack

Language: Python

Libraries: Pandas, NumPy, Scikit-learn, XGBoost, Matplotlib, Seaborn

Deployment: Streamlit

Development Tools: Jupyter Notebook, VS Code

(Future-ready: Docker, AWS SageMaker planned for deployment)

📂 Repository Structure
Expedia-Hotel-Recommendation/
│── data/                # Dataset (Expedia data or sample CSVs)
│── notebooks/           # Jupyter notebooks (EDA & model training)
│── src/                 # Source code (preprocessing, models, utils)
│── streamlit_app/       # Streamlit frontend files
│── results/             # Model outputs, evaluation reports, charts
│── requirements.txt     # Dependencies
│── README.md            # Project documentation

⚙️ Installation & Setup

Clone the repository

git clone https://github.com/aryxntyagi/IBM-Project
cd Expedia-Hotel-Recommendation


Install dependencies

pip install -r requirements.txt


Run the Streamlit app

streamlit run streamlit_app/app.py

📊 Results & Insights

Random Forest (Baseline): Accuracy ~85%

XGBoost (Optimized): Accuracy 95%, F1-Score 0.93

Feature importance analysis showed key drivers:

Destination type

User location

Search timing

🌐 Deployment

The system is deployed on Streamlit.

🔮 Future Scope

Cloud deployment with AWS SageMaker / Docker

Integration with real-time travel APIs

NLP for analyzing hotel reviews & ratings

Extension to deep learning models for better personalization
