# Friends Series Dialogue Analysis using Word2Vec

## 📌 Project Overview

This project explores **Word2Vec**, a popular word embedding technique in Natural Language Processing (NLP), using dialogues from the popular TV series *Friends*.

The objective is to train Word2Vec models on Friends conversations and understand how words learn meaningful numerical representations based on their surrounding context.

The project implements two Word2Vec architectures:

- **CBOW (Continuous Bag of Words):** Predicts a target word using its surrounding context words.
- **Skip-gram:** Predicts surrounding context words using a target word.

By training both models, we explore word relationships, semantic similarities, and patterns within character dialogues.

## 🎯 Project Objectives

- Understand the fundamentals of Word2Vec and word embeddings.
- Perform text preprocessing and tokenization on conversational data.
- Implement CBOW and Skip-gram architectures using Gensim.
- Generate numerical vector representations of words.
- Identify semantically similar words using cosine similarity.
- Explore relationships between Friends characters through word embeddings.
- Visualize high-dimensional word vectors using PCA.
- Compare the results of CBOW and Skip-gram.

## 📂 Dataset Information

**Dataset:** Friends Series Quotes Dataset

**File:** `friends_quotes.csv`

The dataset contains dialogues from the Friends TV series.

| Column | Description |
|---|---|
| `author` | Character speaking the dialogue |
| `episode_number` | Episode number |
| `episode_title` | Title of the episode |
| `quote` | Actual dialogue text |
| `quote_order` | Order of the dialogue |
| `season` | Season number |

**Dataset Statistics:**
- Total records: 60,291
- Total columns: 6
- Missing values: 0

The `quote` column is primarily used for training the Word2Vec models, while `author` is used for character-based analysis.

*Note: The dataset is not included in this repository. Download it separately and place `friends_quotes.csv` in the project directory.*

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Dataset handling |
| NumPy | Numerical operations |
| Gensim | Word2Vec implementation |
| NLTK / Gensim Utils | Text preprocessing |
| Matplotlib | Data visualization |
| Seaborn | Similarity heatmaps |
| Scikit-learn | PCA dimensionality reduction |

## ⚙️ Project Workflow

### 1. Data Loading and Exploration
- Load the CSV dataset using Pandas.
- Explore dataset dimensions and columns.
- Check missing values and duplicates.
- Analyze character-wise dialogue distribution.

### 2. Text Preprocessing
- Convert text into lowercase.
- Remove URLs and unwanted special characters.
- Remove extra spaces.
- Tokenize dialogues into individual words.

### 3. Vocabulary Generation
- Create a vocabulary from tokenized dialogues.
- Identify unique words.
- Analyze word frequency.

### 4. Word2Vec Model Training

**Model 1: CBOW**

CBOW predicts a target word using surrounding context words.

**Model 2: Skip-gram**

Skip-gram predicts surrounding context words using a target word.

Both models are trained using the same dataset and comparable hyperparameters.

### 5. Word Similarity Analysis
- Find the most similar words.
- Explore relationships between character names.
- Calculate cosine similarity between word vectors.

### 6. Word Embedding Visualization
- Extract word vectors.
- Reduce 100-dimensional vectors into two dimensions using PCA.
- Visualize word embeddings and observe clusters.

### 7. Model Comparison
- Compare CBOW and Skip-gram vocabulary.
- Compare similar-word predictions.
- Observe differences in learned word representations.

## 🧠 Word2Vec Hyperparameters

| Parameter | Value |
|---|---|
| Vector Size | 100 |
| Window Size | 5 |
| Minimum Word Count | 2 |
| CBOW (`sg`) | 0 |
| Skip-gram (`sg`) | 1 |
| Epochs | 30 |
| Random Seed | 42 |

## 📊 Key Experiments

The following experiments are performed:

1. **Most Similar Words:** Find words with similar vector representations.
2. **Cosine Similarity:** Measure similarity between selected word pairs.
3. **Character Similarity:** Compare embeddings of Monica, Rachel, Ross, Joey, Chandler, and Phoebe.
4. **Similarity Heatmap:** Visualize pairwise character-name similarities.
5. **PCA Visualization:** Represent word embeddings in a 2D space.
6. **CBOW vs Skip-gram:** Compare the outputs of both architectures.

## 📁 Project Structure

```text
Friends-Word2Vec/
│
├── friends_quotes.csv
│
├── Friends_Word2Vec.ipynb
│
├── friends_cbow.model
├── friends_skipgram.model
│
├── friends_cbow_vectors.txt
├── friends_skipgram_vectors.txt
│
└── README.md
```

*The dataset and generated model files can be kept locally rather than committed to GitHub.*

## 🚀 How to Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/your-username/Friends-Word2Vec.git
```

### Step 2: Navigate to the Project Directory

```bash
cd Friends-Word2Vec
```

### Step 3: Install Dependencies

```bash
pip install pandas numpy matplotlib seaborn gensim scikit-learn jupyter
```

### Step 4: Add the Dataset

Place `friends_quotes.csv` inside the project directory.

### Step 5: Launch Jupyter Notebook

```bash
jupyter notebook
```

Open `Friends_Word2Vec.ipynb` and execute the cells sequentially.

## 📈 Expected Learning Outcomes

Through this project, I aim to gain practical experience in:

- Understanding how machines represent words numerically.
- Learning how context influences word embeddings.
- Understanding the difference between CBOW and Skip-gram.
- Applying Word2Vec to real-world conversational text.
- Measuring semantic similarity using cosine similarity.
- Visualizing word embeddings using dimensionality reduction.

## 🔮 Future Scope

- Experiment with different vector dimensions and window sizes.
- Compare Word2Vec with pretrained embeddings such as GloVe and FastText.
- Explore character-specific vocabulary and dialogue patterns.
- Experiment with sentence embeddings.
- Extend the project towards conversational NLP applications.

## 👩‍💻 Author

**Richa Sinha**

Learning and exploring Natural Language Processing, Deep Learning, and Machine Learning through practical projects.

---

⭐ If you find this project interesting, feel free to explore the repository and share your feedback!

**Keywords:** NLP | Word2Vec | CBOW | Skip-gram | Word Embeddings | Gensim | Cosine Similarity | PCA | Python | Friends TV Series
