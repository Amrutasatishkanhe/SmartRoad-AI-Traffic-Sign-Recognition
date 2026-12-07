# 🚦 SmartRoad AI – Intelligent Traffic Sign Recognition System

### AI-Powered Traffic Sign Classification Using CNN and TensorFlow

SmartRoad AI is an intelligent traffic sign recognition system developed using Deep Learning and Convolutional Neural Networks (CNN). The project identifies and classifies traffic signs into 43 different categories using image classification techniques.

The system provides an interactive Streamlit application where users can upload traffic sign images, view prediction results, check model confidence, and explore traffic sign categories.

---

## 🎯 Project Objectives

- Develop a CNN-based traffic sign classification model.
- Recognize 43 different traffic sign categories.
- Improve classification performance using data augmentation.
- Display prediction confidence and Top-3 predictions.
- Maintain prediction history using SQLite.
- Provide an interactive and user-friendly application.

## ✨ Key Features

- **AI Traffic Sign Recognition:** Predicts traffic signs from uploaded images.
- **43 Sign Categories:** Supports 43 traffic sign classes.
- **Confidence Score:** Displays model prediction confidence.
- **Top-3 Predictions:** Shows the three most likely classifications.
- **Prediction History:** Stores previous predictions using SQLite.
- **Analytics Dashboard:** Displays prediction statistics and insights.
- **Traffic Sign Library:** Explore all 43 supported traffic sign categories.
- **Model Intelligence:** View model performance and comparison.

## 🧠 Model Performance

The final CNN V2 model achieved the following results on the original test dataset:

| Metric | Result |
|---|---:|
| Test Accuracy | **98.66%** |
| Macro F1-Score | 97.94% |
| Weighted F1-Score | 98.64% |
| Total Test Images | 12,630 |
| Correct Predictions | 12,461 |
| Incorrect Predictions | 169 |
| Number of Classes | 43 |
| Model Parameters | 162,443 |

## 📊 Dataset Information

The project uses the German Traffic Sign Recognition Benchmark (GTSRB) dataset.

- Training Images: 39,209
- Testing Images: 12,630
- Total Classes: 43
- Image Input Size: 64 × 64 pixels
- Image Format: RGB

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Deep Learning | TensorFlow, Keras |
| Image Processing | OpenCV, Pillow |
| Data Analysis | NumPy, Pandas |
| Visualization | Matplotlib |
| Web Application | Streamlit |
| Database | SQLite |
| Development Environment | Jupyter Notebook |

## 🏗️ Project Workflow

1. Dataset Collection
2. Exploratory Data Analysis (EDA)
3. Image Preprocessing and Normalization
4. Train and Validation Split
5. CNN Model Development
6. Model Training and Optimization
7. Model Evaluation
8. Final Model Selection
9. Streamlit Application Development
10. Prediction History and Analytics

## 📂 Repository Structure

```text
SmartRoad-AI-Traffic-Sign-Recognition/
│
├── SmartRoad_AI_Final_Capstone.ipynb
│
└── README.md
```

The submitted Jupyter Notebook contains the project implementation and application development workflow.

## 🚀 How to Run the Project

1. Clone the repository:

```bash
git clone https://github.com/Amrutasatishkanhe/SmartRoad-AI-Traffic-Sign-Recognition.git
```

2. Open the project notebook:

```bash
jupyter notebook
```

3. Open `SmartRoad_AI_Final_Capstone.ipynb`.

4. Install the required dependencies if they are not already installed:

```bash
pip install tensorflow opencv-python numpy pandas matplotlib pillow streamlit scikit-learn
```

5. Follow the notebook cells in sequence. Ensure the dataset is available at the path configured in the notebook.

6. Run the application setup and launch cells to start the Streamlit application.

## 🔮 Future Enhancements

- Real-time traffic sign recognition using webcam.
- Integration with live video streams.
- Mobile application integration.
- Support for additional traffic sign datasets.
- Model optimization for edge devices.

## ⚠️ Disclaimer

SmartRoad AI is an academic and demonstration project for traffic sign image classification. It is not certified or intended for use as a safety-critical autonomous driving system.

## 👨‍💻 Project Information

**Project Name:** SmartRoad AI – Intelligent Traffic Sign Recognition System

**Domain:** Artificial Intelligence & Machine Learning

**Project Type:** Deep Learning / Computer Vision

**Model:** CNN V2

---

⭐ If you find this project interesting, consider giving the repository a star!

**SmartRoad AI – Making Roads Smarter Through Artificial Intelligence.**
