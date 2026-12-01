<div align="center">

# KrishiMitra: AI Farming Assistant

**Crop recommendation, leaf-disease detection from a photo and a Hindi/English farming chatbot, running fully in the browser**

<p><img<img src="images/demo.gif" alt="KrishiMitra demo: crop recommendation, leaf disease detection and the bilingual chatbot" width="880"></p>

[![Live demo](https://img.shields.io/badge/Live%20demo-Hugging%20Face-FFD21E?style=for-the-badge&logo=huggingface&logoColor=black)](https://nitubhall-krishimitra.static.hf.space)
[![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)](#architecture)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](#architecture)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)](#architecture)
[![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)](#architecture)
[![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white)](#architecture)

| Crop model | Leaf disease CNN | Chatbot |
| :---: | :---: | :---: |
| **99.5%** test accuracy | **91.1%** test accuracy | **28** intents, Hindi + English |

</div>

A farming assistant with three machine learning models. Built by [Maffi Bhall](https://maffi-devi.github.io/) as the major project for NIELIT A-Level (IT), Artificial Intelligence specialisation.

**Live demo:** [nitubhall-krishimitra.static.hf.space](https://nitubhall-krishimitra.static.hf.space) (runs in any browser, nothing to install)

> This repository is a project showcase: results, screenshots and design. The source code is private while the project is under academic evaluation.

## What it does

| Module | Input | Output | Technique |
| --- | --- | --- | --- |
| Crop recommendation | Soil N, P, K, pH, temperature, humidity, rainfall | Best crop out of 22 | Supervised ML, 7 classifiers compared |
| Leaf disease detection | Photo of a leaf (tomato, potato, maize, capsicum) | Disease out of 19 classes, cause and treatment | CNN, MobileNetV2 transfer learning, OpenCV preprocessing |
| Farming chatbot | Question in English, Hindi or Hinglish | Answer on schemes, soil, fertiliser and crops | TF-IDF + logistic regression intent classifier |

The whole interface switches between English and Hindi. All three models were exported to TensorFlow.js and checked to give the same results as the Python models (difference below 0.000001), so the live demo runs entirely in the browser and no farmer data leaves the device.

## Results on unseen test data

### Crop recommendation (2,200 rows, 22 crops, 440 test rows)

| Algorithm | 5-fold CV accuracy | Test accuracy | F1-score | Training time |
| --- | --- | --- | --- | --- |
| **Naive Bayes** | 99.49% | **99.55%** | 0.995 | 0.09 s |
| Random Forest | 99.38% | 99.55% | 0.996 | 4.35 s |
| Gradient Boosting | 98.69% | 98.86% | 0.989 | 45.8 s |
| Support Vector Machine | 98.24% | 98.86% | 0.989 | 1.26 s |
| Decision Tree | 98.52% | 97.95% | 0.979 | 0.15 s |
| K-Nearest Neighbours | 96.53% | 97.95% | 0.979 | 0.11 s |
| Logistic Regression | 96.82% | 97.27% | 0.973 | 0.57 s |

Naive Bayes and Random Forest tie on accuracy; Naive Bayes was chosen because it trains about 50 times faster. This is a well-known, clean dataset, so most models score above 97%. The interesting part was the comparison, not the headline number.

![Crop model comparison](images/crop_model_comparison.png)

### Leaf disease detection (19 classes, 1,101 test images)

| Model | Parameters | Epochs | Test accuracy |
| --- | --- | --- | --- |
| Custom CNN, built from scratch | 0.26 M | 20 | 74.6% |
| **MobileNetV2, transfer learning** | 2.59 M | 23 | **91.1%** |

Transfer learning gave a 16.5-point improvement with similar training time.

![Disease detection result in the app](images/app_disease_detection.jpg)

| MobileNetV2 training | Confusion matrix |
| --- | --- |
| ![MobileNetV2 training history](images/disease_mobilenet_history.png) | ![Disease confusion matrix](images/disease_confusion_matrix.png) |

### Farming chatbot (28 intents)

| Algorithm | 5-fold CV accuracy | Accuracy on 42 unseen questions |
| --- | --- | --- |
| **Logistic Regression** | 66.1% | **100%** |
| Multinomial Naive Bayes | 62.6% | 97.6% |
| Linear SVM | 69.6% | 97.6% |

The test set is small (42 questions), and cross-validation on the small training set is much lower, so the 100% should be read with care. A confidence threshold sends unclear questions to a fallback answer instead of guessing.

![Chatbot answering in English and Hindi](images/app_chatbot.jpg)

## Architecture

![KrishiMitra architecture](images/diagram_architecture.png)

- **Training:** Python, pandas, scikit-learn, TensorFlow/Keras, OpenCV, NLTK; exploratory analysis in Python and R
- **Web app:** Flask + SQLite (full offline version) and a static TensorFlow.js version for the live demo
- **Deployment:** Hugging Face Spaces

## Datasets

- Crop Recommendation Dataset (Kaggle): 2,200 rows, 22 crops
- PlantVillage: tomato, potato, maize and pepper leaf images
- Chatbot: 28 intents written for Indian farmers, in English, Hindi and Hinglish

## Author

**Maffi Bhall**, AI Engineer · [Portfolio](https://maffi-devi.github.io/) · [LinkedIn](https://www.linkedin.com/in/bhallmaffi/) · [GitHub](https://github.com/Maffi-Devi)

© 2026 Maffi Bhall. All rights reserved.
