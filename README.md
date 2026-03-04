🧠 Random Forest – Social Network Ads Classification

📖 Project Overview
This project demonstrates the implementation of the Random Forest Classification algorithm using Python and Scikit-Learn.

The goal is to predict whether a user will purchase a product based on:

- Age
- Estimated Salary

The dataset used is `Social_Network_Ads.csv`.

⚙️ Machine Learning Workflow
The project follows a standard ML pipeline:

1. Importing the libraries
2. Importing the dataset
3. Splitting the dataset into Training and Test sets
4. Feature Scaling (used for visualization purposes)
5. Training the Random Forest Classifier model
6. Predicting new results
7. Predicting the Test set results
8. Evaluating performance using:
   - Confusion Matrix
   - Accuracy Score
9. Visualizing:
   - Training set results
   - Test set results

🤖 Algorithm Used
Random Forest Classification

Why Random Forest?

- Reduces overfitting by combining multiple Decision Trees
- Handles numerical features well
- Can work without feature scaling (used for visualization only)
- Easy to interpret decision boundaries
- Ensemble of Decision Trees → more stable and accurate than a single tree

📊 Model Evaluation
The model performance is evaluated using:

- Confusion Matrix
- Accuracy Score
- Decision boundary visualization to understand how the classifier separates the classes

📁 Dataset Features
| Feature | Description |
|---------|-------------|
| Age | User's age |
| EstimatedSalary | User's estimated salary |
| Purchased | Target variable (0 = No, 1 = Yes) |

🚀 Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-Learn
