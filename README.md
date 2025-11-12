# Machine Learning Algorithms From Scratch

Welcome to my Machine Learning From Scratch repository! This project is a personal learning journey where I implement various machine learning algorithms from the ground up using Python and NumPy. The goal is to gain a deep understanding of how these algorithms work under the hood.

## 📋 Table of Contents
- [Overview](#-overview)
- [Algorithms](#-algorithms)
- [Requirements](#-requirements)
- [Installation](#-installation)
- [Usage](#-usage)
- [Contributing](#-contributing)
- [License](#-license)

## 🌟 Overview

This repository contains clean, well-documented implementations of fundamental machine learning algorithms. Each implementation is designed to be:
- Easy to understand
- Well-documented with explanations
- Tested on standard datasets
- Free from heavy dependencies (only NumPy and basic Python)

## 📊 Algorithms

### Implemented
- [x] K-Nearest Neighbors (KNN) - `KNN/`
  - `KNN.py`: Main KNN implementation
  - `knntest.py`: Example usage with Iris dataset

### Planned
- [ ] Linear Regression
- [ ] Logistic Regression
- [ ] Decision Trees
- [ ] Random Forest
- [ ] Support Vector Machines (SVM)
- [ ] K-Means Clustering
- [ ] Principal Component Analysis (PCA)
- [ ] Neural Networks (basic)
- [ ] Naive Bayes
- [ ] Gradient Boosting

## 📋 Requirements
- Python 3.8+
- NumPy
- scikit-learn (for datasets and evaluation)
- matplotlib (for visualizations)

## 🚀 Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/MLFromScratch.git
   cd MLFromScratch
   ```

2. Create and activate a virtual environment (recommended):
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   ```

3. Install the required packages:
   ```bash
   pip install -r requirements.txt
   ```

## 🛠 Usage

Each algorithm is implemented in its own Python file with a simple interface. For example, to use the KNN implementation:

```python
from KNN.KNN import KNN
from sklearn import datasets
from sklearn.model_selection import train_test_split
import numpy as np

# Load dataset
iris = datasets.load_iris()
X, y = iris.data, iris.target
X_train, X_test, y_train, y_test = train_test_split(X, y, test_size=0.2, random_state=1234)

# Initialize and train the model
knn = KNN(k=5)
knn.fit(X_train, y_train)

# Make predictions
predictions = knn.predict(X_test)

# Calculate accuracy
accuracy = np.sum(predictions == y_test) / len(y_test)
print(f"Accuracy: {accuracy:.2f}")
```

### Running the Example
1. Navigate to the project root directory
2. Run the test script:
   ```bash
   python KNN/knntest.py
   ```
   This will train the KNN classifier on the Iris dataset and print the test accuracy.

## 🤝 Contributing

Contributions are welcome! If you'd like to contribute:
1. Fork the repository
2. Create a new branch for your feature
3. Commit your changes
4. Push to the branch
5. Open a pull request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Happy coding! 🚀