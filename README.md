# 🎬 Recommendation System using Machine Learning

## 📌 Overview

This project implements a **Recommendation System** that suggests movies/products using two machine learning techniques:

* **k-Nearest Neighbors (k-NN)** – Collaborative Filtering
* **Naive Bayes** – Content-Based Filtering

The system is built using Python and works with the MovieLens dataset to generate personalized and genre-based recommendations.

---

## 🚀 Features

* 📊 User-based movie recommendations using k-NN
* 🎯 Genre-based recommendations using Naive Bayes
* 📈 Data visualization of top-rated movies
* 🔄 Modular and easy-to-understand code
* 💾 Model saving for future use

---

## 🧠 Algorithms Used

### 🔹 k-Nearest Neighbors (k-NN)

* Finds similar users based on rating patterns
* Recommends movies liked by similar users
* Uses cosine similarity

### 🔹 Naive Bayes

* Uses movie genres for prediction
* Simple and fast probabilistic model
* Provides genre-based recommendations

---

## 📂 Dataset

This project uses the **MovieLens Dataset**, which contains:

* `ratings.csv` → User ratings for movies
* `movies.csv` → Movie titles and genres

📥 Download dataset:
https://files.grouplens.org/datasets/movielens/ml-latest-small/

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## ⚙️ How to Run the Project

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/recommendation-system-knn-naive-bayes.git
cd recommendation-system-knn-naive-bayes
```

### Step 2: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 3: Set Dataset Path

Update this line in the code:

```python
DATA_PATH = "your/dataset/folder/path"
```

### Step 4: Run the Code

```bash
python your_script_name.py
```

---

## 📊 Output

* ✔ Recommended movies for a given user
* ✔ Recommended movie based on genre
* ✔ Visualization of top-rated movies

---

## 💡 Example

```python
recommend_movies_knn(1)
recommend_movies_nb("Action")
```

---

## 📈 Model Insights

**k-NN**

* Personalized recommendations
* Works well with user interaction data

**Naive Bayes**

* Fast and simple
* Based on content (genre)

---

## 🔮 Future Improvements

* Add Streamlit web interface 🌐
* Use larger datasets for better accuracy 📊
* Implement hybrid recommendation system
* Add evaluation metrics (Precision@K, Recall@K)

---

## 👨‍💻 Author

Dhusyanth B

---

## ⭐ If you like this project

Give it a ⭐ on GitHub!
