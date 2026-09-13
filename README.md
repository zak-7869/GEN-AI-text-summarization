# Generative AI: Text Summarization

This repository contains an implementation of a Generative AI application for condensing long documents and articles into short, readable summaries. It utilizes **Hugging Face models** configured through the high-level `transformers` pipeline for efficient Natural Language Processing (NLP).

## 🚀 Overview

The project provides an isolated, ready-to-run environment to condense paragraphs or extensive reports into coherent summaries while maintaining core contextual logic. Everything is packaged in the `TEXT-SUMMARIZATION.ipynb` Jupyter Notebook.

## 🛠️ Features

* **Hugging Face Pipeline:** Implements the `transformers` library pipeline optimized specifically for text summarization tasks.
* **Pre-trained Language Models:** Capable of loading state-of-the-art encoder-decoder architectures out-of-the-box.
* **Custom Parameter Tuning:** Easily adjust constraints such as `max_length` and `min_length` to match your target summary density.

## 📋 Prerequisites

Before running the notebook, ensure you have the following installed:

* Python 3.8 or higher
* Jupyter Notebook or JupyterLab
* A stable internet connection (to download the pre-trained tokenizers and model weights during first execution)

## 🔧 Installation & Setup

1. **Clone the Repository:**
   ```bash
   git clone https://github.com
   cd GEN-AI-text-summarization
   ```

2. **Create a Virtual Environment:**
   ```bash
   python -m venv venv
   # On Windows:
   venv\Scripts\activate
   # On macOS/Linux:
   source venv/bin/activate
   ```

3. **Install Dependencies:**
   ```bash
   pip install notebook torch transformers
   ```

## 💻 Usage

1. **Launch Jupyter Notebook:**
   ```bash
   jupyter notebook
   ```

2. Open the **`TEXT-SUMMARIZATION.ipynb`** file from the Jupyter web dashboard.
3. Paste the large block of text or article you want to summarize into the designated text string variable.
4. Run all code cells sequentially to download your model checkpoint of choice and return the condensed text.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page if you want to contribute.
