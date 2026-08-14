# 🏛️ Landmark Recognition Using Custom CNN

## 📌 Project Overview

Landmark Recognition is a deep learning-based image classification project developed to identify different landmarks from images. The project uses a **Custom Convolutional Neural Network (CNN)** to learn visual features such as edges, shapes, textures, and patterns from landmark images and classify them into their respective categories.

Unlike transfer-learning approaches that use pretrained architectures such as ResNet, VGG, or MobileNet, this project uses a **custom-built CNN architecture** trained directly on the landmark dataset.

## 🎯 Objectives

* Build an image classification system for landmark recognition.
* Preprocess landmark images for deep learning.
* Train a custom CNN model to recognize different landmark categories.
* Evaluate the performance of the trained model.
* Test the model on unseen images.

## 🗂️ Project Workflow

```text
Landmark Images
       ↓
Data Collection
       ↓
Data Preprocessing
       ↓
Image Resizing & Normalization
       ↓
Data Augmentation
       ↓
Custom CNN
       ↓
Model Training
       ↓
Model Evaluation
       ↓
Landmark Prediction
```

## 🧠 Model Architecture

A **Custom CNN (Convolutional Neural Network)** is used for this project.

The CNN learns image features through convolutional layers. Pooling layers help reduce the spatial dimensions of the feature maps while retaining important information. The extracted features are then passed through fully connected layers, and the final classification layer predicts the corresponding landmark category.

The model was designed and trained specifically for this project rather than using a pretrained CNN architecture.

## 🔧 Data Preprocessing

The images are preprocessed before being provided to the CNN model. The preprocessing pipeline includes:

* Resizing images to a common input size.
* Normalizing image pixel values.
* Preparing the class labels.
* Creating suitable training and validation/test data.
* Applying data augmentation where required.

These steps help provide consistent input to the model and improve its ability to generalize to new images.

## 🔄 Data Augmentation

Data augmentation is used to increase the diversity of the training images. Different transformations can create variations of existing images, helping the CNN learn more robust visual features and reduce dependence on the exact appearance of the training images.

## 🏋️ Model Training

The custom CNN is trained using the prepared landmark image dataset. During training, the model learns to minimize the classification loss by adjusting its trainable parameters. Training performance is monitored using training and validation metrics to understand how well the model learns from the data.

## 📊 Model Evaluation

After training, the model is evaluated using images that were not used during the training process. This helps measure how well the CNN can generalize to unseen landmark images.

The project evaluates the model using classification performance metrics and visualizations such as accuracy/loss curves and prediction results, where applicable.

> **Note:** Add the exact accuracy, loss, number of classes, and other final metrics from your notebook here before publishing the repository.

## 🖼️ Prediction

The trained CNN can receive a new landmark image as input and predict the corresponding landmark class. This demonstrates the model's ability to apply the visual patterns learned during training to previously unseen images.

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* Convolutional Neural Network (CNN)
* NumPy
* Pandas
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 📁 Project Structure

```text
Landmark-Recognition/
│
├── Landmark-recognation.ipynb
├── README.md
│
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
└── results/
    ├── accuracy.png
    ├── loss.png
    └── predictions/
```

*Update the folder structure according to the files you actually upload to GitHub.*

## 🚀 How to Run

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd Landmark-Recognition
```

### 2. Install the required libraries

```bash
pip install tensorflow numpy pandas matplotlib scikit-learn jupyter
```

### 3. Open the notebook

```bash
jupyter notebook Landmark-recognation.ipynb
```

### 4. Run the notebook

Run the cells sequentially to perform preprocessing, train the custom CNN, evaluate the model, and generate predictions.

## 📈 Results

The custom CNN was successfully developed for the landmark recognition task. The model learns visual characteristics from the training images and uses those learned features to classify landmark images.

**Final performance:** Add the actual accuracy and evaluation results obtained from the notebook here.

## 💡 Key Learnings

Through this project, I gained practical experience in:

* Image preprocessing
* Computer vision
* CNN architecture design
* Image classification
* Data augmentation
* Deep learning model training
* Model evaluation
* Prediction on unseen images

## 🔮 Future Improvements

The project can be further improved by:

* Increasing the size and diversity of the dataset.
* Improving class balance.
* Performing more extensive hyperparameter tuning.
* Experimenting with deeper CNN architectures.
* Comparing the custom CNN with pretrained transfer-learning models.
* Deploying the trained model as a web application.
