# SMS Spam Detection 

## Overview
This project explores **text classification** by implementing multiple models including `Simple RNN`, `Bidirectional LSTM`, `GRU`, and transfer learning using `BERT` to classify SMS messages as **spam** or **ham** (not spam). The aim is to compare these models and understand their performance differences.

## Objective
The objective ss to apply deep learning techniques for spam detection by building and training different recurrent neural network architectures and a transformer-based model. The project focuses on preprocessing text data, embedding implementation, model training, and evaluation.  

## Dataset
The `SMS Spam Collection dataset` contains a few thousand English-language SMS messages labeled as either **ham** (legitimate messages) or **spam** (unsolicited or advertising messages). The data is provided as plain text with one message per line, labeled accordingly.
 - `ham`: Go until jurong point, crazy.. Avaibale only..
 - `spam`: Free entry in 2 a wkly comp to win FA Cup fina...

## Features
 - Text **preprocessing** including tokenization and handling class imbalance
 - Splitting data into training and testing sets
 - Use of **pre-trained embeddings** such as `GloVe` or `Word2Vec` for word representation
 - Implementation of recurrent models: `Simple RNN`, `Bidirectional LSTM`, and `GRU`
 - Application of **transfer learning** using `BERT` with fine-tuning
 - Use of techniques like **dropout**, **normalization**, and **regularization** to improve model performance

## Challenges
 - Handling **imbalanced classes** between `spam` and `ham` messages
 - Managing **training time differences** between models including `RNN`, `LSTM`, and `Transformer`
 - Fine-tuning the `BERT` model with limited data and differing domains
 - Selecting the appropriate **model architecture** for short-text classification
 - Implementing effective **regularization** without underfitting or overfitting

## Analysis and Insights
 - The `Simple RNN` trained the fastest but had lower accuracy compared to more complex models
 - The `Bidirectional LSTM` improved accuracy but required significantly longer training time
 - The `Transformer` (`BERT`) model achieved the best accuracy but was the slowest to train
 - For short-text-classification, a single-direction `LSTM` may offer a good balance between performance and training time
 - **Transfer learning** offers powerful results but requires careful **fine-tuning** especially when training and testing data domains differ
 - Regularization and hyperparameter tuning play critical roles in optimizing model performance

## About
This Jupyter Notebook was completed as part of the **UCSC Silicon Valley Extension Deep Learning and Artificial Intelligence** program.
