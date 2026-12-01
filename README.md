# 🎬 NLP Sentiment Analysis using LSTM

## 📌 Project Overview

This project uses Natural Language Processing (NLP) and Deep Learning to classify IMDB movie reviews into two sentiment categories:

- **Positive** — The reviewer liked the movie.
- **Negative** — The reviewer disliked the movie.

A Bidirectional LSTM neural network is trained to understand text sequences and predict the sentiment of movie reviews.

## 🎯 Project Objectives

- Understand and preprocess text data.
- Perform text cleaning and tokenization.
- Convert words into numerical representations.
- Build an Embedding and Bidirectional LSTM model.
- Train and evaluate a sentiment classification model.
- Create an interactive web application using Gradio.

## 📂 Dataset

**IMDB Movie Reviews Dataset**

The dataset contains:
- 25,000 training reviews
- 25,000 testing reviews
- Binary sentiment labels (0 = Negative, 1 = Positive)

Dataset: https://huggingface.co/datasets/stanfordnlp/imdb

## 🛠️ Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Hugging Face Datasets
- Gradio
- Google Colab

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the IMDB movie reviews dataset using Hugging Face Datasets.

### 2. Text Preprocessing
- Converted text to lowercase.
- Removed HTML tags.
- Removed unnecessary special characters.
- Cleaned extra spaces.

### 3. Tokenization
Used TensorFlow TextVectorization to convert words into numerical token IDs.

### 4. Embedding Layer
Converted token IDs into dense numerical vectors that the neural network can learn from.

### 5. Model Architecture
Built a Bidirectional LSTM model using:
- TextVectorization
- Embedding Layer
- Bidirectional LSTM
- Dropout
- Dense Layers
- Sigmoid Output Layer

### 6. Model Training
Trained the model using:
- Adam Optimizer
- Binary Crossentropy Loss
- Early Stopping
- Training and Validation Data

### 7. Model Evaluation
Evaluated model performance using:
- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix

### 8. Custom Predictions
Tested the trained model on new movie reviews.

### 9. Gradio Interface
Created an interactive web application where users can enter movie reviews and receive sentiment predictions.

## 🧠 Model Architecture

```text
Movie Review
     |
     v
TextVectorization
     |
     v
Embedding Layer
     |
     v
Bidirectional LSTM
     |
     v
Dropout
     |
     v
Dense Layer
     |
     v
Sigmoid Output
     |
     v
Positive / Negative
```

## 📊 Model Performance

The model was evaluated on the separate IMDB test dataset.

**Test Accuracy:** Add your actual test accuracy here.

Additional evaluation metrics:
- Precision
- Recall
- F1-Score
- Confusion Matrix

## 🚀 How to Run

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/nlp-sentiment-analysis.git
```

2. Open the project notebook in Google Colab.

3. Install the required libraries:

```bash
pip install tensorflow datasets scikit-learn matplotlib seaborn gradio
```

4. Run the notebook cells in order.

5. Train the LSTM model.

6. Launch the Gradio application.

## 📁 Repository Structure

```text
nlp-sentiment-analysis/
│
├── NLP_Sentiment_Analysis_Project.ipynb
├── README.md
├── requirements.txt

```

## 💡 Key Learnings

Through this project, I learned:

- Natural Language Processing fundamentals.
- Text preprocessing and tokenization.
- Word embeddings.
- Recurrent Neural Networks.
- LSTM and Bidirectional LSTM.
- Binary sentiment classification.
- Model evaluation techniques.
- Building interactive AI applications using Gradio.

## 🔮 Future Improvements

- Experiment with GRU and Transformer models.
- Improve text preprocessing.
- Perform hyperparameter tuning.
- Compare different NLP architectures.
- Deploy the application permanently.

## ⚠️ Disclaimer

This project is developed for educational and learning purposes. Predictions may be incorrect and should not be treated as definitive assessments of opinions.

## 👨‍💻 Author

**Muhammad Saad**

Machine Learning | Deep Learning | NLP | AI

