# Week 2 – Generative AI & LLM Development

## Character-Level Text Generator

### Overview
This project focuses on creating a small character-level language model that generates names or short text patterns from a starter character or sequence. The model learns character patterns from a dataset and predicts the next character to generate text.

### Objectives
- Prepare a text dataset.
- Create a character vocabulary.
- Implement text encoding and decoding.
- Split data into training and validation sets.
- Train a bigram language model.
- Calculate training and validation loss.
- Generate text samples from starter characters.

### Technologies Used
- Python
- PyTorch
- Google Colab

### Project Files
- `Character_Level_Text_Generator.ipynb` – Notebook containing the dataset preparation, model implementation, training, and text generation code.
- `character_level_model.pth` – Saved trained model.

### Implementation
The project uses a character-level bigram language model. Each character is converted into a numerical ID using a vocabulary. The model learns to predict the next character based on the current character.

The dataset is divided into training and validation data. The model is trained using the training data, while validation loss is used to evaluate its performance on unseen names.

### Results
The notebook displays the training and validation loss and generates ten text samples using starter characters.

### Conclusion
This project demonstrates the basic working of a character-level language model, including vocabulary creation, next-character prediction, model training, loss evaluation, and text generation.

