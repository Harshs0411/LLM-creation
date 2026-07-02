# 🤖 Transformer Language Model (PyTorch)

This project implements a Transformer-based Language Model from scratch using PyTorch. It demonstrates the core components of the Transformer architecture, including tokenization, embeddings, multi-head self-attention, feed-forward networks, positional encoding, and autoregressive text generation.

## Features

- Transformer architecture built from scratch
- Tokenization using OpenAI's `tiktoken`
- PyTorch implementation
- Custom Dataset and DataLoader
- Training loop with optimizer
- Text generation using autoregressive decoding

## Technologies Used

- Python
- PyTorch
- tiktoken

## Project Structure

```text
transformer-language-model/
│── transformer.ipynb
│── README.md
│── requirements.txt
```

## Installation

### Clone the repository

```bash
git clone https://github.com/Harshs0411/transformer-language-model.git
```

### Move into the project

```bash
cd transformer-language-model
```

### Install dependencies

```bash
pip install -r requirements.txt
```

## Run

Open the notebook:

```bash
jupyter notebook transformer.ipynb
```

or

```bash
jupyter lab
```

## Project Components

- Tokenization using `tiktoken`
- Dataset preparation
- Embedding Layer
- Positional Encoding
- Multi-Head Self-Attention
- Feed Forward Network
- Transformer Block
- Training Loop
- Text Generation

## Learning Objectives

This project was built to understand the internal working of Large Language Models by implementing the Transformer architecture from scratch instead of relying on high-level libraries.

## Future Improvements

- Train on larger datasets
- Add model checkpointing
- Implement beam search decoding
- Support GPU training
- Add inference script
- Fine-tune pretrained models

## Author

**Harsh Singhal**

GitHub: https://github.com/Harshs0411