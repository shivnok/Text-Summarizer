AI-Powered Text Summarizer

An AI-powered Text Summarization Web Application built using Python, FastAPI, Hugging Face Transformers, and the T5 (Text-to-Text Transfer Transformer) model.

This application takes long text or conversations as input and generates concise summaries while preserving the most important information.

Features

* Summarizes long text and conversations.
* Uses the pre-trained T5 Transformer model.
* Integrates Hugging Face Transformers.
* FastAPI-powered backend.
* Simple and user-friendly web interface.
* Supports text preprocessing before summarization.
* Uses PyTorch for model execution.
* Supports GPU acceleration when CUDA is available.

Technologies Used

* Python
* FastAPI
* PyTorch
* Hugging Face Transformers
* T5 (Text-to-Text Transfer Transformer)
* HTML
* CSS

Project Structure

Text-Summarizer/
│
├── app.py
├── index.html
├── saved_summary_model/
├── README.md

Installation

Clone the repository:

git clone YOUR_GITHUB_REPOSITORY_URL

Navigate to the project directory:

cd Text-Summarizer

Install the required libraries:

pip install fastapi uvicorn transformers torch sentencepiece

Run the Application

Start the FastAPI server:

python -m uvicorn app:app --reload

Open the application in your browser:

http://127.0.0.1:8000

How It Works

1. The user enters long text or a conversation.
2. The application preprocesses the input text.
3. The T5 tokenizer converts the text into tokens.
4. The T5 Transformer model generates a summary.
5. The tokenizer converts the generated tokens into readable text.
6. The application displays the summarized content.

Model Information

This project uses the T5 (Text-to-Text Transfer Transformer) architecture through Hugging Face Transformers.

T5 is a Transformer-based model designed to handle various NLP tasks using a text-to-text approach.

API Endpoint

POST /summarize/

Example request:

{
  "dialogue": "Enter your long conversation here."
}

Example response:

{
  "summary": "This is the generated summary."
}

Future Improvements

* Improve summary quality.
* Add support for PDF and DOCX files.
* Add download functionality for generated summaries.
* Improve the user interface.
* Optimize model inference performance.

Author

Shivam Kumar

AI/ML and Machine Learning Enthusiast