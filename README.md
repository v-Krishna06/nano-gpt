# Nano GPT: Building GPT from Scratch Using PyTorch

## Overview

Nano GPT is an educational implementation of a character-level language model using Python and PyTorch. The project explores the fundamental concepts behind Generative Pre-trained Transformers (GPT), starting with a simple Bigram Language Model and progressing towards a Transformer-based architecture.

The model is trained on the Tiny Shakespeare dataset to learn character patterns and generate Shakespeare-style text.

The primary objective is to understand the internal working of GPT architectures by implementing their core components from scratch.

## Project Components

The project contains two implementations:

### 1. Bigram Language Model (`bigram.py`)

A basic character-level language model that predicts the next character based only on the current character.

Key concepts:
- Character-level tokenization
- Token embeddings
- Next-character prediction
- Probability-based text generation

### 2. GPT Transformer (`v2.py`)

A Transformer-based language model that uses self-attention mechanisms to capture contextual relationships between characters in a sequence.

Key concepts:
- Token and positional embeddings
- Self-attention mechanism
- Causal masking
- Multi-head attention
- Feed-forward neural networks
- Transformer blocks
- Residual connections
- Layer normalization
- Dropout
- Autoregressive text generation

## Model Architecture

The GPT implementation consists of the following components:

| Component | Description |
|---|---|
| Token Embeddings | Converts input characters into numerical vector representations. |
| Positional Embeddings | Encodes positional information for each character in a sequence. |
| Self-Attention | Learns relationships between characters while preventing access to future positions. |
| Multi-Head Attention | Processes multiple attention representations in parallel. |
| Feed-Forward Network | Applies nonlinear transformations to learned representations. |
| Transformer Blocks | Combine attention and feed-forward networks using residual connections and layer normalization. |
| Language Modelling Head | Produces logits for next-character prediction. |
| Text Generation | Generates new text through autoregressive probability sampling. |

## Technologies Used

- Python
- PyTorch
- Deep Learning
- Natural Language Processing
- Neural Networks
- Transformer Architecture

## Project Structure

```text
nano-gpt/
│
├── bigram.py
├── v2.py
├── input.txt
├── README.md
├── requirements.txt
└── .gitignore
```

| File | Description |
|---|---|
| `bigram.py` | Implementation of the Bigram Language Model. |
| `v2.py` | Implementation of the GPT Transformer architecture. |
| `input.txt` | Training dataset containing Shakespeare's text. |
| `README.md` | Project documentation. |
| `requirements.txt` | Python dependency list. |
| `.gitignore` | Specifies files excluded from Git tracking. |

## Installation and Setup

### Prerequisites

- Python 3.9 or higher
- PyTorch
- Basic understanding of Python

### 1. Clone the Repository

```bash
git clone https://github.com/v-Krishna06/nano-gpt.git
```

### 2. Navigate to the Project Directory

```bash
cd nano-gpt
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

Alternatively, install PyTorch directly:

```bash
pip install torch
```

### 4. Run the Bigram Language Model

```bash
python bigram.py
```

### 5. Run the GPT Transformer Model

```bash
python v2.py
```

Ensure that `input.txt` is present in the project directory before executing either script.

## Dataset

The project uses the Tiny Shakespeare dataset, which contains text from Shakespeare's works.

The dataset is processed at the character level. Each unique character is assigned an integer index, allowing the model to learn character sequences and predict subsequent characters.

The trained model generates new text based on the patterns learned from the dataset.

## Training Configuration

The GPT implementation uses the following hyperparameters:

| Parameter | Value |
|---|---:|
| Batch Size | 16 |
| Block Size | 128 |
| Maximum Training Iterations | 5000 |
| Evaluation Interval | 500 |
| Learning Rate | 0.0003 |
| Embedding Dimension | 128 |
| Number of Attention Heads | 4 |
| Number of Transformer Layers | 4 |
| Dropout | 0.2 |
| Optimizer | AdamW |

These parameters can be modified to experiment with different model configurations and training performance.

## Learning Objectives

This project focuses on understanding:

- The fundamentals of character-level language modelling.
- How neural networks learn patterns from sequential data.
- The role of token and positional embeddings.
- The mathematical working of self-attention.
- The purpose of multi-head attention.
- The structure and functionality of Transformer blocks.
- Autoregressive next-character prediction.
- The training and evaluation of language models using PyTorch.

## Future Improvements

Potential extensions to the project include:

- Experimenting with different Transformer configurations.
- Implementing temperature-based text generation.
- Visualizing training and validation loss.
- Improving training efficiency.
- Experimenting with different training datasets.
- Exploring token-level language modelling.
- Developing an interactive text-generation interface.

## References

This project is based on the educational tutorial by Andrej Karpathy:

**Let's build GPT: from scratch, in code, spelled out.**

[Watch the tutorial](https://www.youtube.com/watch?v=kCc8FmEb1nY)

The project is intended for educational purposes and explores the fundamental concepts of GPT through practical implementation.

## Author

**Krishna Verma**

GitHub: [v-Krishna06](https://github.com/v-Krishna06/nano-gpt)
