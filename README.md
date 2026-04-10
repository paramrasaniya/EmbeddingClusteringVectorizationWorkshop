# Embedding, Clustering, and Vectorization Workshop

This project is a Jupyter Notebook submission focused on core NLP concepts using a small travel-assistant use case.  
The notebook demonstrates how text can be cleaned, transformed into vectors, compared using similarity, and explored with both predictive and count-based embedding methods.

## Project overview

The notebook covers:

- document collection for a small domain-specific knowledge corpus
- tokenization and normalization of text
- Word2Vec word embeddings using `gensim`
- a GloVe-style count-based embedding workflow built from a co-occurrence matrix
- cosine similarity for semantic matching
- a static travel-assistant chatbot demo
- Brown clustering intuition with co-occurrence patterns
- dimensionality reduction using SVD / LSA
- markdown explanations throughout the notebook so each step is easy to follow

## Main use case

The final project section uses a **travel assistant / bus schedule** knowledge corpus.  
This makes the examples practical and easy to explain because the notebook answers questions such as:

- When is the next bus to Toronto?
- Is there an evening bus?
- What is the first bus tomorrow?
- Are buses available after 10 PM?

The chatbot stays **local and static**, which makes it reliable for workshop submission because it does not depend on API billing, external authentication, or live LLM access.

## What is included in the notebook

### 1. Text preprocessing
The notebook builds a small corpus and applies:

- lowercasing
- punctuation removal
- whitespace cleanup
- tokenization

This prepares the text consistently before training embedding models.

### 2. Word2Vec predictive model
The notebook trains a `Word2Vec` model on the cleaned corpus and shows:

- word vectors
- similar words
- skip-gram based learning
- sentence representations built from averaged word vectors
- semantic matching with cosine similarity

### 3. GloVe-style count-based model
The notebook also builds a simple count-based embedding pipeline by:

- creating a vocabulary
- building a co-occurrence matrix
- reducing it into dense vectors with `TruncatedSVD`
- comparing a user query to the knowledge base using cosine similarity

### 4. Clustering and vector-space ideas
Additional sections explain:

- co-occurrence patterns
- Brown clustering intuition
- dendrogram-based visualization
- semantic grouping of words and responses

### 5. Dimensionality reduction
The notebook demonstrates `SVD / LSA` to reduce sparse text representations into compact semantic dimensions.

### 6. Static chatbot demo
A local semantic travel assistant is included for demonstration.  
Instead of generating answers with a live API, it selects the most semantically relevant response from the knowledge base.

## Tools and libraries used

The notebook mainly uses:

- Python
- Jupyter Notebook
- NumPy
- matplotlib
- NLTK
- gensim
- scikit-learn
- SciPy
- wikipedia

## File structure

```text
.
├── EmbeddingClusteringVectorizationWorkshop(3).ipynb
├── README.md
└── requirements.txt
```

## How to run

### 1. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv venv
venv\Scripts\activate
```

On macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter

```bash
jupyter notebook
```

Then open:

```text
EmbeddingClusteringVectorizationWorkshop(3).ipynb
```

## NLTK data setup

Some notebook sections use NLTK tokenizers and corpora.  
If they are not already installed, run this once in Python:

```python
import nltk
nltk.download("punkt")
nltk.download("brown")
```

## Expected learning outcomes

By completing this notebook, the learner can:

- explain the difference between **Word2Vec** and **GloVe-style** embeddings
- preprocess text for NLP tasks
- convert text into vector representations
- compare semantic similarity using cosine similarity
- understand how co-occurrence information helps represent meaning
- show how dimensionality reduction supports text analysis
- demonstrate a small domain-specific chatbot without needing a paid API

## Notes

- The notebook is designed for **workshop demonstration and submission**.
- The chatbot section is intentionally **static** for stability.
- This avoids common issues related to API keys, quota limits, package mismatches, and online dependencies during grading.

## Troubleshooting

### `ModuleNotFoundError`
Install the missing package again:

```bash
pip install -r requirements.txt
```

### NLTK resource error
Download the required tokenizer/corpus:

```python
import nltk
nltk.download("punkt")
nltk.download("brown")
```

### Jupyter kernel issue
Make sure the notebook is running with the same Python environment where the requirements were installed.

## Author note

This notebook is written as a workshop-style learning file with explanations after major steps so the code is easier to understand, present, and discuss.
