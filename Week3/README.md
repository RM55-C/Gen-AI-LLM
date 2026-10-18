# Week 3 – Chat with Your Notes

## PDF-Based Question Answering System

### Overview
This project is a PDF-based question-answering system that allows users to ask questions about an uploaded document. It extracts text from the PDF, retrieves relevant passages, and generates answers using a question-answering model.

### Objectives
- Extract text from a PDF while preserving page numbers.
- Divide the extracted text into smaller chunks.
- Generate embeddings for the text chunks.
- Retrieve relevant passages using cosine similarity.
- Answer questions based on retrieved passages.
- Display answers along with their source page numbers.

### Technologies Used
- Python
- Google Colab
- PyMuPDF
- Sentence Transformers
- Scikit-learn
- Transformers
- RoBERTa

### Project Files
- `Chat_with_Your_Notes_Week3.ipynb` – Notebook containing the PDF extraction, chunking, embedding generation, retrieval, and question-answering implementation.
- Sample PDF – The document uploaded for testing the question-answering system.

### Implementation
The system first extracts text from the uploaded PDF using PyMuPDF and divides it into smaller passages called chunks. Each chunk retains its original page number.

Sentence Transformers converts the chunks into embeddings. When a user asks a question, the system generates a question embedding and compares it with the stored chunk embeddings using cosine similarity.

The most relevant passages are passed to a RoBERTa question-answering model, which extracts an answer from the retrieved text. The system displays the answer and its source page number.

### Testing
The system is tested using questions related to the uploaded PDF. The results include retrieved passages, generated answers, and source page numbers.

### Conclusion
This project demonstrates how PDF text extraction, embeddings, semantic retrieval, and question answering can be combined to create a document-based information retrieval system. It allows users to find relevant information from their study notes without manually searching through the entire document.

