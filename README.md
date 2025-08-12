### NLP Text Summarization

## 📌 Overview

This project demonstrates Natural Language Processing (NLP) techniques for text preprocessing and summarization.
It explores different summarization algorithms such as:

    LSA (Latent Semantic Analysis)

    Luhn Summarizer

    LexRank

    TextRank

The notebook walks through the process of cleaning raw text, applying NLP transformations, and generating concise summaries using the Sumy library.

## 📂 Features

        Text Preprocessing

        Lowercasing

        Removing punctuation & numbers

        Tokenization

        Stopword removal

        Lemmatization

    Summarization Methods

        LSA, Luhn, LexRank, and TextRank

    Integration with SpaCy for linguistic processing

    Example workflow from raw text → cleaned text → summary

## 🛠 Requirements

Install the necessary dependencies:

pip install nltk spacy sumy
python -m spacy download en_core_web_sm

The notebook also downloads required NLTK resources automatically:

    punkt

    stopwords

    wordnet

## 🚀 Usage

    Open the Notebook in Jupyter or VSCode.

    Run all cells to:

        Preprocess the input text

        Generate summaries using multiple algorithms

    Customize input text by editing sample_text or replacing it with your own dataset.

## 📜 Example Output

# Original Text:

    Lorem Ipsum is simply dummy text of the printing and typesetting industry...

# Cleaned Text:

    lorem ipsum simply dummy text printing typesetting industry lorem ipsum industry standard dummy text

# Generated Summary (TextRank Example):

    Lorem Ipsum has been the industry's standard dummy text since the 1500s.

## 📌 Notes

    The number of sentences in the generated summary can be adjusted in the summarization functions.

    Works best on longer, coherent text rather than very short snippets.

    You can easily integrate this pipeline with Streamlit for a web-based summarization tool.
