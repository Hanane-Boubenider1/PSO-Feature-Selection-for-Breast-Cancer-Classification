# 🧬 Feature Selection for Breast Cancer Classification using Particle Swarm Optimization (PSO)

## 📖 Overview

This project presents a feature selection framework for breast cancer classification using **Binary Particle Swarm Optimization (PSO)**. The objective is to identify the most informative subset of features that maximizes classification accuracy while minimizing the number of selected features.

The proposed approach combines **Particle Swarm Optimization (PSO)** with the **K-Nearest Neighbors (KNN)** classifier to search for an optimal feature subset. Candidate solutions are evaluated using classification performance, allowing the algorithm to improve predictive accuracy while reducing model complexity.

This project was developed as part of the **Numerical Methods and Optimization (NMO)** course at the National Higher School of Artificial Intelligence (ENSIA).

---

# 👥 Team Members

This project was developed collaboratively by:

- Hanane Boubenider
- Bouzira Maroua
- Bordjiba Hadjer
- Mohammedi Leila Israa

Artificial Intelligence Engineering Students – ENSIA


---

# 🎯 Problem Statement

Feature selection is one of the most important optimization problems in machine learning. Using all available features often increases computational cost and may reduce the model's ability to generalize.

The objective of this project is to solve the feature selection problem by applying **Binary Particle Swarm Optimization (BPSO)** to identify the smallest subset of relevant features while maximizing the classification accuracy of a breast cancer prediction model.

---

# 🎯 Objectives

- Reduce the number of input features
- Improve classification accuracy
- Minimize model complexity
- Compare the optimized feature subset with the original dataset
- Demonstrate the effectiveness of Particle Swarm Optimization for feature selection

---

# 📊 Dataset

The project uses the **Breast Cancer Wisconsin Dataset**, a widely used benchmark dataset for binary classification.

Dataset characteristics:

- Binary classification problem
- Benign and Malignant tumor diagnosis
- 30 numerical features
- Medical measurements extracted from digitized images of breast masses

---

# ⚙️ Methodology

The project follows the workflow below:

1. Data loading and preprocessing
2. Feature normalization
3. Binary Particle Swarm Optimization (BPSO)
4. Feature subset evaluation
5. K-Nearest Neighbors (KNN) classification
6. Fitness computation
7. Performance comparison
8. Best feature subset selection

---

# 🧮 Binary Particle Swarm Optimization

Particle Swarm Optimization is a population-based optimization algorithm inspired by the collective behavior of bird flocks and fish schools.

In Binary PSO:

- Each particle represents a candidate feature subset.
- Each feature is encoded as:
  - **1 → Selected**
  - **0 → Not Selected**
- Particles move through the search space by updating their velocities and positions according to both personal and global best solutions.

The optimization process searches for the subset of features that provides the highest classification performance.

---

# 🤖 Classification Model

The selected feature subsets are evaluated using the **K-Nearest Neighbors (KNN)** classifier.

The fitness function considers:

- Classification accuracy
- Number of selected features

This allows the optimization algorithm to balance predictive performance and model simplicity.

---

# 🛠️ Technologies Used

- Python
- NumPy
- Pandas
- Scikit-learn
- Matplotlib
- Jupyter Notebook

---

# 📁 Repository Structure

```
PSO-Feature-Selection-for-Breast-Cancer-Classification/
│
├── psoProject
├── Particle Swarm Optimization.pdf
└── README.md
```

---

# 🚀 Installation

Clone the repository:

```bash
git clone https://github.com/Hanane-Boubenider1/PSO-Feature-Selection-for-Breast-Cancer-Classification.git
```

Navigate to the project directory:

```bash
cd PSO-Feature-Selection-for-Breast-Cancer-Classification
```

Install the required libraries:

```bash
pip install numpy pandas matplotlib scikit-learn
```

---

# ▶️ Usage

Open the project notebook or Python script using Jupyter Notebook or your preferred Python IDE.

Run all cells (or execute the script) sequentially to:

- preprocess the dataset
- initialize the particle swarm
- optimize feature selection
- evaluate the classifier
- display the final selected feature subset and classification performance

---

# 📈 Results

The proposed Binary Particle Swarm Optimization approach successfully identifies an optimized subset of relevant features while maintaining high classification performance.

The project demonstrates that optimization techniques can significantly reduce feature dimensionality without sacrificing predictive accuracy.

---

# 🔬 Future Improvements

Possible future extensions include:

- Compare PSO with Genetic Algorithms (GA)
- Compare PSO with Simulated Annealing (SA)
- Evaluate additional classifiers such as SVM and Random Forest
- Perform hyperparameter optimization
- Apply the approach to larger biomedical datasets
- Develop an interactive visualization dashboard

---

# 🎓 Academic Context

This project was completed as part of the **Numerical Methods and Optimization (NMO)** module at the **National Higher School of Artificial Intelligence (ENSIA)**.

---

# 📜 License

This repository is shared for educational and portfolio purposes. The project was developed collaboratively as part of an academic course at ENSIA.
