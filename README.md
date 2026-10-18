# Skill Nexis – Generative AI & LLM Development Internship

## Overview

This repository contains the assignments, mini-projects, and major project completed as part of the four-week Generative AI & LLM Development internship program at Skill Nexis.

The program focuses on understanding language models, designing effective prompts, training small language models, implementing semantic search and Retrieval-Augmented Generation (RAG), and developing AI applications using educational documents.

The repository organizes the learning activities and practical implementations completed throughout the four weeks.

## Internship Objectives

- Understand the fundamentals of generative AI and language models.
- Develop skills in prompt design and evaluation.
- Learn text tokenization, encoding, and language model training.
- Understand embeddings, semantic similarity, and document retrieval.
- Implement question-answering applications using educational documents.
- Evaluate AI-generated responses for correctness and reliability.
- Develop and document an interactive AI application.

## Weekly Learning Activities

### Week 1 – Generative AI & Language Model Fundamentals

**Topics Covered**
- Artificial intelligence, machine learning, deep learning, and generative AI.
- Language model prediction.
- Tokens, context windows, and embeddings.
- Pretraining, instruction tuning, and inference.
- Transformers and attention.
- Prompt structure, examples, and output constraints.
- Hallucinations and checking generated answers.

**Assignment 1: Prompt Design & Evaluation**

The assignment involves:
- Explaining tokens, context windows, inference, and hallucinations.
- Designing prompts for summarization, extraction, classification, and question answering.
- Comparing basic prompts with improved prompts on ten examples.
- Recording correctness and instruction-following errors.
- Explaining the differences between prompting, RAG, and fine-tuning.

**Mini Project 1: AI Text Summarizer**

Build a Python notebook using an existing text-generation or summarization model.

Required features:
- Accept text input and produce a short summary.
- Support a requested summary length.
- Handle empty or excessively long input.
- Evaluate five examples for factual accuracy.

Deliverables:
- Working notebook.
- Five input-summary examples.
- Evaluation results.
- Explanation of the model and prompts used.

### Week 2 – Creating a Small Language Model

**Topics Covered**
- Preparing a text dataset.
- Character-level tokenization.
- Vocabulary creation and encoding/decoding.
- Next-token prediction and bigram language models.
- Training loss and validation loss.
- Sampling generated text.
- Conceptual introduction to self-attention.

**Assignment 2: Language Model Training**

The assignment involves:
- Preparing a small public-domain or openly licensed text dataset.
- Building a character vocabulary.
- Implementing text encoding and decoding.
- Creating separate training and validation data.
- Training a bigram language model and recording its losses.
- Comparing generated samples before and after training.

**Mini Project 2: Character-Level Text Generator**

Create a small model that generates names or short text patterns from a starter character or sequence.

Deliverables:
- Training notebook.
- Saved model.
- Training and validation loss results.
- Ten generated samples.

### Week 3 – Embeddings, Semantic Search & RAG

**Topics Covered**
- Text embeddings and similarity.
- Extracting text from PDFs.
- Dividing documents into chunks.
- Retrieving relevant passages.
- Retrieval-Augmented Generation (RAG).
- Returning source references.
- Handling questions that documents cannot answer.

**Assignment 3: Document Retrieval Evaluation**

The assignment involves:
- Extracting text from a small PDF.
- Creating chunks with page references.
- Generating embeddings.
- Retrieving relevant passages for ten questions.
- Comparing two chunk sizes.
- Recording whether the retrieved passages contain the answer.

**Mini Project 3: Chat with Your Notes**

Build a question-answering tool for one study document.

Required features:
- Load a text-based PDF and accept a question.
- Retrieve relevant passages.
- Generate an answer using those passages.
- Display source page numbers.
- Return "I could not find this in the document" when evidence is insufficient.

Deliverables:
- Working code or notebook.
- Sample PDF.
- Ten test questions with retrieval results.
- Sample answers with page references.

### Week 4 – AI Application Development & Major Project

**Topics Covered**
- Connecting retrieval and generation to a user interface.
- Maintaining chat history without mixing document sources.
- Prompt templates and response formatting.
- Handling unsupported questions.
- Testing hallucinations and misleading document instructions.
- Basic latency measurement and error handling.
- Application documentation and demonstration.

**Assignment 4: AI Assistant Evaluation**

Create a 20-question test set and evaluation report.

The test set includes:
- Ten questions directly answered in the documents.
- Five questions requiring information from multiple passages.
- Five questions whose answers are absent.

The evaluation records:
- Answer correctness.
- Source accuracy.
- Response time.
- Whether the assistant appropriately declines unsupported questions.

**Major Project: AI Study & Knowledge Assistant**

Build an assistant that answers questions using a collection of course notes or educational documents.

Required features:
- Load at least three text-based documents.
- Ask questions through a Gradio chat interface.
- Return answers with document and page references.
- Generate a summary of a selected document.
- Generate five practice questions from supplied material.
- Handle missing information and invalid uploads.
- Include the 20-question evaluation report.

**Project Workflow**
1. Load educational PDF documents.
2. Extract text and page information.
3. Divide extracted text into smaller chunks.
4. Generate embeddings for document chunks.
5. Retrieve relevant passages based on user questions.
6. Generate answers using retrieved document content.
7. Generate summaries and practice questions.
8. Display results through a Gradio interface.
9. Evaluate the assistant using the 20-question test set.

**Submission Requirements**
- Source code.
- Dependency file.
- README.
- Sample documents.
- Evaluation report.
- Two-to-three-minute demonstration.

## Technologies and Tools

The program introduces or uses the following technologies and concepts across its weekly activities:

- Python
- Jupyter Notebook / Google Colab
- Text tokenization and vocabulary creation
- Language model training
- Embeddings and cosine similarity
- Retrieval-Augmented Generation (RAG)
- PDF text extraction
- Hugging Face Transformers
- Sentence Transformers
- PyTorch
- Gradio

The specific tools and libraries used may vary between individual assignments and projects.

## Evaluation and Testing

The internship projects involve evaluating language model outputs and application behavior.

Evaluation activities include:
- Comparing basic and improved prompts.
- Recording language model training and validation losses.
- Comparing generated text before and after training.
- Evaluating document retrieval using ten questions.
- Comparing document chunk sizes.
- Testing direct-answer, multi-passage, and absent-answer questions.
- Checking answer correctness and source references.
- Recording response time and unsupported-question handling.

## Repository Structure

```text
Skill-Nexis-LLM-Development/
├── Week1/
│   ├── Assignment1/
│   └── MiniProject1/
├── Week2/
│   ├── Assignment2/
│   └── MiniProject2/
├── Week3/
│   ├── Assignment3/
│   └── MiniProject3/
├── Week4/
│   ├── Assignment4/
│   └── MajorProject/
│       ├── AI_Study_Knowledge_Assistant.ipynb
│       ├── sample_documents/
│       └── evaluation_report/
└── README.md
```

The directory structure is a suggested organization for the internship deliverables. Add the actual notebooks, source files, sample documents, and reports to their corresponding folders.

## Conclusion

The four-week Generative AI & LLM Development internship provides practical exposure to prompt engineering, language model training, text generation, semantic search, RAG, and AI application development.

The weekly assignments and projects demonstrate the progression from understanding language model fundamentals to developing and evaluating an interactive AI Study & Knowledge Assistant.
