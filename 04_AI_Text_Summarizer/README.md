# AI Text Summarizer

## 1. Project Overview

AI Text Summarizer is a Python-based application that automatically generates concise summaries from lengthy text using a pretrained AI model.

The project uses the DistilBART model from Hugging Face to understand and summarize input text.

## 2. Technologies Used

- Python
- Google Colab
- Hugging Face Transformers
- DistilBART
- PyTorch
- Pandas

## 3. AI Model Used

**Model Name:** sshleifer/distilbart-cnn-12-6

The project uses an existing pretrained summarization model. No additional model training is required.

## 4. Features

- Accepts text input from the user.
- Generates short, medium and long summaries.
- Handles empty input.
- Handles excessively long input using token truncation.
- Uses beam search for summary generation.
- Evaluates generated summaries using five examples.

## 5. Implementation

The project uses the Hugging Face Transformers library to load the pretrained DistilBART model.

The input text is tokenized and passed to the model. The model generates a summary, which is decoded and displayed to the user.

## 6. Testing and Evaluation

The summarizer was tested using five different topics:

1. Artificial Intelligence
2. Education
3. Healthcare
4. Environment
5. Technology

The generated summaries were manually evaluated based on:

- Preservation of the main idea.
- Factual consistency with the original text.
- Relevance of the generated summary.

## 7. Conclusion

The AI Text Summarizer demonstrates how pretrained language models can be used to automatically summarize lengthy text.

The project successfully generates summaries with different length settings and handles basic input validation.

## 8. Future Improvements

- Develop a simple web interface.
- Support document uploads.
- Improve summary quality.
- Add more evaluation metrics.
