# Python Data Science Projects

Web scraping, semantic search and classification projects in Python.

## Web scraping

**[Daraz.pk reviews](DarazWebScraping/Web%20Scraping%20Daraz.pk.ipynb):** collects graphics card listings and their reviews with Selenium, then labels each review positive, negative or neutral using word lists. The cleaned output is in [`Final.csv`](DarazWebScraping/Final.csv).

**[Zameen.com listings](ZameenWebScraping/Zameen.ipynb):** collects property listings, including location, price, area, bedrooms and agent, with Selenium and BeautifulSoup.

## Search over requirements documents

Three ways to find the most relevant answer to a question about software requirements:

| Notebook | Approach |
| --- | --- |
| [TF-IDF](Search%20Engine%20Implement/TFIDF.ipynb) | TF-IDF with soft cosine similarity in Gensim |
| [Clustering](Search%20Engine%20Implement/Search%20Engine%20with%20Clustering.ipynb) | Word counts grouped with DBSCAN |
| [BERT](Search%20Engine%20Implement/Search%20Engine%20with%20Bert.ipynb) | Sentence-BERT embeddings, plus an LSTM encoder-decoder experiment |

## Classification

**[Hypothyroid prediction](hypothyroid/Question%203.ipynb):** compares a support vector machine with a random forest.

## Running the notebooks

```bash
pip install jupyter pandas scikit-learn selenium beautifulsoup4 tqdm gensim nltk sentence-transformers tensorflow
```

The scrapers need Chrome and a matching ChromeDriver. They were written in 2021 against the page layouts of the time, so their selectors will probably need updating.
