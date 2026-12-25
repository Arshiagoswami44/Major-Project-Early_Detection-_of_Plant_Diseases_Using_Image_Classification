# 🌱 Early Detection of Plant Diseases Using Image Classification

An AI-powered plant disease detection system that uses Deep Learning and Image Classification to identify plant diseases from leaf images. The system aims to help users detect plant diseases at an early stage by uploading an image of a plant leaf and receiving an automated prediction.

---

## 👥 Team Members

| S. No. | Name | Roll Number | Role |
|:---:|---|:---:|:---:|
| 1 | Arshia Goswami | 2301730051 | **Team Leader** |
| 2 | Vineet Yadav | 2301730053 | Member |
| 3 | Harsh Choudhary | 2301730034 | Member |
| 4 | Harsh Mehto | 2301730054 | Member |

---

## 📌 Project Overview

Agriculture plays an important role in the economy, but plant diseases can significantly affect crop quality and production. Identifying plant diseases manually can be time-consuming and often requires expert knowledge.

This project proposes an automated plant disease detection system using Artificial Intelligence, Deep Learning, and Image Classification techniques.

The system will analyse uploaded plant leaf images and classify them into healthy or diseased categories. It will use a Convolutional Neural Network (CNN) model to identify patterns and symptoms associated with different plant diseases.

The main aim is to provide a simple, efficient, and user-friendly solution for early identification of plant diseases.

## 🎯 Project Objectives

- To develop an automated plant disease detection system using image classification.
- To identify plant diseases through leaf images.
- To classify plant leaves into healthy and diseased categories.
- To apply deep learning techniques for image recognition and classification.
- To improve the speed and efficiency of plant disease identification.
- To provide a user-friendly interface for uploading images and displaying prediction results.

## 💡 Key Features

1. **Image Upload:** Users can upload images of plant leaves.
2. **Image Preprocessing:** Images are resized and normalized before classification.
3. **Disease Detection:** The trained CNN model analyses the uploaded image.
4. **Image Classification:** The system predicts the corresponding plant disease category.
5. **Prediction Result:** Displays the predicted disease name and confidence score.
6. **User-Friendly Interface:** Simple interface developed using Streamlit.

## ⚙️ Proposed Methodology

The project will follow these steps:

1. **Dataset Collection:** Collect healthy and diseased plant leaf images from publicly available datasets.
2. **Data Preprocessing:** Resize images, normalize pixel values, and prepare the dataset.
3. **Model Development:** Develop a CNN-based image classification model.
4. **Model Training:** Train the model using labelled plant leaf images.
5. **Model Evaluation:** Evaluate the model using accuracy, precision, recall, and F1-score.
6. **Prediction:** Use the trained model to predict diseases from new leaf images.
7. **Web Application:** Integrate the trained model into a Streamlit-based application.

## 🛠️ Technologies Used

| Category | Technology |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Model Architecture | Convolutional Neural Network (CNN) |
| Image Processing | OpenCV, Pillow |
| Data Processing | NumPy, Pandas |
| Data Visualization | Matplotlib, Seaborn |
| Frontend / Interface | Streamlit |
| Development Environment | Google Colab, VS Code |
| Dataset | PlantVillage Dataset |

## 📂 Dataset

The project will use the **PlantVillage Dataset**, a publicly available collection of plant leaf images containing healthy and diseased samples.

The dataset will be used for:
- Training the deep learning model.
- Validating model performance.
- Testing disease classification on unseen images.

Dataset source: https://www.kaggle.com/datasets/emmarex/plantdisease

## 🧠 Model Architecture

The project will use a Convolutional Neural Network (CNN).

CNN is a deep learning architecture commonly used for image classification. It automatically learns visual features such as edges, shapes, textures, and patterns from images.

The basic architecture will include:

- Input Layer
- Convolutional Layers
- ReLU Activation Function
- Max Pooling Layers
- Flatten Layer
- Fully Connected (Dense) Layers
- Output Layer with Softmax Activation

## 🔄 Project Workflow

1. User uploads a plant leaf image.
2. The system preprocesses the image.
3. The processed image is passed to the trained CNN model.
4. The model analyses the image features.
5. The system predicts the plant disease category.
6. The prediction result is displayed to the user.

## 💻 Installation and Setup

### Prerequisites

- Python 3.9 or above
- VS Code or Google Colab
- Basic knowledge of Python

### Step 1: Clone the Repository

```bash
git clone <your-github-repository-url>
```

### Step 2: Navigate to the Project Directory

```bash
cd plant-disease-detection
```

### Step 3: Install Required Libraries

```bash
pip install tensorflow streamlit numpy pandas matplotlib seaborn opencv-python pillow scikit-learn
```

### Step 4: Run the Application

```bash
streamlit run app.py
```

**Note:** The application can be run after the model training and integration files have been prepared.

## 📁 Project Structure

```text
Plant-Disease-Detection/
│
├── dataset/
│   ├── train/
│   ├── validation/
│   └── test/
│
├── models/
│   └── plant_disease_model.keras
│
├── app.py
│
├── train_model.py
│
├── requirements.txt
│
├── README.md
│
└── notebooks/
    └── model_training.ipynb
```

*This is the proposed project structure. Files and folders will be added as development progresses.*

## 📊 Expected Outcome

The expected outcome of this project is a functional AI-based web application that can:

- Accept plant leaf images from users.
- Identify healthy and diseased plant leaves.
- Predict the disease category based on image features.
- Display classification results and confidence scores.
- Provide a simple and accessible interface for plant disease identification.

Actual model performance will be reported after training and testing.

## 🚀 Future Scope

The project can be enhanced in the future through:

- Adding support for more plant species and disease categories.
- Improving prediction performance using advanced deep learning models.
- Supporting real-world field images with different lighting and backgrounds.
- Adding multilingual support for farmers.
- Providing basic disease prevention and management information.
- Developing an Android mobile application.
- Integrating a database to maintain previous detection records.

## ⚠️ Limitations

- Prediction accuracy depends on the quality and diversity of the training dataset.
- Images captured in real-world environments may produce different results from controlled dataset images.
- The system's predictions should be treated as preliminary indications and not as a substitute for expert agricultural diagnosis.

## 👩‍💻 Contributors

This project is developed by a team of four members as part of the university major project.

- **Arshia Goswami** – Team Leader
- **Vineet Yadav** – Team Member
- **Harsh Choudhary** – Team Member
- **Harsh Mehto** – Team Member

---


**Project Name:** Early Detection of Plant Diseases Using Image Classification

**Project Domain:** Artificial Intelligence and Machine Learning

**Project Type:** Major Academic Project
