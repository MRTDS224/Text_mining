# Text Mining Course Projects

A comprehensive collection of NLP projects demonstrating text preprocessing, classification, and topic modeling techniques using Python.

## 📚 Project Overview

This repository contains coursework projects for a Text Mining course, showcasing practical applications of Natural Language Processing (NLP) techniques:

### 1. **Email Classification** (`Classification/`)
- Email preprocessing using regex, tokenization, and lemmatization
- Text cleaning pipeline for removing noise, stopwords, and special characters
- Classification models for email categorization

**Dataset:** `emails.csv`

### 2. **Customer Reviews Topic Modeling** (`TopicMod/`)
- Topic modeling analysis using Latent Dirichlet Allocation (LDA)
- Comparison of LDA Multicore and Mallet implementations
- Performance evaluation using coherence scores and perplexity metrics
- Visualization with pyLDAvis for topic exploration

**Dataset:** `order_reviews_dataset_en.csv` (Olist e-commerce reviews)

## 🔧 Installation

This project uses **[uv](https://docs.astral.sh/uv/)** for fast, reliable Python package management.

### Prerequisites
- Python 3.12 or higher
- uv package manager

### Setup

1. Clone the repository:
```bash
git clone https://github.com/MRTDS224/Text_mining.git
cd Text_mining
```

2. Install dependencies using uv:
```bash
uv sync
```

3. Activate the virtual environment:
```bash
source .venv/bin/activate  # On Windows: .venv\Scripts\activate
```

## 📦 Dependencies

All dependencies are specified in `pyproject.toml` and include:
- **Data Processing:** pandas, numpy, scipy
- **NLP:** gensim, nltk, scikit-learn
- **Visualization:** matplotlib, seaborn, wordcloud, pyLDAvis
- **Jupyter:** jupyter, ipywidgets

Install specific packages with uv:
```bash
uv add <package_name>
```

## 📝 Usage

### Running Jupyter Notebooks

Launch Jupyter to explore the projects (or use VScode):
```bash
jupyter notebook
```

Navigate to either:
- `Classification/TP1_preprocessing_Classification.ipynb` - Email preprocessing and classification workflow
- `TopicMod/Customer_Reviews-NLP_Topic_Modeling.ipynb` - Topic modeling analysis on customer reviews

## 📊 Key Techniques

- **Text Preprocessing:** Regex cleaning, tokenization, lemmatization, stopword removal
- **Topic Modeling:** LDA (Latent Dirichlet Allocation) with coherence and perplexity evaluation
- **Visualization:** Word clouds, frequency distributions, pyLDAvis interactive visualization
- **Natural Language Processing:** NLTK, Gensim, scikit-learn

## 📂 Project Structure

```
Text_mining/
├── Classification/
│   ├── emails.csv
│   └── TP1_preprocessing_Classification.ipynb
├── TopicMod/
│   ├── order_reviews_dataset_en.csv
│   └── Customer_Reviews-NLP_Topic_Modeling.ipynb
├── pyproject.toml
├── uv.lock
└── README.md
```

## 🎓 Learning Outcomes

- Master text preprocessing pipelines for NLP
- Understand and implement topic modeling techniques
- Evaluate model performance using statistical metrics
- Visualize and interpret text data insights

## 📄 License

This project is for educational purposes as part of a Text Mining course.

## ✨ Author

Created as coursework for NLP and Text Mining studies.