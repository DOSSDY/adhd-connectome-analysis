# ADHD Connectome Analysis

This repository contains machine learning analysis of functional brain connectome data for ADHD classification and prediction. The project implements a multi-task neural network to predict ADHD outcomes and sex from brain connectivity patterns.

## 📁 Project Structure

```
connectomeADHD/
├── CE888_assignment_2401304(Data_exploration) (1).ipynb    # Data exploration and preprocessing
├── CE888_assignment_2401304(Modeling) (1).ipynb            # Model development and evaluation
└── README.md                                                # This file
```

## 📋 Overview

This project analyzes functional connectome matrices to predict ADHD outcomes using machine learning techniques. The analysis includes:

- **Data Exploration**: Comprehensive exploratory data analysis of brain connectivity patterns
- **Feature Engineering**: PCA dimensionality reduction and metadata integration
- **Multi-Task Learning**: Neural network model predicting both ADHD and Sex simultaneously
- **Model Evaluation**: Cross-validation and performance metrics

## 🔬 Methodology

### Data Sources
- **Functional Connectome Matrices**: Brain connectivity data representing connections between brain regions
- **Metadata A & B**: Additional subject information and demographic data
- **Labels**: ADHD outcomes and sex classification labels

### Key Techniques

1. **Dimensionality Reduction**
   - Principal Component Analysis (PCA) to reduce connectome matrix dimensions
   - 181 PCA components extracted from original connectivity features

2. **Feature Integration**
   - Combined PCA components with metadata features
   - Standard scaling for normalization
   - Final feature set: 192 dimensions (181 PCA + metadata)

3. **Multi-Task Neural Network**
   - Shared layers learning common patterns for both tasks
   - Task-specific branches for ADHD and Sex prediction
   - Architecture:
     - Input: 192 features
     - Shared layer: 128 units with L2 regularization and dropout (0.4)
     - ADHD branch: 64 units with dropout (0.3)
     - Sex branch: 32 units with dropout (0.6)
     - Output: Binary classification for both tasks

4. **Model Training**
   - 5-fold stratified cross-validation
   - Early stopping to prevent overfitting
   - Loss weighting: ADHD (1.0), Sex (2.0) to handle class imbalance
   - Adam optimizer with learning rate scheduling

### Performance Metrics

The model is evaluated using:
- **Accuracy**: Overall classification accuracy
- **F1 Score**: Harmonic mean of precision and recall (important for imbalanced datasets)
- **ROC-AUC**: Area under the receiver operating characteristic curve

**Cross-Validation Results:**
- Average ADHD F1 Score: ~0.84
- Model shows good generalization across folds

## 🛠️ Dependencies

### Python Libraries
- `pandas` (2.2.2)
- `numpy` (2.0.2)
- `matplotlib` (3.10.0)
- `seaborn` (0.13.2)
- `scikit-learn` (1.6.1)
- `scipy` (1.14.1)
- `tensorflow` / `keras` (for neural network implementation)

### Additional Libraries
- Feature selection: `mutual_info_classif`, `RFE`
- Preprocessing: `LabelEncoder`, `StandardScaler`, `IterativeImputer`
- Model evaluation: `cross_val_score`, `StratifiedKFold`
- Anomaly detection: `IsolationForest`

## 📊 Notebooks

### 1. Data Exploration (`CE888_assignment_2401304(Data_exploration) (1).ipynb`)

**Sections:**
- Data loading and initial exploration
- Missing value analysis
- Statistical summaries
- Distribution analysis
- Feature correlation analysis
- Outlier detection
- Data preprocessing and cleaning
- Feature selection and engineering

**Key Outputs:**
- Dataset statistics and distributions
- Missing value patterns
- Correlation matrices
- Visualizations of data distributions

### 2. Modeling (`CE888_assignment_2401304(Modeling) (1).ipynb`)

**Sections:**
- Dataset preparation and train/test split
- PCA feature extraction
- Feature integration (PCA + metadata)
- Multi-task neural network architecture
- Cross-validation setup
- Model training and evaluation
- Performance visualization
- Test set predictions

**Key Outputs:**
- Trained multi-task neural network model
- Cross-validation F1 scores
- Training/validation loss and accuracy plots
- Test set performance metrics
- Comparison visualizations

## 🚀 Usage

### Prerequisites

1. Install required Python packages:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy tensorflow
```

2. Ensure you have the following data files:
   - `FUNCTIONAL_CONNECTOME_MATRICES.csv`
   - `METADATA_A.xlsx`
   - `METADATA_B.xlsx`
   - `LABELS.xlsx`

### Running the Analysis

1. **Data Exploration**:
   - Open `CE888_assignment_2401304(Data_exploration) (1).ipynb`
   - Update file paths to point to your data directory
   - Run all cells to perform exploratory data analysis

2. **Modeling**:
   - Open `CE888_assignment_2401304(Modeling) (1).ipynb`
   - Ensure data preprocessing from exploration notebook is complete
   - Run all cells to train and evaluate the model

### Note on Data Paths

The notebooks reference data files from Google Colab paths. You'll need to update the file paths to match your local data directory:

```python
# Update these paths in the notebooks:
data_connectome = pd.read_csv('path/to/FUNCTIONAL_CONNECTOME_MATRICES.csv')
data_a = pd.read_excel('path/to/METADATA_A.xlsx')
data_b = pd.read_excel('path/to/METADATA_B.xlsx')
labels = pd.read_excel('path/to/LABELS.xlsx')
```

## 📈 Results

The multi-task neural network achieves:
- **ADHD Prediction**: High F1 scores (~0.84) indicating good balance between precision and recall
- **Sex Prediction**: Moderate performance, with higher dropout to prevent overfitting
- **Generalization**: Consistent performance across cross-validation folds

## 🔍 Key Findings

1. **Feature Importance**: PCA components capture significant variance in connectome data
2. **Multi-Task Learning**: Shared layers improve efficiency by learning common patterns
3. **Class Imbalance**: Loss weighting helps handle imbalanced classes in the dataset
4. **Regularization**: Dropout and L2 regularization prevent overfitting

## 📝 Notes

- The project was developed in Google Colab with GPU acceleration
- Data files are not included in this repository (see .gitignore)
- Model checkpoints and trained models should be saved separately if needed
- Results may vary based on data preprocessing steps and random seeds

## 👤 Author

**Student ID**: 2401304  
**Course**: CE888

## 📄 License

This project is part of academic coursework. Please respect academic integrity policies.

## 🙏 Acknowledgments

- Course instructors and teaching materials
- Open-source machine learning libraries
- Brain imaging and connectome research community

---

*For questions or issues, please refer to the course materials or contact the course instructor.*

