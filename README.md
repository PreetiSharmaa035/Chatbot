# Chat with PDF using Gemini and Streamlit

This project is a Streamlit web application that allows you to chat with your PDF documents using Google's Gemini models for generating responses and Langchain for handling the document processing and vector storage.

## Features

* Upload multiple PDF files.
* Extract text from PDFs.
* Create vector embeddings of the text content using Google Generative AI embeddings.
* Store embeddings in an in-memory vector store for quick similarity search.
* Answer questions based on the content of the uploaded PDFs using a conversational chain with Google's Gemini model.

## Setup

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/310511/CHATBOT.git
    cd CHATBOT
    ```

2.  **Create a virtual environment:**
    ```bash
    python3 -m venv .venv
    ```

3.  **Activate the virtual environment:**
    ```bash
    source .venv/bin/activate
    ```

4.  **Install the required packages:**
    ```bash
    pip install -r requirements.txt
    ```

5.  **Set up your API Keys:**
    - Create a `.env` file in the root directory of the project.
    - Add your API keys in the following format:
      ```
      # Required: At least one of these
      GOOGLE_API_KEY=your_gemini_api_key_here
      GROQ_API_KEY=gsk_your_groq_api_key_here
      
      # Optional: For enhanced OCR processing
      ONLINE_OCR_API=your_ocr_api_key_here
      ```
      - **Gemini API Key**: Get from [Google AI Studio](https://makersuite.google.com/app/apikey)
      - **Groq API Key**: Get from [Groq Console](https://console.groq.com/)
      - **OCR API Key**: Get from [OCR.space](https://ocr.space/ocrapi) (optional)

## Running the App

1.  Make sure your virtual environment is activated (`source .venv/bin/activate`).
2.  Run the Streamlit application:
    ```bash
    streamlit run app.py
    ```
3.  The app will open in your web browser.

## Deployment on Streamlit Cloud

This application is configured to be easily deployed on Streamlit Cloud. Ensure you have:

1.  Pushed your latest code to your GitHub repository.
2.  Added your `GOOGLE_API_KEY` as a secret in your Streamlit Cloud app settings.
3.  Configured the main file path to `app.py`.

Streamlit Cloud will automatically install the dependencies from `requirements.txt`.

## Troubleshooting

### Google API Quota Issues
If you encounter "429 You exceeded your current quota" errors with Gemini:
- The app now uses keyword-based text search instead of vector embeddings
- This avoids Google's embedding API quota limits
- You can still use Gemini for chat responses without quota issues

### OCR Processing
- **Local OCR**: Install tesseract with `brew install tesseract` (macOS) or `apt-get install tesseract-ocr` (Ubuntu)
- **Online OCR**: Add your OCR API key to the `.env` file for enhanced processing

### API Key Setup
- At least one API key (Gemini or Groq) is required
- Both keys can be used simultaneously for redundancy
- The app will automatically fall back to available APIs 