# Advertising Sales Prediction using Linear Regression

## 📌 Project Overview

This project uses **Machine Learning and Multiple Linear Regression** to predict product **Sales** based on advertising expenditure across three different media:

* 📺 TV
* 📻 Radio
* 📰 Newspaper

The model is trained using the `Advertising` dataset and evaluated using **Mean Squared Error (MSE)** and **Mean Absolute Error (MAE)**.

## 🎯 Objective

The main objective of this project is to understand how advertising spending influences sales and build a regression model that can predict sales from advertising expenditure.

## 📊 Dataset

The project uses `advertising.csv`.

### Features

| Feature     | Description                          |
| ----------- | ------------------------------------ |
| `TV`        | Advertising expenditure on TV        |
| `Radio`     | Advertising expenditure on Radio     |
| `Newspaper` | Advertising expenditure on Newspaper |

### Target

| Target  | Description                                      |
| ------- | ------------------------------------------------ |
| `Sales` | Sales generated from the advertising expenditure |

The notebook loads the dataset using Pandas and verifies the available columns.

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Jupyter Notebook

The notebook imports `LinearRegression`, `train_test_split`, `mean_squared_error`, and `mean_absolute_error` from Scikit-learn.

## 🔄 Machine Learning Workflow

```text
Advertising Dataset
        ↓
Load Dataset
        ↓
Select Features and Target
        ↓
Train-Test Split
        ↓
Linear Regression Model
        ↓
Model Training
        ↓
Sales Prediction
        ↓
Model Evaluation
```

## 🧠 Model

The project uses **Multiple Linear Regression**.

The input features are:

```python
X = df[['TV', 'Radio', 'Newspaper']]
```

The target variable is:

```python
y = df[['Sales']]
```

These features and target are explicitly selected in the notebook.

The dataset is divided into training and testing sets using an **80:20 split**:

```python
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)
```

## 📈 Training

A `LinearRegression` model from Scikit-learn is created and trained using the training data.

```python
model = LinearRegression()

model.fit(X_train, y_train)
```

## 🔮 Prediction

After training, the model predicts sales for the test dataset:

```python
predictions = model.predict(X_test)
```

## 📏 Model Evaluation

The model is evaluated using:

### Mean Squared Error (MSE)

```text
2.907756910271091
```

### Mean Absolute Error (MAE)

```text
1.274826210954934
```

These are the evaluation values produced by the notebook.

## 📁 Project Structure

```text
Advertising-Sales-Prediction/
│
├── advertising.csv
├── adversitemnet.ipynb
└── README.md
```

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-repository-url>
```

### 2. Navigate to the project

```bash
cd Advertising-Sales-Prediction
```

### 3. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 4. Start Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open

```text
adversitemnet.ipynb
```

Make sure `advertising.csv` is available in the same project directory.

## 📌 Results

The Linear Regression model successfully predicts sales using TV, Radio, and Newspaper advertising expenditure.

| Metric              | Result |
| ------------------- | -----: |
| Mean Squared Error  | 2.9078 |
| Mean Absolute Error | 1.2748 |

## 🔮 Future Improvements

Possible improvements to this project include:

* Compare Linear Regression with Random Forest and XGBoost.
* Add data visualization and correlation analysis.
* Perform feature importance analysis.
* Use cross-validation.
* Add R² score for model evaluation.
* Build a Streamlit web application for interactive sales prediction.

## 👨‍💻 Author

**M. Sravan Kumar Varma**

B.Tech – Computer Science Engineering (AI & ML)
