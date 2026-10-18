# Week 1 – Generative AI & LLM Development

## Overview
This repository contains the Week 1 assignment and mini project for the Generative AI & LLM Development program at Skill Nexis.

The work focuses on understanding language models, prompt design, and evaluating AI-generated outputs through a practical text summarization project.

## Topics Covered
- Artificial Intelligence, Machine Learning, Deep Learning, and Generative AI
- What language models predict
- Tokens, context windows, and embeddings
- Pretraining, instruction tuning, and inference
- Transformers and attention
- Prompt structure, examples, and output constraints
- Hallucinations and checking generated answers

## Assignment 1: Prompt Design & Evaluation
The assignment covers the following tasks:

1. Explain tokens, context windows, inference, and hallucinations.
2. Write prompts for summarization, extraction, classification, and question answering.
3. Compare basic prompts with improved prompts on ten examples.
4. Record correctness and instruction-following errors.
5. Explain the differences between prompting, Retrieval-Augmented Generation (RAG), and fine-tuning.

## Mini Project 1: AI Text Summarizer

### Project Description
The AI Text Summarizer is a Python-based application developed in Google Colab. It uses an existing pretrained language model to generate shorter summaries of longer text passages while retaining their main information.

### Model Used
**DistilBART – `sshleifer/distilbart-cnn-12-6`**

DistilBART is a pretrained transformer-based summarization model. It generates summaries by identifying important information from the input text and expressing it in a shorter form.

The model is loaded using the Hugging Face Transformers library.

### Features
- Accepts text input from the user.
- Generates a short summary of the provided text.
- Supports a requested summary length.
- Handles empty input.
- Handles excessively long input through input length checks and processing limits.
- Evaluates five input-summary examples for factual accuracy.

### Technologies Used
- Python
- Google Colab
- Hugging Face Transformers
- PyTorch
- DistilBART

### Project Workflow
1. Install the required Python libraries.
2. Load the pretrained summarization model.
3. Accept text and the requested summary length.
4. Generate a summary using the model.
5. Display the original text and generated summary.
6. Evaluate five examples by checking whether their summaries preserve the original facts.

### Evaluation
Five examples are used to assess the factual accuracy of the generated summaries.

The evaluation records:
- Original input text
- Generated summary
- Factual accuracy result

The summaries are reviewed to determine whether they retain the important information without introducing incorrect facts.

## How to Run
1. Open the project notebook in Google Colab.
2. Run the installation and model-loading cells.
3. Run the summarization function.
4. Enter a paragraph and the desired summary length when prompted.
5. Run the five-example evaluation cells to review the generated summaries.

## Learning Outcomes
- Understand the basic concepts of Generative AI and language models.
- Learn how pretrained models can be used for text summarization.
- Practice writing prompts and controlling model output.
- Understand the importance of checking AI-generated information for factual accuracy.
- Gain practical experience using Python and Hugging Face Transformers.

## Conclusion
This Week 1 project combines fundamental concepts of Generative AI with practical implementation and evaluation. The AI Text Summarizer demonstrates how a pretrained language model can be used to shorten text and why generated outputs should be checked for accuracy.
