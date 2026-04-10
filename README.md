# Embedding, Clustering, and Vectorization Workshop

This project is a Jupyter Notebook submission that demonstrates important Natural Language Processing (NLP) concepts using a small travel-assistant use case. The notebook shows how text can be collected, cleaned, converted into vectors, compared using similarity, and explored with both predictive and count-based embedding methods.

## Project Overview

This workshop covers:

- document collection for a small domain-specific knowledge corpus
- tokenization and normalization of text
- Word2Vec word embeddings using `gensim`
- a GloVe-style count-based embedding workflow built from a co-occurrence matrix
- cosine similarity for semantic matching
- a static travel-assistant chatbot demo
- Brown clustering intuition with co-occurrence patterns
- dimensionality reduction using SVD / LSA
- markdown explanations throughout the notebook for better understanding

## Dataset Information

### Dataset Description
This project uses a small domain-specific text corpus related to a travel assistant and bus schedule system. The dataset contains sample text responses about bus timings, evening departures, next-day travel schedules, and route-related information. This corpus is used to demonstrate text preprocessing, tokenization, vectorization, semantic similarity, Word2Vec embeddings, and GloVe-style count-based embeddings.

### Team Member Names
- Viraj Mistry          STUDENT ID : 9088985
- Param Rasaniya        STUDENT ID : 9086095

### Dataset Link and License
This dataset was created manually for academic and demonstration purposes as part of the workshop activity.

- Dataset link: Not publicly hosted
- License: Educational use only

## Main Use Case

The final project section uses a **travel assistant / bus schedule** knowledge corpus. This makes the examples practical and easy to explain because the notebook answers questions such as:

- When is the next bus to Toronto?
- Is there an evening bus?
- What is the first bus tomorrow?
- Are buses available after 10 PM?

The chatbot remains **local and static**, which makes it reliable for workshop submission because it does not depend on API billing, external authentication, or live LLM access.

## What is Included in the Notebook

### 1. Text Preprocessing
The notebook builds a small corpus and applies:

- lowercasing
- punctuation removal
- whitespace cleanup
- tokenization

This prepares the text consistently before training embedding models.

### 2. Word2Vec Predictive Model
The notebook trains a `Word2Vec` model on the cleaned corpus and demonstrates:

- word vectors
- similar words
- skip-gram based learning
- sentence representations built from averaged word vectors
- semantic matching with cosine similarity

### 3. GloVe-Style Count-Based Model
The notebook also builds a simple count-based embedding pipeline by:

- creating a vocabulary
- building a co-occurrence matrix
- reducing it into dense vectors with `TruncatedSVD`
- comparing a user query to the knowledge base using cosine similarity

### 4. Clustering and Vector-Space Ideas
Additional sections explain:

- co-occurrence patterns
- Brown clustering intuition
- dendrogram-based visualization
- semantic grouping of words and responses

### 5. Dimensionality Reduction
The notebook demonstrates `SVD / LSA` to reduce sparse text representations into compact semantic dimensions.

### 6. Static Chatbot Demo
A local semantic travel assistant is included for demonstration. Instead of generating answers with a live API, it selects the most semantically relevant response from the knowledge base.

## Tools and Libraries Used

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

## File Structure

```text
.
├── EmbeddingClusteringVectorizationWorkshop(4).ipynb
├── README.md
└── requirements.txt
```

## How to Run

### 1. Create and Activate a Python 3.11 Virtual Environment

Make sure Python 3.11 is installed on your system.

On Windows PowerShell:

```powershell
py -3.11 -m venv venv
venv\Scripts\activate
```

On macOS / Linux:

```bash
python3 -m venv venv
source venv/bin/activate
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Then open:

```text
EmbeddingClusteringVectorizationWorkshop(4).ipynb
```

## NLTK Data Setup

Some notebook sections use NLTK tokenizers and corpora. If they are not already installed, run this once in Python:

```python
import nltk
nltk.download("punkt")
nltk.download("brown")
```

## Expected Learning Outcomes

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

### ModuleNotFoundError
Install the missing package again:

```bash
pip install -r requirements.txt
```

### NLTK Resource Error
Download the required tokenizer and corpus:

```python
import nltk
nltk.download("punkt")
nltk.download("brown")
```

### Jupyter Kernel Issue
Make sure the notebook is running with the same Python environment where the requirements were installed.

## Author Note

This notebook is written as a workshop-style learning file with explanations after major steps so the code is easier to understand, present, and discuss.
