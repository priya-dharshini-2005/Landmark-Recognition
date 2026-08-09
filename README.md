# Google Landmark Recognition Using Deep Learning

## 📌 Project Overview

This project focuses on **Google Landmark Recognition**, an image classification task where a deep learning model identifies the landmark represented in an input image.

The project uses **TensorFlow/Keras** and an **EfficientNetB0 pretrained model** for transfer learning. Data augmentation, class weighting, early stopping, learning-rate reduction, and fine-tuning are used to improve model generalization.

## 🎯 Objectives

* Build an image classification model for landmark recognition.
* Preprocess and resize landmark images.
* Apply data augmentation to improve model generalization.
* Handle class imbalance using class weights.
* Use a pretrained **EfficientNetB0** model for feature extraction.
* Fine-tune the pretrained model for the landmark classification task.
* Evaluate the model using training and validation performance.

## 🗂️ Dataset

The project uses a Google Landmark Recognition dataset containing images belonging to multiple landmark classes.

The dataset is organized using image paths and corresponding landmark IDs.

The notebook performs:

* Image loading
* Image resizing
* Label encoding
* Training/validation splitting
* Class distribution analysis
* Image visualization
* TensorFlow dataset creation

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* NumPy
* Pandas
* OpenCV
* Matplotlib
* Scikit-learn
* Jupyter Notebook

## 🧠 Model Architecture

The project uses **EfficientNetB0** with ImageNet pretrained weights.

### Architecture

```text
Input Image
     ↓
Data Augmentation
     ↓
EfficientNetB0
(Pretrained on ImageNet)
     ↓
Global Average Pooling
     ↓
Dropout
     ↓
Dense Classification Layer
     ↓
Landmark Class Prediction
```

Initially, the pretrained EfficientNetB0 layers are frozen and used as a feature extractor.

The model is then fine-tuned by unfreezing the final layers of EfficientNetB0 with a smaller learning rate.

## 🔄 Data Augmentation

The project applies augmentation techniques including:

* Random horizontal flipping
* Random rotation
* Random zoom
* Random contrast

These transformations help the model become more robust to variations in the input images.

## ⚖️ Handling Class Imbalance

The dataset contains classes with different numbers of images.

To reduce the effect of class imbalance, **class weights** are calculated and passed during model training.

This helps give more importance to classes with fewer training samples.

## 🚀 Training Strategy

Training is performed in two phases.

### Phase 1 — Transfer Learning

The EfficientNetB0 backbone is frozen and only the classification layer is trained.

```text
EfficientNetB0 → Frozen
Classification Head → Trainable
```

### Phase 2 — Fine-Tuning

The pretrained backbone is partially unfrozen and the final layers are fine-tuned using a smaller learning rate.

```text
EfficientNetB0 → Partially Trainable
Classification Head → Trainable
```

## 📉 Training Callbacks

The project uses:

* Early Stopping
* ReduceLROnPlateau
* Model Checkpointing

These callbacks help prevent unnecessary training and preserve the best-performing model.

## 🧹 Notebook Improvements

Several issues in the original notebook were fixed during development:

* Completed the `create_model()` function.
* Fixed missing augmentation-layer imports.
* Removed the duplicate `RandomFlip` layer.
* Removed duplicate class-weight calculations.
* Passed `class_weights`, `train_ds`, and `val_ds` explicitly to the training function.
* Corrected image resizing issues caused by `IMG_SIZE`.
* Fixed TensorFlow/Keras loss configuration.
* Added transfer learning and fine-tuning stages.

## 📊 Model Evaluation

The notebook evaluates the model using:

* Training loss
* Training accuracy
* Validation loss
* Validation accuracy

The training history can also be visualized to understand model learning and overfitting.

## 📁 Project Structure

```text
Google-Landmark-Recognition/
│
├── google-landmark-recognation.ipynb
├── best_landmark_model.keras
├── README.md
│
└── dataset/
    ├── train/
    └── validation/
```

> The complete dataset is not included in this repository because of its large size.

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone <your-github-repository-url>
cd Google-Landmark-Recognition
```

### 2. Install dependencies

```bash
pip install tensorflow numpy pandas matplotlib opencv-python scikit-learn
```

### 3. Open the notebook

```bash
jupyter notebook google-landmark-recognation.ipynb
```

### 4. Configure the dataset path

Update the dataset/image paths in the notebook according to your local or cloud environment.

### 5. Run the notebook

Execute the cells in order to:

1. Load the dataset
2. Preprocess images
3. Encode labels
4. Create TensorFlow datasets
5. Build the EfficientNetB0 model
6. Train the classification head
7. Fine-tune the pretrained model
8. Evaluate the model

## 📌 Key Learning Outcomes

Through this project, I worked with:

* Image classification
* CNN-based computer vision
* Transfer learning
* EfficientNetB0
* Data augmentation
* Class imbalance
* Class weighting
* TensorFlow `tf.data`
* Model fine-tuning
* Learning-rate scheduling
* Model checkpointing
* Deep learning model evaluation

## 🔮 Future Improvements

Possible improvements include:

* Increasing the number of training images for underrepresented landmark classes.
* Further tuning EfficientNetB0 layers.
* Experimenting with EfficientNetB1/B2 or other pretrained architectures.
* Improving image preprocessing.
* Performing more detailed per-class evaluation.
* Using additional evaluation metrics and confusion-matrix analysis.
* Deploying the trained model as a web application or API.

⭐ If you find this project useful, consider giving the repository a star!
