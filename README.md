# Deep Learning-Based Motor Fault Diagnosis Using Vibration Signals

## Project Overview

This project investigates the use of deep learning for automatic fault diagnosis of an asynchronous motor using vibration signals.

The goal is to classify normal and faulty motor operating conditions directly from raw vibration measurements and compare the performance and complexity of different neural network architectures.

Three models are evaluated:

1. Multilayer Perceptron (MLP)
2. Basic 1D Convolutional Neural Network (1D CNN)
3. Improved 1D Convolutional Neural Network

This project was completed for **CMPE 401 — Deep Learning for Engineers**.

## Dataset

The project uses the **VIBRATION DATA IUT DOUALA** dataset.

The raw vibration dataset contains approximately **1.8 million vibration measurements** with the following information:

- Time
- Vibration measurement
- Motor fault type
- Operating speed level

Fault type and operating speed were combined to create **9 classification classes**.

The raw vibration signals were used to train the deep learning models rather than the provided pre-extracted statistical features.

## Data Preprocessing

The raw vibration signals were prepared using the following procedure:

- Each signal was divided into non-overlapping windows of **512 samples**.
- **390 windows** were created for each class.
- The resulting dataset contained **3,510 vibration windows**.
- Class labels were converted to numerical labels using label encoding.
- A chronological split was performed separately for each class:
  - 70% training
  - 15% validation
  - 15% testing
- Final dataset sizes:
  - Training: **2,457 samples**
  - Validation: **522 samples**
  - Testing: **531 samples**
- Input values were standardized using the mean and standard deviation calculated from the training set only.
- Only the training set was shuffled after splitting.

An additional exact-duplicate check was performed to verify that identical vibration windows did not appear across the training, validation, and test sets.

## Models

### 1. Multilayer Perceptron

The MLP was used as the baseline model.

Architecture:

- 512-sample input
- Dense layer with 128 neurons
- 30% dropout
- Dense layer with 64 neurons
- 30% dropout
- 9-class softmax output

Total parameters: **74,505**

### 2. Basic 1D CNN

The basic CNN was designed to learn local patterns directly from the vibration signal.

Architecture:

- 1D convolution with 32 filters
- Max pooling
- 1D convolution with 64 filters
- Max pooling
- Flatten layer
- Dense layer with 64 neurons
- 30% dropout
- 9-class softmax output

Total parameters: **523,145**

### 3. Improved 1D CNN

A more parameter-efficient CNN was developed using additional convolutional layers, batch normalization, and global average pooling.

Architecture:

- 1D convolution with 32 filters
- Batch normalization
- Max pooling
- 1D convolution with 64 filters
- Batch normalization
- Max pooling
- 1D convolution with 128 filters
- Batch normalization
- Global average pooling
- Dense layer with 64 neurons
- 30% dropout
- 9-class softmax output

Total parameters: **45,001**

## Training

All models were trained using:

- TensorFlow / Keras
- Adam optimizer
- Sparse categorical cross-entropy loss
- Accuracy as the main training metric
- Maximum of 100 epochs
- Batch size of 32
- Early stopping based on validation loss
- Best model weights restored automatically

## Results

| Model | Parameters | Best Validation Accuracy | Test Accuracy | Precision | Recall | F1 Score |
|---|---:|---:|---:|---:|---:|---:|
| MLP | 74,505 | 100.00% | **100.00%** | 100.00% | 100.00% | 100.00% |
| Basic 1D CNN | 523,145 | 99.81% | **99.25%** | 99.26% | 99.25% | 99.25% |
| Improved 1D CNN | 45,001 | 97.32% | **97.36%** | 97.36% | 97.36% | 97.36% |

## Key Findings

The MLP achieved the highest test accuracy of **100%** on the held-out test partition.

The Basic 1D CNN also achieved very high performance with a test accuracy of **99.25%**, but required substantially more parameters than the other models.

The Improved 1D CNN achieved a test accuracy of **97.36%** while using only **45,001 parameters**. This represents approximately a **91.4% reduction in parameter count** compared with the Basic 1D CNN.

The results demonstrate a trade-off between classification performance and model complexity. Although the Improved CNN did not achieve the highest accuracy, it provided a much more parameter-efficient architecture.

The 100% MLP result should be interpreted as performance on the held-out windows from this dataset and does not necessarily indicate perfect generalization to vibration signals collected from different motors or operating environments.

## Repository Structure

```text
CMPE401-Motor-Fault-Diagnosis/
│
├── README.md
├── CMPE401_SelfDefined_MotorFault_Diagnosis.ipynb
├── requirements.txt
│
└── results/
    └── motor_fault_model_comparison.csv
```

## Requirements

The main Python libraries used in this project are:

- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- TensorFlow / Keras

They are also listed in `requirements.txt`.

## How to Run the Project

1. Download the **VIBRATION DATA IUT DOUALA** dataset.

2. The notebook expects the following dataset files:

```text
donnees_vibratoires_simulees.csv
features_vibration.csv
```

3. Upload the files to Google Drive.

4. Open:

```text
CMPE401_SelfDefined_MotorFault_Diagnosis.ipynb
```

in Google Colab.

5. Update the `PROJECT_DIR` variable in the notebook if the dataset is stored in a different Google Drive folder.

6. Run the notebook cells sequentially from the beginning.

The notebook will:

- Load and explore the dataset
- Construct the 9 classification classes
- Segment raw vibration signals into 512-sample windows
- Create the training, validation, and test sets
- Normalize the data
- Train the MLP
- Train the Basic 1D CNN
- Train the Improved 1D CNN
- Evaluate all three models
- Generate classification reports and confusion matrices
- Compare test accuracy and model complexity
- Save the final experimental results

## Trained Models

The notebook contains the complete code required to reproduce all three trained models.

After training, the models can be saved as:

```text
mlp_motor_fault_model.keras
basic_cnn_motor_fault_model.keras
improved_cnn_motor_fault_model.keras
```

The trained model files are not included directly in this repository, but they can be reproduced by running the notebook.

## Experimental Results

The final model comparison is provided in:

```text
results/motor_fault_model_comparison.csv
```

More detailed training curves, classification reports, confusion matrices, and model comparisons are available directly in the Jupyter notebook.

## Course

**CMPE 401 — Deep Learning for Engineers**  
**Self-Defined Project**
