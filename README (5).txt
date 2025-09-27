
PROJECT NAME :
*Digit Classification using KNN*

This project implements a K-Nearest Neighbors (KNN) classifier on the load_digits dataset from scikit-learn. The dataset consists of 8×8 grayscale images of handwritten digits (0–9), and the model classifies each image into the correct digit. Both scikit-learn’s built-in KNN and a manual implementation of KNN are included to demonstrate how the algorithm works under the hood.

🚀 FEATURES: 
- Load and preprocess the digits dataset (64 features per sample).
- Train a KNN classifier with hyperparameter tuning using GridSearchCV.
- Evaluate performance with accuracy, classification report, and confusion matrix.
- Visualize misclassifications and model predictions.
- Implement a manual KNN algorithm (step-by-step without scikit-learn).

📂 PROJECT STRUCTURE: 
- KNN_model.ipynb → Jupyter Notebook with full implementation.
- README.md → Project documentation.

⚙️ INSTALLATION: 
- pip install numpy pandas scikit-learn matplotlib seaborn

▶️ USAGE: 
- Run the notebook:
- jupyter notebook KNN_model.ipynb

📊 RESULTS: 
- Accuracy: ~98–99%
- Confusion matrix and classification report plotted.
- Manual KNN produces similar results but is slower.