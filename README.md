# RAG Application using LangChain, OpenAI, and FAISS

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=for-the-badge&logo=chainlink&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=for-the-badge&logo=openai&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google%20Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
![FAISS](https://img.shields.io/badge/FAISS-Meta-0467DF?style=for-the-badge&logo=facebook&logoColor=white)

![RAG Workflow](./Workflow-of-PDF-Summarisation-Tool.webp)

A production-ready Retrieval-Augmented Generation (RAG) pipeline built using LangChain, OpenAI API, and FAISS (Facebook AI Similarity Search) to retrieve relevant context and generate accurate responses using a large language model.

---

## 🌟 Overview

Retrieval-Augmented Generation (RAG) connects large language models (LLMs) to external data sources. Instead of relying solely on the static knowledge the LLM was trained on, a RAG pipeline retrieves relevant snippets from your documents and feeds them to the LLM as context to answer user queries accurately.

### Key Benefits:
- **Reduces Hallucination:** Answers are anchored in the retrieved context.
- **Cost-Effective:** Avoids expensive model fine-tuning.
- **Domain-Specific:** Dynamically injects private documents (e.g., policy manuals, transcripts) into the prompt.
- **Credible & Traceable:** Provides clear context-based references.

---

## 🏗️ Architecture Workflow

The application operates in three main stages:

```mermaid
graph TD
    A[Data Ingestion] --> B[Text Chunking]
    B --> C[Vector Embeddings]
    C --> D[FAISS Vector Store]
    D --> E[User Query]
    E --> F[Context Retrieval]
    F --> G[LLM Generation]
    G --> H[Final Response]
```

1. **Data Ingestion:** Loads external unstructured data (e.g., `state_of_the_union.txt`).
2. **Chunking:** Splits the loaded text into smaller, overlapping chunks using the `RecursiveCharacterTextSplitter`.
3. **Embeddings & Vector Store:** Converts text chunks into dense vector representations using `OpenAIEmbeddings` and indexes them in a local `FAISS` vector store.
4. **Retrieval & Generation:** Matches the user query against the vector store to retrieve the top relevant chunks, builds a custom prompt template, and passes it to the `gpt-3.5-turbo` model to generate a concise, context-aware answer.

---

## 📂 Project Structure

```text
├── RAG_Application_using_Langchain_OpenAI_API_and_FAISS.ipynb   # Main Jupyter Notebook
├── state_of_the_union.txt                                       # Context document source file
├── requirements.txt                                             # Python dependencies
├── .env.example                                                 # Example environment config
└── .gitignore                                                   # Git exclusion rules
```

---

## 🚀 Setup & Installation

Follow these steps to run the RAG application locally:

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
```

### 2. Create a Virtual Environment
```bash
# Windows
python -m venv venv
venv\Scripts\activate

# macOS / Linux
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables
Copy `.env.example` to `.env` and enter your OpenAI API Key:
```bash
cp .env.example .env
```
Open `.env` and fill in your API Key:
```env
OPENAI_API_KEY=sk-proj-...
```

---

## 💻 Usage

### Local Execution (Jupyter)
1. Launch Jupyter Notebook or use VS Code's built-in notebook editor:
   ```bash
   jupyter notebook
   ```
2. Open `RAG_Application_using_Langchain_OpenAI_API_and_FAISS.ipynb`.
3. Run all cells sequentially. The code will automatically load your API key from the local `.env` file.

### Google Colab Execution
This notebook is fully compatible with Google Colab.
1. Upload the notebook to Google Drive or open it directly in Colab.
2. In Colab, store your API key in the Secrets pane (key icon on the left panel) as `OPENAI_API_KEY`.
3. The notebook detects the Colab environment and loads your key securely using Colab's native `userdata` module.

---

## ❓ Sample Queries

The notebook evaluates the RAG pipeline using two sample queries based on the `state_of_the_union.txt` document:
1. **Query:** `"How is the united states supporting Ukraine economically and militarily?"`
2. **Query:** `"What action is the U.S. taking to address rising gas prices?"`

---

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for details.
