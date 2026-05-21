# Movie Review Sentiment Analysis with LSTM

This project is a simple deep learning-based sentiment analysis system that classifies movie reviews as either positive or negative using an LSTM (Long Short-Term Memory) neural network.

The main goal of this project was to understand how NLP preprocessing and deep learning can be used together for text classification tasks.

---

## Project Overview

In this project:

- Movie review data is loaded and explored
- Text preprocessing is performed using NLP techniques
- Reviews are converted into numerical sequences
- An LSTM model is trained using TensorFlow/Keras
- The model predicts whether a review is positive or negative
- Performance is evaluated using accuracy, confusion matrix, and classification report

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- NLTK
- Scikit-learn
- TensorFlow / Keras

---

## Workflow

#### 1. Import Required Libraries

Libraries for:
- Data handling
- Visualization
- NLP preprocessing
- Deep learning
- Model evaluation

---

#### 2. Load Dataset

The dataset is loaded using Pandas.

df = pd.read_csv('movie_data.csv')

#### 3. Data Exploration

##### Basic checks were performed:

View dataset samples
Dataset information
Null value check
Duplicate value check
Sentiment distribution visualization

A countplot was also created to visualize positive and negative reviews.

#### 4. Text Preprocessing

A custom preprocessing function was created using:

Regular expressions
Stopword removal
Lemmatization

##### The preprocessing steps include:

Removing special characters
Converting text to lowercase
Tokenization
Removing stopwords
Lemmatizing words

#### 5. Train-Test Split

The dataset was divided into training and testing sets using:

train_test_split()

#### 6. Label Encoding

Target labels were converted into binary format using:

LabelBinarizer()

#### 7. Text Tokenization and Padding

Keras Tokenizer was used to convert words into integer sequences.

Tokenizer(num_words=5000)

Padding was applied so all sequences have equal length.

#### 8. Build LSTM Model

A Sequential deep learning model was created with:

Embedding layer
LSTM layer
Dense output layer

The model was compiled using:

Binary Crossentropy Loss
Adam Optimizer
Accuracy Metric

#### 9. Model Training

The model was trained using:

model.fit()

with validation split and batch processing.

#### 10. Model Evaluation

#### Performance was evaluated using:

Accuracy Score
Confusion Matrix
Classification Report

#### 11. Prediction Function

A custom prediction function was created to test new movie reviews manually.

Example:

prediction('good movie')
prediction('worst movie ever')

#### Results

The model was able to successfully classify movie reviews into positive and negative sentiments using LSTM-based deep learning.

This project helped in understanding:

#### NLP preprocessing techniques
Tokenization and padding
Sequence modeling using LSTM
Binary text classification
Deep learning workflow using TensorFlow/Keras
Future Improvements

#### Possible improvements include:

Using pre-trained word embeddings like Word2Vec or GloVe
Hyperparameter tuning
Using GRU or Bidirectional LSTM
Deploying the model as a web app
Training on larger datasets
Author

Developed as a practice project to learn NLP and Deep Learning concepts using TensorFlow/Keras.
