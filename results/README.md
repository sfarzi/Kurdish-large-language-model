# Development of a Kurdish Language Model based on Llama and its Evaluation in a Question-Answering System

A Master's Thesis Project by **Pedram Asadzadeh**
Supervisor: **Dr. Saeed Farzi**
K. N. Toosi University of Technology

---

## 📝 Abstract

Natural Language Processing (NLP) plays a crucial role in the development of intelligent technologies. However, low-resource languages like Kurdish face significant challenges due to the scarcity of data and specialized models. This limitation hinders the development of practical applications such as question-answering systems, machine translation, and text analysis. This project addresses this gap by developing a native language model for Kurdish based on the advanced Llama architecture and evaluating its performance within a question-answering (QA) system. The primary challenges included collecting high-quality textual data and adapting the Llama model to the unique linguistic features of Kurdish, which required a specialized fine-tuning and transfer learning approach. The results demonstrate that the fine-tuned model achieves significant performance improvements in responding to Kurdish questions compared to base models, marking a substantial step forward for NLP technologies for low-resource languages.

### 🔑 Keywords
- Kurdish Language Model
- Llama Architecture
- Natural Language Processing (NLP)
- Question-Answering (QA) System
- Fine-Tuning & Transfer Learning
- Low-Resource Languages

---

## 📊 Key Results

The fine-tuned model demonstrates a substantial improvement across all evaluation metrics compared to the base Llama model and other multilingual baselines. This confirms our primary hypothesis that transfer learning via fine-tuning is a highly effective strategy for low-resource languages.

![Performance Comparison Chart](chart_result_en.png)

| Metric             | mBERT (Baseline) | XLM-R | Llama-3-7B (Base) | **Kurdish-Llama-7B (Fine-tuned)** |
| :----------------- | :---: | :---: | :---: | :---: |
| **Accuracy (%)** | 65    | 72    | 78    | **88** |
| **F1-Score (%)** | 62.0  | 70.0  | 75.0  | **85.0** |
| **Perplexity (↓)** | 45    | 38    | 32    | **25** |
| **BLEU** | 40.0  | 55.0  | 68.0  | **82.0** |

---

## ⚙️ Methodology

### Data Collection and Preprocessing

A significant challenge for this project was the creation of a suitable Kurdish dataset. A corpus of approximately **1 million tokens** was gathered from diverse online sources to ensure a broad and representative sample of the language.

-   **Data Sources**: The data was collected from prominent Kurdish news websites (**Rudaw, Kurdistan24**), social media platforms (**Telegram, Twitter**), and encyclopedic resources like **Kurdish Wikipedia**. This multi-source approach helped capture a wide range of topics and writing styles.
-   **Preprocessing Pipeline**: To prepare the raw text for the model, a rigorous preprocessing pipeline was implemented, which included:
    1.  **Data Cleansing**: Removal of HTML tags, URLs, special characters, and other non-linguistic noise.
    2.  **Normalization**: Standardization of character variations (e.g., unifying different forms of 'ی' and 'ک') and correcting common typographical errors.
    3.  **Tokenization**: The text was segmented into individual words or sub-words (tokens) to create a vocabulary for the model.
    4.  **Stop Word Removal**: Common words with little semantic value (e.g., prepositions) were removed to allow the model to focus on more meaningful terms.

### Model Fine-Tuning

The core of this project is the adaptation of the pre-trained `Llama-3-7B` model for the Kurdish language. Due to the immense computational cost of full fine-tuning, a **Parameter-Efficient Fine-Tuning (PEFT)** method was employed.

-   **QLoRA (Quantized Low-Rank Adaptation)**: We utilized QLoRA, an advanced technique that significantly reduces memory usage. It works by:
    1.  **4-bit NormalFloat Quantization**: The weights of the large pre-trained model are quantized from 32-bit to 4-bit, drastically cutting down the model size.
    2.  **Low-Rank Adapters (LoRA)**: Instead of training all the model's billions of parameters, small, trainable "adapter" matrices are added to the model. Only these adapters are updated during training, making the process highly efficient.
    3.  **Paged Optimizers**: This technique further optimizes memory management by preventing memory spikes that can occur during training.

This methodology allowed us to successfully fine-tune the Llama-3-7B model on the Kurdish dataset using limited computational resources, a critical requirement for research on low-resource languages.

---

## 🚀 Getting Started

This repository provides the code and instructions to reproduce the project's results.

### Prerequisites

- Python 3.9+
- NVIDIA GPU with CUDA 11.8+ (at least 24GB VRAM recommended, e.g., RTX 3090/A100)
- Git

### Installation and Execution

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/sfarzi/Kurdish-large-language-model.git](https://github.com/sfarzi/Kurdish-large-language-model.git)
    cd Kurdish-large-language-model
    ```

2.  **Install dependencies:**
    ```bash
    pip install -r requirements.txt
    ```

3.  **Run the pipeline:**
    Execute the scripts in order to replicate the full process from data preparation to evaluation.
    ```bash
    # 1. Preprocess the raw data
    python src/preprocessing.py

    # 2. Fine-tune the Llama model
    python src/fine_tuning.py

    # 3. Evaluate the fine-tuned model
    python src/evaluation.py
    ```

---

