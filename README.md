# Hybrid Text Summarization using TextRank + BART

An AI-powered Hybrid Text Summarization System that combines Extractive Summarization (TextRank) and Abstractive Summarization (BART Transformer) to generate concise, coherent, and human-like summaries from large text documents.

This project is built using Python, Flask, NLTK, NetworkX, and Hugging Face Transformers.

---

## Features

* Hybrid summarization approach
* Extractive summarization using TextRank
* Abstractive summarization using `facebook/bart-large-cnn`
* Flask-based web interface
* Real-time text summarization
* Improved readability and reduced redundancy
* Supports long-form text summarization

---

## Tech Stack

* Python
* Flask
* NLTK
* NetworkX
* NumPy
* Hugging Face Transformers
* BART Model
* HTML/CSS

---

## Project Architecture

```text
User Input
    ↓
Preprocessing
    ↓
TextRank Extractive Summarization
    ↓
BART Abstractive Summarization
    ↓
Final Hybrid Summary
    ↓
Flask Web Interface
```

---

## Working Procedure

### 1. User Input

The user enters raw text into the web application.

### 2. Preprocessing

The system:

* Removes special characters
* Converts text to lowercase
* Tokenizes sentences
* Cleans unwanted words

### 3. Extractive Summarization (TextRank)

* Builds a sentence similarity graph
* Applies the PageRank algorithm
* Selects top-ranked sentences

### 4. Abstractive Summarization (BART)

* Refines extracted content
* Generates coherent summaries
* Improves readability and fluency

### 5. Output Generation

* Displays the final summarized text on the UI

---

## Project Structure

```text
Hybrid-Text-Summarization/
│
├── app.py
├── templates/
│   └── index1.html
├── static/
├── requirements.txt
├── README.md
└── model/
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Hybrid-Text-Summarization.git
cd Hybrid-Text-Summarization
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run the Flask App

```bash
python app.py
```

---

## Sample Libraries Used

```python
from transformers import pipeline
from nltk.corpus import stopwords
import networkx as nx
import numpy as np
from flask import Flask
```

---

## Advantages

* Better coherence than traditional extractive methods
* More accurate summaries
* Reduced redundancy
* Human-like generated summaries
* Scalable and efficient

---

## Future Enhancements

* Multilingual summarization
* Audio and video summarization
* Mobile application integration
* Adjustable summary length
* Fine-tuned domain-specific models

---

## Team Members

* P. Tejas Rao
* J. Sai Akshay
* A. Nithin

---

## Academic Project

Developed as a Major Project at:

**Sreenidhi Institute of Science and Technology (SNIST)**
Department of Computer Science and Engineering

---

## License

This project is intended for educational and research purposes.

---

## GitHub

If you found this project useful, consider starring the repository.
