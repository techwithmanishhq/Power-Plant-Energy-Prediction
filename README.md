# ⚡ Power Plant Energy Prediction Using Artificial Neural Network (ANN)

A Deep Learning regression project built using **Python and PyTorch** to predict electrical energy output of a power plant based on environmental parameters.

## 📌 Project Overview

This project implements an Artificial Neural Network (ANN) to predict power plant energy output (PE) using four input features:

- **AT:** Ambient Temperature
- **V:** Exhaust Vacuum
- **AP:** Ambient Pressure
- **RH:** Relative Humidity

The model learns the relationship between these parameters and the power plant's electrical energy output.

## 🎯 Problem Statement

Predict the electrical energy output (PE) of a power plant using environmental and operational parameters.

- **Learning Type:** Supervised Learning
- **Task:** Regression
- **Target Variable:** PE (Produced Energy)

## 📂 Project Structure

```text
Power-Plant-Energy-Prediction/
│
├── ANN_Regression.ipynb
├── powerplant_data.csv
├── best_model.pt
└── README.md
```

| File | Description |
|---|---|
| `ANN_Regression.ipynb` | ANN implementation and training |
| `powerplant_data.csv` | Power plant dataset |
| `best_model.pt` | Saved trained model parameters |
| `README.md` | Project documentation |

## 📊 Dataset Description

The dataset contains four input features and one target variable.

| Feature | Description | Role |
|---|---|---|
| AT | Ambient Temperature | Input |
| V | Exhaust Vacuum | Input |
| AP | Ambient Pressure | Input |
| RH | Relative Humidity | Input |
| PE | Produced Energy | Target |

The dataset is loaded using Pandas:

```python
df = pd.read_csv("powerplant_data.csv")
```

## ⚙️ Data Preprocessing

The following preprocessing steps are implemented:

1. Load the dataset using Pandas.
2. Check for missing values.
3. Separate input features (X) and target variable (y).
4. Split the dataset into training and testing sets.
5. Apply feature scaling using `StandardScaler`.
6. Convert processed data into PyTorch tensors.
7. Create `TensorDataset` and `DataLoader` for batch processing.

### Train-Test Split

- Training data: 80%
- Testing data: 20%
- Random state: 42

## 🧠 ANN Model Architecture

The project uses a fully connected Artificial Neural Network built with PyTorch.

```text
Input Layer:       4 Neurons
       |
Hidden Layer 1:    6 Neurons
       |
Activation:       ReLU
       |
Hidden Layer 2:    6 Neurons
       |
Activation:       ReLU
       |
Output Layer:      1 Neuron
```

### Model Configuration

| Parameter | Value |
|---|---|
| Input neurons | 4 |
| Hidden layers | 2 |
| Neurons per hidden layer | 6 |
| Output neurons | 1 |
| Activation function | ReLU |
| Loss function | Mean Squared Error (MSE) |
| Optimizer | Adam |

## 🔄 Model Training

The ANN model is trained using the following configuration:

| Parameter | Value |
|---|---|
| Epochs | 100 |
| Batch size | 32 |
| Optimizer | Adam |
| Loss function | MSE |
| Feature scaling | StandardScaler |
| Training mode | `model.train()` |
| Evaluation mode | `model.eval()` |
| Gradient control | `torch.no_grad()` |

### Training Process

- Forward propagation to generate predictions.
- Calculate loss using Mean Squared Error.
- Backpropagation using `loss.backward()`.
- Update model parameters using `optimizer.step()`.
- Track training and validation losses.
- Save the model checkpoint whenever validation loss improves.

The best model parameters are saved in:

```python
torch.save(model.state_dict(), "best_model.pt")
```

**Note:** The test dataset is used as validation data for monitoring loss and selecting the best model in the current implementation.

## 📈 Training Results

The model was trained for 100 epochs.

| Metric | Result |
|---|---:|
| Initial Training Loss (Epoch 1) | 206,666.41 |
| Initial Validation Loss (Epoch 1) | 205,879.49 |
| Final Training Loss (Epoch 100) | 21.29 |
| Final Validation Loss (Epoch 100) | 19.66 |
| Lowest Validation Loss | 19.45 |
| Best Epoch | 91 |

### Training Observations

- Training and validation losses decreased significantly during the initial epochs.
- The model learned the relationship between input features and energy output.
- Loss values became relatively stable after approximately 40 epochs.
- The lowest validation loss was recorded at epoch 91.
- The best model checkpoint was saved whenever validation loss improved.

## 📉 Loss Visualization

The notebook uses Matplotlib to visualize training and validation loss across epochs.

```python
plt.plot(loss_df["Training Loss"], label="Training Loss")
plt.plot(loss_df["Validation Loss"], label="Validation Loss")

plt.xlabel("Epochs")
plt.ylabel("Losses")
plt.legend()
```

The loss graph shows a significant reduction in both training and validation losses, followed by a relatively stable learning pattern.

## 🧪 Model Evaluation

The model is evaluated using Mean Squared Error (MSE) and the R² score.

### Final Evaluation Results

| Evaluation Metric | Result |
|---|---:|
| Training MSE | 21.1788 |
| Testing MSE | 19.4606 |
| R² Score | 0.9320 |

**R² Score Interpretation:** An R² score of approximately 0.932 indicates that the model explains around 93.2% of the variance in the target variable on the evaluated test dataset.

### Actual vs Predicted Values

The notebook compares predicted energy output with actual energy output.

| Predicted Values | Actual Values |
|---:|---:|
| 435.39 | 433.27 |
| 436.99 | 438.16 |
| 461.23 | 458.42 |
| 476.06 | 480.82 |
| 435.57 | 441.41 |

The comparison demonstrates how closely the model's predictions follow the actual energy output values for these sample observations.

## 💾 Loading the Trained Model

The trained model parameters can be loaded using PyTorch:

```python
model.load_state_dict(torch.load("best_model.pt"))
model.eval()
```

The ANN architecture must be defined before loading the saved parameters.

## 🛠️ Technologies & Libraries

- Python
- PyTorch
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Jupyter Notebook

## 🚀 Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/techwithmanishhq/Power-Plant-Energy-Prediction.git
```

### 2. Navigate to the project folder

```bash
cd Power-Plant-Energy-Prediction
```

### 3. Install required libraries

```bash
pip install pandas numpy torch scikit-learn matplotlib jupyter
```

### 4. Run Jupyter Notebook

```bash
jupyter notebook
```

Open `ANN_Regression.ipynb` and execute the notebook cells.

## 📚 Key Learning Outcomes

Through this project, I practiced:

- Artificial Neural Networks (ANN)
- Deep Learning with PyTorch
- Regression problems
- Data preprocessing and feature scaling
- Train-test splitting
- Tensor operations and DataLoaders
- Forward and backward propagation
- Model optimization using Adam
- Loss tracking and visualization
- Model evaluation using MSE and R²
- Saving and loading trained model parameters

## 👨‍💻 Author

**Manish Gautam**

B.Tech Computer Science & Engineering Student | Aspiring AI/ML Engineer

- GitHub: [@techwithmanishhq](https://github.com/techwithmanishhq)
- LinkedIn: [TechWithManishHQ](https://linkedin.com/in/techwithmanishhq)

**Building the Future, One Project at a Time 🚀**

---

⭐ If you find this project useful, consider giving it a star!