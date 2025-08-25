
# 🎭 AI Emotion Detection System  

A **NLP-powered Emotion Detection System** that classifies text into **six emotions** – *Happiness, Sadness, Anger, Love, Hate, Surprise*.  
The project uses **TF-IDF, keyword boosting, sentiment features (VADER), and XGBoost classifier**, wrapped in a **beautiful interactive GUI built with ipywidgets inside Jupyter Notebook / Google Colab**.  

---

## ✨ Features  

- 🔹 **Emotion Detection** – Supports 6 emotions: *Happiness, Sadness, Anger, Love, Hate, Surprise*  
- 🔹 **Text Preprocessing** – Cleans, normalizes, expands contractions  
- 🔹 **Keyword Boosting** – Emotion words are amplified in training  
- 🔹 **Feature Engineering** – Includes TF-IDF, keyword counts, sentiment scores, punctuation, negations  
- 🔹 **XGBoost Classifier** – Trained with class balancing (oversampling)  
- 🔹 **Interactive GUI** – Stylish cards, progress bars, emotion distribution pills, animations, tooltips  
- 🔹 **Confidence & Distribution** – Displays prediction confidence and probabilities for all emotions  

---

## 📊 Dataset  

- Source: [CrowdFlower Emotion Dataset](https://archive.org/download/misc-dataset/crowdflower_text_emotion.csv)  
- Filtered to 6 target emotions: `anger, happiness, sadness, love, hate, surprise`.  
- Preprocessed with cleaning, keyword boosting, and sentiment features.  

---

## ⚙️ Installation  

Clone the repository and install dependencies:  

```bash
git clone https://github.com/your-username/ai-emotion-detection.git
cd ai-emotion-detection

# Install dependencies
pip install spacy scikit-learn imbalanced-learn xgboost nltk ipywidgets
python -m spacy download en_core_web_sm
python -m nltk.downloader vader_lexicon
````

---

## 🔄 Workflow

1. **Data Preprocessing** – text cleaning, contractions handling, stopwords removal
2. **Keyword Boosting** – weighted repetition of strong emotion words
3. **Feature Extraction**

   * TF-IDF (bigrams)
   * Keyword counts
   * VADER sentiment scores
   * Custom features (negations, word counts, punctuation)
4. **Model Training** – XGBoost with oversampled balanced dataset
5. **Prediction Rules** – Context-sensitive refinements for tricky cases
6. **GUI** – Animated, styled interface with confidence bars and emotion pills

---

## 📸 Demo



### 🔹 Input Example

User enters:

> *"I adore everything about you"*
<img width="600" height="250" alt="pic 1" src="https://github.com/user-attachments/assets/778230d1-5395-4e03-880e-993c2a55833c" />


### 🔹 Prediction Card

<img width="600" height="250" alt="pic 2" src="https://github.com/user-attachments/assets/77c9df83-49c2-4949-8a5d-0ccc80dbd3ee" />


### 🔹 Confidence Progress Bar

<img width="600" height="250" alt="pic 3" src="https://github.com/user-attachments/assets/d71acc95-de30-47cb-bfbe-7c789ff83d0c" />


### 🔹 Emotion Distribution Pills

<img width="600" height="250" alt="pic 4" src="https://github.com/user-attachments/assets/c8abdd2f-4f6b-475d-8c5f-bfde85faab76" />


---

## ▶️ Usage

Run the Jupyter Notebook:

```bash
jupyter notebook AI_Emotion_detection_system.ipynb
```

or open in **Google Colab**:

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/)

Steps:

1. Enter text into the input box.
2. Click **ANALYZE EMOTION**.
3. View prediction card, confidence bar, and distribution.
4. Use **CLEAR** to reset.

---

## 📂 Project Structure

```
├── emotion_detection.ipynb   # Main notebook with model + GUI
├── requirements.txt           # Dependencies
├── README.md                  # Documentation
```



## 📜 License

This project is licensed under the MIT License.

---

✨ *Made with ❤️ using Python, XGBoost & NLP*


