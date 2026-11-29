# PDF RAG Chatbot

A Streamlit chatbot that answers questions using uploaded PDFs. This standalone repository contains the original chatbot from LLM_Learning and its PDF-grounded evaluation results.

## Architecture

PDFs are loaded with PyPDFDirectoryLoader, split into 1,000-character chunks with no overlap, and embedded with OpenAI text-embedding-3-large. An in-memory vector store supplies context to a LangChain agent using Groq openai/gpt-oss-20b. The system prompt requires retrieval before answering and abstention when evidence is missing.

## Run locally

Use Python 3.10 or later. The evaluation used Python 3.14; Streamlit UI compatibility was not tested.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Set OPENAI_API_KEY and GROQ_API_KEY in .env.
streamlit run app/rag_pdf_chatbot.py
```

Run from the repository root so the included doc_files directory is found. Upload the PDFs from tests/pdfs in the Streamlit interface. API calls use your OpenAI and Groq accounts and may incur charges. Uploaded documents and .env are ignored by Git.

## Evaluation: November 29, 2026

32 questions covered all four PDFs (44 pages): 24 document questions, four synthesis questions, and four unsupported-answer checks.

| Result | Count |
|---|---:|
| Fully correct | 26 (81.3%) |
| Partially correct | 4 |
| Incorrect | 1 |
| Execution failure | 1 |

All four unsupported-answer checks passed. The score includes successful abstentions and is from one hand-selected benchmark, not a guarantee for arbitrary questions.

- [Full HTML report](evaluation/results/evaluation_report.html): download and open in a browser to view the formatted report.
- [Question-level CSV](evaluation/results/results.csv)
- [Benchmark questions and expected answers](evaluation/results/benchmark.json)
- [Graded answers and retrieval traces](evaluation/results/graded_results.json)
- [Run metadata](evaluation/results/run_metadata.json)
- [Evaluation dependency versions](evaluation/results/evaluation_requirements.txt): records the test environment, not a complete app lockfile.

The evaluation executed the original process_document function without launching the Streamlit UI, indexed all PDFs together, and used a fresh conversation per question. Only transport failures were retried, with request timeouts and rate-limit backoff in the evaluation harness. Answers were graded by the reviewing assistant against PDF-derived expected answers; partial grades include material omissions and unsupported additions.

## Observed limitations

- Listing all five startup tips caused repeated retrieval and eventually an HTTP 413 error: 8,926 tokens exceeded the Groq account allowance of 8,000.
- One answer said "I do not know" even though the four requested asset categories appeared in retrieved context.
- Four answers had missing details or unsupported additions.
- The retrieval tool returns text without document/page citations.
- The Streamlit upload flow and multi-turn behavior were not evaluated. Uploaded files accumulate in doc_files; clear them before testing a different document collection.

The app source is unchanged from the evaluated version. Machine-specific paths and account identifiers were sanitized only in the copied evaluation artifacts. The evaluation measures fidelity to the supplied PDFs, not independent verification of their financial claims. The test PDFs retain their original copyright notices.
