# Brain-Tumor-Detection-Using-MobileNet
Brain tumor classification using MobileNetV2 transfer learning on MRI images.
# Brain Tumor Detection Using Transfer Learning

## 📌 Project Overview

This project focuses on classifying brain tumors from MRI scans using deep learning and transfer learning. The project uses the **MobileNetV2** model, pre-trained on **ImageNet**, as a feature extractor and fine-tunes it for brain MRI image classification.

Data augmentation techniques are used to improve model generalization by introducing variations in the training images and reducing the chance of overfitting.

The model classifies MRI images into four categories:

* Glioma
* Meningioma
* Pituitary
* No Tumor

## 🧠 Model Architecture

The project uses MobileNetV2 without its original classification head and adds custom layers for the four-class classification task.

```text
MRI Image (224 × 224)
        ↓
MobileNetV2 (ImageNet Pre-trained)
        ↓
Global Average Pooling
        ↓
Dense Layer (128 neurons, ReLU)
        ↓
Dropout (30%)
        ↓
Softmax Output Layer
        ↓
4 Classes
```

## 📊 Dataset

The dataset consists of MRI images categorized into four classes:

* **Glioma**
* **Meningioma**
* **Pituitary**
* **No Tumor**

The dataset is stored in Google Drive and accessed through Google Colab.

* **Total images:** 7,134
* **Training images:** 5,739
* **Validation images:** 1,434
* **Split:** 80% training / 20% validation

## 🔄 Data Preprocessing

The MRI images are preprocessed to make them suitable for the MobileNetV2 model.

The preprocessing steps include:

* Resizing images to **224 × 224 pixels**
* Rescaling image pixel values
* Rotation-based augmentation
* Zoom augmentation
* Horizontal flipping
* Splitting the dataset into training and validation sets

These augmentation techniques introduce variations in the training data and help improve model generalization.

## 🚀 Training and Fine-Tuning

The training process consists of two stages.

### Stage 1: Transfer Learning

The pre-trained MobileNetV2 base model is initially frozen, and the custom classification layers are trained for **10 epochs**.

### Stage 2: Fine-Tuning

Some layers of the MobileNetV2 base model are then unfrozen and trained for an additional **15 epochs** using a lower learning rate.

This allows the model to adapt the pre-trained features to the brain MRI classification task.

## 📈 Results

The model was evaluated using categorical cross-entropy loss and accuracy.

### Final Validation Accuracy

**95.75%**

The project also includes visualizations of predictions using Matplotlib, allowing actual and predicted results to be compared.

## 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* MobileNetV2
* NumPy
* Matplotlib
* Google Colab
* Google Drive

## ▶️ How to Run

1. Open the Jupyter Notebook in Google Colab.
2. Mount Google Drive.
3. Place the brain MRI dataset in the required Google Drive location.
4. Load and preprocess the MRI images.
5. Initialize the pre-trained MobileNetV2 model.
6. Train the custom classification layers.
7. Fine-tune selected layers of MobileNetV2.
8. Evaluate the model using the validation dataset.
9. Visualize the model predictions.

## 📝 Conclusion

This project successfully implements transfer learning for brain tumor classification using MRI scans. The combination of the pre-trained MobileNetV2 model and custom classification layers provides an efficient approach for classifying MRI images into four categories.

The final model achieved a **95.75% validation accuracy**, demonstrating promising classification performance on the validation dataset.

> **Note:** This project is intended for educational and research purposes and is not a clinically validated medical diagnostic system.
