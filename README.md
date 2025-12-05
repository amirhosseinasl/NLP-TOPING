# NLP-TOPING
Persian Topic Modeling Example  This repository contains a simple example of **Topic Modeling in Persian (Farsi)** using LDA (Latent Dirichlet Allocation).   It demonstrates how to preprocess Persian text and extract latent topics from a small corpus.
## Features

- Text preprocessing with [Hazm](https://github.com/sobhe/hazm):
  - Normalization
  - Tokenization
  - Stopword removal
- Vectorization using `CountVectorizer` (BoW)
- Topic modeling using `LatentDirichletAllocation` (LDA)
- Displays top words for each topic

## Installation

```bash
pip install scikit-learn hazm
