# Week 4 – AI Study & Knowledge Assistant

## Project Overview
The AI Study & Knowledge Assistant is a Python-based application developed using Google Colab. It helps students study from PDF documents by retrieving relevant information, answering questions, generating summaries, and creating practice questions.

## Features
- **PDF Upload:** Upload study materials in PDF format.
- **Document Selection:** Select an uploaded PDF to study.
- **Question Answering:** Ask questions about the selected document and receive answers based on its content.
- **Source Reference:** Display the source PDF filename and page number for answers.
- **Document Summarization:** Generate a summary of the selected PDF.
- **Practice Questions:** Generate practice questions from the selected document.
- **Interactive Interface:** Use a Gradio-based interface to interact with the assistant.

## Technologies Used
- Python
- Google Colab
- PyMuPDF
- Sentence Transformers
- Scikit-learn
- Hugging Face Transformers
- Gradio
- PyTorch

## Models Used
- **all-MiniLM-L6-v2:** Generates text embeddings for document retrieval.
- **deepset/roberta-base-squad2:** Extracts answers from relevant document passages.
- **google/flan-t5-base:** Generates document summaries and practice questions.

## How to Run
1. Open the project notebook in Google Colab.
2. Install the required Python libraries.
3. Run the notebook cells in order to load the models and initialize the application.
4. Upload the study PDF documents.
5. Select a document from the dropdown.
6. Ask questions, generate summaries, or create practice questions using the interface.

## Project Workflow
1. Upload PDF documents.
2. Extract text and page information using PyMuPDF.
3. Divide the extracted text into smaller chunks.
4. Generate embeddings for the chunks.
5. Retrieve relevant chunks using cosine similarity.
6. Extract answers using the question-answering model.
7. Generate summaries and practice questions.
8. Display the results through the Gradio interface.

## Limitations
- Answer quality depends on the content
