# Word2Vec: Word Embeddings Using Gensim

## Project Overview
This project demonstrates Word2Vec, a Natural Language Processing (NLP) technique used to learn word representations from text data.

The project uses the Gensim library to train a Word2Vec model on a sample text corpus and identify semantically similar words.

## Objectives
- Understand Word2Vec and word embeddings.
- Perform text preprocessing and tokenization.
- Learn how CBOW works.
- Train a Word2Vec model using Gensim.
- Generate word vectors.
- Identify similar words using cosine similarity.

## Technologies Used
- Python
- Gensim
- NLTK
- Word2Vec
- Natural Language Processing (NLP)

## Model Architecture
This project uses the Continuous Bag of Words (CBOW) architecture.

The following parameters are used:

- vector_size = 100
- window = 5
- min_count = 1
- workers = 4
- sg = 0 (CBOW)
- epochs = 10

## Project Workflow
1. Install and import required libraries.
2. Import the Word2Vec model from Gensim.
3. Create a sample text corpus.
4. Convert text into lowercase tokens.
5. Tokenize sentences using NLTK.
6. Initialize the Word2Vec model.
7. Train the model.
8. Find the top five words similar to "nlp".
9. Identify the nearest word.
10. Display training loss.

## Example
**Input Word:** nlp

**Output:** Top 5 most similar words based on the trained Word2Vec model.

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/word2vec-word-embeddings-using-gensim.git
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run Jupyter Notebook:

```bash
jupyter notebook
```

Open the Word2Vec notebook and execute the cells.

## Applications
- Search engines
- Text classification
- Sentiment analysis
- Recommendation systems
- Natural Language Processing
- Semantic similarity

## Limitations
This project uses a small sample corpus containing four sentences. Therefore, the learned word embeddings are suitable for demonstrating the concept, not for reliable real-world semantic understanding.

## Future Improvements
- Train on a larger text dataset.
- Experiment with Skip-Gram architecture.
- Compare CBOW and Skip-Gram.
- Visualize word embeddings using PCA or t-SNE.
- Apply embeddings to text classification.

## Author
**Someshwar Kongari**

Aspiring AI/ML Engineer | Data Science | Generative AI | Python

## Topics
word2vec, gensim, nlp, python, word-embeddings, cbow, machine-learning, deep-learning
