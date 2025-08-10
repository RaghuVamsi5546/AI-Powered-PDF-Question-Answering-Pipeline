# AI-Powered PDF Question Answering Pipeline

This repository demonstrates a **complete pipeline to search, retrieve, and answer questions from PDF documents using FAISS, BM25, HuggingFace Transformers, and Large Language Models**. It is designed for scalable, accurate, and context-aware question answering over document collections.

***

## **Features**

- **Load & Split Documents:** Ingest PDFs and split their content into manageable, overlapping chunks for effective processing.
- **Embeddings:** Generate semantic embeddings for each chunk using modern HuggingFace models (`all-MiniLM-L6-v2`).
- **FAISS Vector Store:** Quickly index and search chunk embeddings using three FAISS index types (Flat, HNSW, IVF) for flexible speed/accuracy tradeoffs.
- **BM25 Reranking:** Improve search precision with classical keyword-based reranking.
- **LLM Answering:** Use Groq-hosted LLMs (like Llama or Mixtral) to synthesize final answers from top-ranked context.
- **Output to DOCX:** Save answers to Word documents for easy sharing and review.

***

## **Setup**

### **Environment**

Install the required libraries:
```bash
pip install langchain pymupdf langchain_text_splitters langchain_huggingface langchain_community faiss-cpu rank_bm25 langchain_groq python-docx python-dotenv numpy
```

> **Note:** For GPU acceleration, you may use `faiss-gpu` instead of `faiss-cpu` if available.

### **API Keys**

- Set your GROQ API key in a `.env` file:
  ```
  GROQ_API_KEY=your_groq_api_key_here
  ```

***

## **Usage**

1. **Place your PDF(s) in the project directory.**
2. **Edit the list of PDF files to analyze:**
    ```python
    pdf_files = ["your_file.pdf"]
    ```
3. **Run the script:**  
   Execute the main script to process documents, search, and answer questions.
4. **Find your answer in `llm_answer.docx`.**

***

## **Pipeline Structure**

1. **Document Loading & Chunking**
   - Loads all page texts, splits into overlapping chunks (default: 500 chars, 100 overlap).

2. **Embedding**
   - Converts each chunk into a dense vector using `all-MiniLM-L6-v2`.

3. **FAISS Indexing**
   - Builds three FAISS indexes:
      - **Flat (exact, slower)**
      - **HNSW (approximate, fast for big data)**
      - **IVF (clustered, fast after training)**
   - Adds chunk embeddings to indexes.

4. **Retrieval**
   - Embeds the query and retrieves top-k chunks from each index.
   - Records retrieval time for each approach.

5. **Accuracy Evaluation**
   - Measures simple keyword overlap (Jaccard) between query and results for quick validation.

6. **BM25 Reranking**
   - Applies BM25 scoring to refine and prioritize the most textually relevant chunks.

7. **LLM Answer Synthesis**
   - Prepares a prompt with context and question.
   - Calls the Groq LLM API to generate a natural, context-based answer.

8. **Answer Export**
   - Writes the LLM answer to a DOCX file for user convenience.

***

## **Customization**

- **Model Choice**: Change the embedding or LLM model as needed.
- **PDF Files:** Add multiple PDFs to the `pdf_files` list.
- **Chunk Size/Overlap:** Tweak chunking granularity in the splitter settings.
- **FAISS Parameters:** Adjust `nlist`, HNSW `M`, and other settings for speed/accuracy tuning.
- **Prompting:** Customize the prompt template for different answer styles.

***

## **Example Question**

> **Input:**  
> - PDF: `"llama2.pdf"`
> - Query: `"What is Red Teaming?"`

> **Output:**  
> - Answer is generated using retrieved, reranked context and saved in `llm_answer.docx`.

***

## **Acknowledgements**

- [FAISS](https://github.com/facebookresearch/faiss)
- [HuggingFace Transformers](https://huggingface.co/)
- [LangChain](https://python.langchain.com/)
- [Groq LLM API](https://console.groq.com/)
- [BM25 from rank_bm25](https://github.com/dorianbrown/rank_bm25)

***

**Build hybrid semantic search and RAG applications efficiently—combine the best of vector search, IR, and LLMs!**