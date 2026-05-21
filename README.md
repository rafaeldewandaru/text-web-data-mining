## Data Mining Course Assignment: Text & Web Mining

**Course:** Data Mining
**Author:** Rafael Bismo Dewandaru

---

### Overview

This project is part of a data mining course assignment focused on **web scraping** and **text mining**. The goal is to collect a dataset of video games from [Backloggd](https://backloggd.com/), a game-tracking platform, and use the collected data to build a text classification model that predicts whether a game is high-rated or not based on its description alone.

The work is split into two notebooks:

| Notebook | Purpose |
|---|---|
| `notebooks/scraper.ipynb` | Crawls Backloggd to collect the top 250 highest-rated games and their metadata |
| `notebooks/text_mining.ipynb` | Performs text preprocessing, embedding, and binary classification on the scraped dataset |

---

### Part 1: Web Scraping (`scraper.ipynb`)

Web scraping is the automated process of extracting structured data from websites. Most websites render content as HTML, and tools like **BeautifulSoup** can parse that HTML to find the information we need.

Modern websites often protect themselves against automated crawlers using **Web Application Firewalls (WAF)** services like Cloudflare that detect bot-like HTTP requests and block them. To bypass this, we use **Selenium**, a browser automation tool that drives a real Chrome browser and mimics human interaction. Once the browser passes the security check and earns session cookies, those cookies are handed off to a lightweight `requests` session for all subsequent fetches — avoiding the overhead of spinning up a full browser for every page.

The scraper paginates through the [Backloggd Top 250](https://backloggd.com/u/chump/list/backloggds-top-250/) list and visits each game's detail page concurrently. The final dataset is saved to `data/backloggd_top250.csv`.

---

### Part 2: Text Mining & Classification (`text_mining.ipynb`)

Text mining is the process of extracting meaningful patterns and information from unstructured text. Here, the task is **text classification**: given a game's description, predict whether it belongs to the high-rated class.

Since machine learning models require numerical input, text must first be converted into vectors. The notebook compares three different approaches:

**TF-IDF (baseline)**
Term Frequency–Inverse Document Frequency is a classical technique that represents each document as a sparse vector of word importance scores. Words that appear often in one document but rarely across the corpus get higher scores. Simple and fast, but does not capture word meaning or context.

**Word2Vec**
A neural embedding model that maps each word to a dense vector in a continuous space, where semantically similar words end up close together. We use both a large pre-trained model (`word2vec-google-news-300`, trained on 100B+ Google News words) and a custom model trained from scratch on our small corpus. Document embeddings are obtained by averaging the word vectors in each description.

**SBERT (Sentence Transformers)**
A BERT-based model fine-tuned to encode entire sentences into a single dense vector. Unlike Word2Vec, SBERT is contextual — the representation of a word changes depending on its surrounding sentence. The model used is `all-MiniLM-L6-v2`, which produces 384-dimensional embeddings.

All three representations feed into a **Logistic Regression** classifier, evaluated with **Stratified 5-Fold Cross-Validation** to ensure fair comparison across class-imbalanced folds. A separate test dataset (scraped from different Backloggd pages) is used for final evaluation.

---

### Project Structure

```
.
├── notebooks/
│   ├── scraper.ipynb 
│   └── text_mining.ipynb 
├── data/
│   ├── backloggd_top250.csv 
│   └── test_data.csv     
├── requirements.txt
└── README.md
```

---

### How to Setup

1. Create a virtual environment using Python 3.12
```
python3.12 -m venv .venv
```

2. Activate the virtual environment
```
source .venv/bin/activate
```

3. Install required packages
```
pip install -r requirements.txt
```

4. Run the notebooks in order — `scraper.ipynb` first to generate `data/backloggd_top250.csv`, then `text_mining.ipynb`.
