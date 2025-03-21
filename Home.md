Welcome to the LayoutLM_V3_Fine_Tuning wiki!

This script is designed to fine-tune Microsoft's LayoutLMv3 model for document classification using images of document pages. It utilizes Hugging Face Transformers and PyTorch to train and evaluate the model on a dataset containing labeled document images. The main tasks handled by the script are:

Loading and Preprocessing Data

Reads training and testing images from specified directories (train_dataset_path and test_dataset_path).
Assigns numeric labels to classes and creates a Pandas DataFrame.
Splits the dataset into training and validation sets (80% training, 20% validation).
Feature Extraction and Tokenization

Initializes LayoutLMv3Processor, which combines a feature extractor (for images) and a tokenizer (for text).
Uses the encode_example function to convert images into tokenized format with necessary padding and truncation.
Training the Model

Loads LayoutLMv3ForSequenceClassification, a variant of LayoutLMv3 adapted for classification tasks.
Uses Hugging Face’s Trainer API to fine-tune the model.
Configures training arguments such as batch size, learning rate, number of epochs, logging, and model checkpointing.
Inference and Evaluation

Performs inference on the test dataset using the fine-tuned model.
Saves predictions in a CSV file (predictions.csv).
Calculates accuracy and generates a classification report, which is saved to a text file (classification_report.txt).


