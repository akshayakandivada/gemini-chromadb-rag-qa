# 📄 Gemini + ChromaDB RAG Document Q&A

An end-to-end **Retrieval-Augmented Generation (RAG)** pipeline built with Python, the **Google GenAI SDK**, and **ChromaDB**. This project demonstrates how to index custom text documents and multi-page PDFs into a vector database, retrieve semantically relevant context, and generate grounded, hallucination-free answers using **Gemini (`gemini-3.5-flash-lite`)**.

---

## 🚀 Key Features

* **Semantic Vector Storage:** Uses **ChromaDB** collections to store and query document embeddings efficiently.
* **Custom Knowledge Base Q&A:** Indexes structured company policy snippets and retrieves top-matching passages (`n_results=2`) to answer multi-part user queries.
* **Interactive PDF Question Answering:** Supports uploading any `.pdf` file in Google Colab, extracting page-by-page text via **`pypdf`**, indexing pages into ChromaDB, and summarizing key insights.
* **Strict Grounding (Anti-Hallucination):** Prompts Gemini to answer **strictly** using the retrieved context and explicitly state *"I do not have that information"* when answers are absent.

---

## 🛠️ Tech Stack

* **Language:** Python 3
* **LLM & SDK:** Google Gemini API (`google-genai` SDK — `gemini-3.5-flash-lite`)
* **Vector Database:** ChromaDB (`chromadb`)
* **PDF Parsing:** PyPDF (`pypdf`)
* **Environment:** Google Colab

---

## ⚙️ Architecture & Workflow

1. **Document Ingestion:** Loads raw policy strings or extracts text per page from an uploaded PDF using `PdfReader`.
2. **Vector Indexing:** Upserts text chunks and unique IDs into local ChromaDB collections (`company_policies` and `uploaded_pdf`).
3. **Context Retrieval:** Queries the ChromaDB collection using semantic similarity to fetch the top `k` most relevant passages.
4. **Grounded Generation:** Injects the retrieved context into a constrained prompt template and generates a concise answer via `client.models.generate_content()`.

---

## 💻 How to Run

### Option 1: Run in Google Colab (Recommended)
1. Click the **"Open in Colab"** badge at the top of `rag_document_qa.ipynb`.
2. Open the **Secrets** tab (🔑 icon) in the left sidebar of Google Colab.
3. Add a new secret named `GEMINI_API_KEY` with your Google AI Studio API key and toggle **Notebook access** ON.
4. Run the cells sequentially (`Runtime` > `Run all`).

### Option 2: Run Locally
1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd gemini-chromadb-rag-qa
   ```
2. **Install dependencies:**
   ```bash
   pip install google-genai chromadb pypdf jupyter
   ```
3. **Set your API key and launch Jupyter:**
   ```bash
   export GEMINI_API_KEY="your_api_key_here"
   jupyter notebook rag_document_qa.ipynb
   ```
   *(Note: Replace `google.colab.userdata` and `files.upload()` with `os.environ["GEMINI_API_KEY"]` and a local file path when running outside Colab.)*

---

## 📊 Sample Output

**Query:**
> *"How many vacation days do employees get, and when can I work remotely?"*

**Retrieved Context:**
```text
Employees get 24 paid vacation days per year and 10 sick days.
Remote work is permitted on Mondays and Fridays with manager approval.
```

**Gemini Response:**
> *Employees get 24 paid vacation days per year. You can work remotely on Mondays and Fridays with manager approval.*

---

## 🔮 Future Improvements

* Add overlapping recursive text chunking for dense, multi-page documents.
* Build an interactive **Streamlit** web interface for drag-and-drop PDF chat.
* Persist ChromaDB storage to disk so embeddings remain reusable across sessions.

---

