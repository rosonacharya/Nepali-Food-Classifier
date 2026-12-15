
# 🍽️ Nepali Food Image Classification

<p align="center">
  <strong>Deep Learning-Based Recognition of Nepali Food Images</strong>
  <br />
  An interactive image classification system powered by transfer learning.
</p>

<p align="center">
  <a href="https://foodclassifiernepali.streamlit.app/">
    <img src="https://img.shields.io/badge/Live%20Demo-Open%20App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Live Demo" />
  </a>
  <a href="https://github.com/rosonacharya/Nepali-Food-Classifier">
    <img src="https://img.shields.io/badge/GitHub-Source%20Code-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />
  </a>
</p>

---

## 📌 Overview

Nepal is home to a rich culinary heritage, featuring diverse traditional foods from different regions and communities. This project explores the application of **deep learning and transfer learning** to automatically recognize Nepali food items from digital images.

The system uses pretrained image classification architectures, fine-tuned for Nepali food recognition. It also provides an interactive web application where users can upload food images and receive predicted categories with corresponding confidence scores.

## ✨ Key Features

- **Image Classification:** Automatically recognizes Nepali food items from uploaded images.
- **Transfer Learning:** Applies pretrained deep learning architectures to food image recognition.
- **Performance Evaluation:** Assesses classification results using standard evaluation metrics.
- **Interactive Interface:** Provides a simple and user-friendly Streamlit application.
- **Confidence Scores:** Displays the predicted category with its confidence score.
- **Web Accessibility:** Supports access through desktop and mobile web browsers.

## 🚀 Live Demo

<p align="center">
  <a href="https://foodclassifiernepali.streamlit.app/">
    <img src="https://img.shields.io/badge/Try%20the%20Nepali%20Food%20Classifier-Launch%20Application-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white" alt="Launch Application" />
  </a>
</p>

Visit the application, upload an image of a Nepali food item, and view the model's prediction.

**Application:** https://foodclassifiernepali.streamlit.app/

## 🧠 Methodology

The project follows a structured deep learning workflow:

1. **Data Preparation** – Organizing and preparing Nepali food images for experimentation.
2. **Image Preprocessing** – Resizing and normalizing images to meet model input requirements.
3. **Data Augmentation** – Applying image transformations to improve model generalization.
4. **Transfer Learning** – Fine-tuning pretrained deep learning architectures for food classification.
5. **Model Evaluation** – Measuring classification performance using standard evaluation metrics.
6. **Application Development** – Integrating the trained model into a web-based classification system.

## 📊 Evaluation Metrics

Model performance is evaluated using:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall classification correctness. |
| Precision | Measures the correctness of positive predictions. |
| Recall | Measures the ability to identify relevant images. |
| Macro F1-score | Evaluates performance across categories equally. |
| Weighted F1-score | Considers category distribution in the evaluation. |

## 💻 Application Workflow

```text
      Upload Food Image
              │
              ▼
       Image Preprocessing
              │
              ▼
       Trained Deep Learning Model
              │
              ▼
       Food Category Prediction
              │
              ▼
      Category + Confidence Score
```

## 🛠️ Technologies

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=flat&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white" alt="NumPy" />
  <img src="https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white" alt="Scikit-learn" />
</p>

- Python
- PyTorch and Torchvision
- Streamlit
- NumPy
- Pillow
- Scikit-learn
- Matplotlib

## ⚙️ Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/rosonacharya/Nepali-Food-Classifier.git
```

### 2. Navigate to the Project Directory

```bash
cd Nepali-Food-Classifier
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
streamlit run food.py
```

The application will be available in your web browser.

## 📁 Project Structure

```text
Nepali-Food-Classifier/
│
├── Data_loading.ipynb
├── food.py
├── requirements.txt
├── README.md
└── Trained Model Checkpoint
```

## 🎯 Research Significance

This project demonstrates the applicability of transfer learning for automated Nepali food image classification. It contributes to the digital representation of Nepali culinary heritage and illustrates how deep learning can support food recognition through an accessible web-based application.

## 🔮 Future Enhancements

- Expand the collection of Nepali food images.
- Include additional food categories.
- Explore improvements in classification performance.
- Enhance the application interface and user experience.
- Extend the system for broader food recognition applications.

## 🙏 Acknowledgement

The project acknowledges the contributors of publicly available Nepali food image datasets used for research and experimentation.

## 📄 License

Please refer to the repository for applicable licensing and reuse information.

---

<p align="center">
  Developed as a research project focused on deep learning-based recognition of Nepali food images.
  <br />
  <strong>Preserving Nepali Food Heritage Through Artificial Intelligence 🇳🇵</strong>
</p>
