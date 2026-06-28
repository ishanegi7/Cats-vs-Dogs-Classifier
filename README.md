# 🐱🐶 Cats vs Dogs Image Classifier using CNN

A complete **Deep Learning** project that builds, trains, and evaluates a **Convolutional Neural Network (CNN)** using **TensorFlow/Keras** to classify images as **Cats** or **Dogs**. The dataset is automatically downloaded from **Kaggle**, and the project includes preprocessing, model training, evaluation, visualization, and prediction on custom images.

---

## 📌 Features

* ✅ Automatic dataset download using Kaggle API
* ✅ Image preprocessing and normalization
* ✅ Custom CNN architecture with Batch Normalization & Dropout
* ✅ Training and validation accuracy/loss visualization
* ✅ Predicts whether a given image is a **Cat** or a **Dog**
* ✅ Built using TensorFlow & Keras

---

# 📂 Project Structure

```
Cats-vs-Dogs-CNN/
│
├── Cats_vs_Dogs_Classifier.ipynb
├── README.md
├── kaggle.json              # Kaggle API credentials (Do NOT upload to GitHub)
└── sample_images/
      ├── cat.jpg
      └── dog.jpg
```

---

# 🚀 Getting Started

## 1️⃣ Clone the Repository

```bash
git clone https://github.com/ishanegi7/Cats-vs-Dogs-CNN.git

cd Cats-vs-Dogs-CNN
```

---

## 2️⃣ Install Dependencies

```bash
pip install tensorflow matplotlib opencv-python kaggle
```

---

## 3️⃣ Kaggle Dataset Setup

Download your **kaggle.json** file from your Kaggle account.

Go to:

**Kaggle → Account → API → Create New API Token**

Upload the downloaded **kaggle.json** file into your Colab environment or project directory.

Run:

```bash
mkdir -p ~/.kaggle

cp kaggle.json ~/.kaggle/

chmod 600 ~/.kaggle/kaggle.json
```

Download the dataset:

```bash
kaggle datasets download -d salader/dogs-vs-cats
```

Extract the downloaded ZIP file before running the notebook.

---

# 📊 Dataset

**Dataset:** Dogs vs Cats

* 🐱 Cat Images
* 🐶 Dog Images

The dataset is automatically loaded using:

```python
keras.utils.image_dataset_from_directory()
```

---

# 🏗️ Data Preprocessing

The preprocessing pipeline includes:

* Image resizing to **256 × 256**
* Batch size of **32**
* RGB image loading
* Pixel normalization

```python
image = image / 255.0
```

This scales pixel values from **[0,255] → [0,1]**, improving training stability and convergence.

---

# 🧠 CNN Architecture

| Layer               | Details                         |
| ------------------- | ------------------------------- |
| Conv2D              | 32 Filters, ReLU                |
| Batch Normalization | Stabilizes training             |
| MaxPooling2D        | Pool Size (2×2)                 |
| Conv2D              | 64 Filters, ReLU                |
| Batch Normalization | —                               |
| MaxPooling2D        | Pool Size (2×2)                 |
| Conv2D              | 128 Filters, ReLU               |
| Batch Normalization | —                               |
| MaxPooling2D        | Pool Size (2×2)                 |
| Flatten             | Converts feature maps to vector |
| Dense               | 128 Units, ReLU                 |
| Dropout             | 10%                             |
| Dense               | 64 Units, ReLU                  |
| Dropout             | 10%                             |
| Output              | 1 Unit, Sigmoid                 |

---

# ⚙️ Model Compilation

```python
optimizer = Adam()

loss = BinaryCrossentropy()

metrics = ['accuracy']
```

---

# 🏋️ Model Training

```python
history = model.fit(
    train_ds,
    validation_data=validation_ds,
    epochs=10
)
```

Training includes:

* Training Accuracy
* Validation Accuracy
* Training Loss
* Validation Loss

---

# 📈 Training Results

The notebook automatically plots:

* 📈 Accuracy vs Epoch
* 📉 Loss vs Epoch

These graphs help monitor model performance and detect overfitting.

---

# 🔍 Prediction on Custom Images

Test any image by providing its path.

```python
image_path = "/content/cat.jpg"
```

The pipeline automatically:

* Loads the image
* Resizes it to **256×256**
* Normalizes pixel values
* Predicts the class

Output:

```
Prediction: It's a CAT! 🐱
```

or

```
Prediction: It's a DOG! 🐶
```

---

# 🛠️ Technologies Used

* Python
* TensorFlow
* Keras
* OpenCV
* NumPy
* Matplotlib
* Kaggle API

---

# 📦 Requirements

```
tensorflow
opencv-python
matplotlib
numpy
kaggle
```

Install everything with:

```bash
pip install -r requirements.txt
```

---

# 🎯 Future Improvements

* Transfer Learning (VGG16, ResNet50, EfficientNet)
* Data Augmentation
* Early Stopping
* Model Checkpointing
* Hyperparameter Tuning
* Deploy with Streamlit or Flask
* Export model as TensorFlow Lite for mobile applications

---

# 📸 Sample Prediction

| Image        | Prediction |
| ------------ | ---------- |
| 🐱 Cat Image | Cat        |
| 🐶 Dog Image | Dog        |

---

# 🤝 Contributing

Contributions, suggestions, and improvements are always welcome.

1. Fork the repository
2. Create a new branch
3. Commit your changes
4. Push to your branch
5. Open a Pull Request

---

# ⭐ Support

If you found this project useful, consider giving it a ⭐ on GitHub. It helps others discover the project and motivates future improvements.

---

# 📄 License

This project is licensed under the **MIT License**.

Feel free to use, modify, and distribute it for educational and personal purposes.


