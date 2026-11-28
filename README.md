# 📚 Smart PDF RAG Chatbot

An AI-powered PDF chatbot built using **Python, Streamlit, FAISS, Sentence Transformers, and Ollama**.

This project uses **Retrieval-Augmented Generation (RAG)** to help users upload PDF documents and ask questions about their content. It retrieves relevant information from the uploaded PDF and uses a locally running LLM to generate answers.

## 🚀 Features

- Upload PDF documents.
- Extract text from PDF files.
- Split text into smaller chunks.
- Generate text embeddings using Sentence Transformers.
- Store embeddings using FAISS vector search.
- Retrieve the top 4 relevant text chunks.
- Generate answers using the Llama 3.2 model through Ollama.
- Display source page numbers.
- Interactive chatbot interface using Streamlit.
- Run AI inference locally without a paid API key.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Streamlit | Chatbot web interface |
| PyMuPDF | PDF text extraction |
| Sentence Transformers | Text embeddings |
| FAISS | Vector similarity search |
| Ollama | Local LLM execution |
| Llama 3.2 3B | Answer generation |
| NumPy | Numerical operations |

## 🧠 RAG Architecture

The application follows these steps:

1. **PDF Upload:** User uploads a PDF document.
2. **Text Extraction:** PyMuPDF extracts text from the PDF.
3. **Text Chunking:** Extracted text is divided into chunks of 500 words with 100-word overlap.
4. **Embedding Generation:** Sentence Transformers converts chunks into numerical vectors.
5. **Vector Storage:** FAISS stores the vectors for similarity search.
6. **Retrieval:** The user's question is converted into an embedding, and the top 4 relevant chunks are retrieved.
7. **Answer Generation:** Ollama runs Llama 3.2 3B to generate an answer using the retrieved context.

## 📁 Project Structure

```text
smart-pdf-rag-chatbot/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

## 💻 Installation and Setup

### 1. Clone the repository

```bash
git clone https://github.com/prajudhamane8010/smart-pdf-rag-chatbot.git
```

### 2. Navigate to the project folder

```bash
cd smart-pdf-rag-chatbot
```

### 3. Create a virtual environment

```bash
python -m venv venv
```

### 4. Activate the virtual environment (Windows)

```powershell
venv\Scripts\activate
```

### 5. Install dependencies

```bash
pip install -r requirements.txt
```

### 6. Install Ollama

Download Ollama from:

https://ollama.com/download

### 7. Download the AI model

```bash
ollama run llama3.2:3b
```

Keep Ollama running so the application can connect to its local API.

### 8. Run the application

Open a terminal in the project folder and execute:

```bash
streamlit run app.py
```

The application will open in your browser.

## 📖 How to Use

1. Launch the application.
2. Upload a PDF document.
3. Click **Process PDF**.
4. Wait for document processing to complete.
5. Enter a question related to the PDF.
6. Get an AI-generated answer with source page references.

## ⚙️ Models Used

**Embedding Model:** `sentence-transformers/all-MiniLM-L6-v2`

**Language Model:** `llama3.2:3b`

Both models can run locally, although the embedding model is downloaded from Hugging Face when first needed.

## ⚠️ Current Limitations

- The current version processes one PDF at a time.
- Scanned PDFs without extractable text are not supported.
- Answer quality depends on document quality and retrieval relevance.
- The application requires Ollama to be installed and running locally.
- The current FAISS index and document chunks are kept in application session memory.

## 🔮 Future Improvements

- Support multiple PDF uploads.
- Add conversation memory.
- Improve retrieval using reranking.
- Add persistent vector database storage.
- Support scanned PDFs using OCR.
- Improve chatbot interface.
- Deploy the application online.

## 👩‍💻 Author

**Prajwal Dhamane**

GitHub: https://github.com/prajudhamane8010

## 📸 Demo

![Smart PDF Chatbot Demo](chatbot-demo.png)