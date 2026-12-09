# ⚡ Power Plant Energy Prediction using Artificial Neural Network (ANN)

A Deep Learning regression project that predicts electrical energy output (PE) of a power plant using environmental and operational parameters.

## 📌 Project Overview

This project uses an **Artificial Neural Network (ANN)** built with PyTorch to predict power plant energy output based on four input features:

- AT – Ambient Temperature
- V – Exhaust Vacuum
- AP – Ambient Pressure
- RH – Relative Humidity

The model learns relationships between these input parameters and the electrical energy output.

## 📂 Project Structure

```text
Power-Plant-Energy-Prediction/
│
├── ANN_Regression.ipynb   # ANN model implementation
├── powerplant_data.csv    # Dataset
├── best_model.pt          # Trained PyTorch model
└── README.md              # Project documentation
```

## 📊 Dataset Description

The dataset contains the following features:

| Feature | Description |
|---|---|
| AT | Ambient Temperature |
| V | Exhaust Vacuum |
| AP | Ambient Pressure |
| RH | Relative Humidity |
| PE | Electrical Energy Output (Target) |

**Problem Type:** Supervised Learning – Regression

## 🧠 Model Architecture

The project uses an Artificial Neural Network (ANN) with:

- Input layer: 4 neurons
- Hidden layer 1: 6 neurons with ReLU activation
- Hidden layer 2: 6 neurons with ReLU activation
- Output layer: 1 neuron

The network predicts a continuous numerical value for power plant energy output.

## 🛠️ Technologies Used

- Python
- PyTorch
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## ⚙️ Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/techwithmanishhq/Power-Plant-Energy-Prediction.git
```

**2. Navigate to the project directory**

```bash
cd Power-Plant-Energy-Prediction
```

**3. Install dependencies**

```bash
pip install torch numpy pandas matplotlib scikit-learn jupyter
```

**4. Launch Jupyter Notebook**

```bash
jupyter notebook
```

Open `ANN_Regression.ipynb` and run the notebook cells.

## 💾 Trained Model

The trained model checkpoint is saved as:

```text
best_model.pt
```

It can be loaded in PyTorch using the model architecture defined in the notebook.

## 🎯 Project Objective

The main objective is to understand and implement:

- Artificial Neural Networks
- Deep Learning for regression
- Data preprocessing
- Model training and evaluation
- Saving and loading PyTorch models

## 👨‍💻 Author

**Manish Gautam**

B.Tech Computer Science & Engineering Student | Aspiring AI/ML Engineer

- GitHub: [@techwithmanishhq](https://github.com/techwithmanishhq)
- LinkedIn: [TechWithManishHQ](https://linkedin.com/in/techwithmanishhq)

**Building the Future, One Project at a Time 🚀**

---

⭐ If you find this project useful, consider giving it a star!