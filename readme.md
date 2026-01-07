## 🎬 Content Based Movie Recommendation using TF-IDF & Cosine Similarity

### 📌 Project Overview

This project builds a **content-based movie recommendation system** using **TF-IDF vectorization** and **cosine similarity**.
Movies are recommended based on the **textual similarity of their metadata**, without using any user ratings or collaborative filtering techniques.

---

### 📊 Dataset

The project uses the **movies_metadata.csv** dataset, which contains information such as:

* Movie title
* Overview
* Genres
* Tagline
* Spoken languages

---

### 🧠 Methodology

#### 1. Data Cleaning

* Removed duplicate rows
* Handled missing values in textual columns
* Selected relevant columns required for recommendation

#### 2. Feature Engineering

A new text feature (`tags`) is created by combining:

* `overview`
* `genres`
* `tagline`
* `spoken_languages`

This combined text represents the **content of each movie**.

#### 3. Text Vectorization (TF-IDF)

* Applied **TF-IDF Vectorizer** to convert the text corpus into numerical vectors
* This helps capture the importance of words across movies while reducing the effect of commonly occurring terms

#### 4. Similarity Calculation

* Used **cosine similarity** to measure the closeness between movie vectors
* Movies with higher cosine similarity scores are considered more similar

#### 5. Recommendation Logic

* Given a movie title, the system:

  * Finds its TF-IDF vector
  * Computes similarity with all other movies
  * Returns the top most similar movies as recommendations

---

### ✅ Why This Is Content-Based

* Recommendations depend only on **movie content**
* No user interaction or rating data is used
* Similar movies are identified based on **text similarity**

---

### 🛠️ Libraries Used

* Python
* Pandas
* NumPy
* Scikit-learn

---

### 📌 Project Flow

```
Movie Metadata
   ↓
Text Combination (tags)
   ↓
TF-IDF Vectorization
   ↓
Cosine Similarity
   ↓
Similar Movie Recommendations
```

---

### ⚠️ Limitations

* The system relies purely on word frequency, not semantic meaning
* Recommendation quality depends on the richness of movie descriptions
* No personalization or user preference modeling is included

---

### 🎯 Conclusion

This project demonstrates how **TF-IDF and cosine similarity** can be used to build a **basic yet effective content-based movie recommendation system**. It focuses on understanding text vectorization and similarity computation without introducing advanced NLP or collaborative filtering techniques.

---

### 🔎 Note

This project uses **only TF-IDF and cosine similarity**.
No word embeddings, deep learning models, or collaborative filtering methods are applied.

---
