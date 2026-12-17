# AI MCQ Generator & Evaluator (LangChain + OpenAI + Streamlit)

An end-to-end **Multiple-Choice Question (MCQ) Generator & Quality Evaluator** built with **LangChain (`SequentialChain`)**, **OpenAI**, **PyPDF2**, and **Streamlit**.

Upload any `.pdf` or `.txt` study material, choose the question count, subject, and difficulty tone, and the two-stage LLM pipeline generates structured JSON quizzes, evaluates their cognitive complexity and grammar, and tracks OpenAI token usage and cost.

---

## Pipeline Architecture

```mermaid
flowchart LR
    U[User Uploads PDF / TXT + Settings] --> ST[Streamlit App - StreamlitApp.py]
    ST --> PARSE[Document Parser - utils.py<br/>PyPDF2 / UTF-8 Reader]
    PARSE --> C1[Chain 1: quiz_chain<br/>Generate Structured JSON MCQs]
    C1 --> C2[Chain 2: review_chain<br/>Complexity & Grammar Review]
    C2 --> CB[get_openai_callback<br/>Token & Cost Tracking]
    CB --> TBL[Structured DataFrame Table & Review UI]
    TBL --> U
```

---

## Key Features

- **Two-Stage LangChain `SequentialChain`**:
  1. **Quiz Generation (`quiz_chain`)**: Generates `N` non-repeating multiple-choice questions strictly conforming to the `Response.json` schema.
  2. **Automated Quiz Evaluation (`review_chain`)**: Critiques question difficulty, tone alignment, and clarity for the target subject audience.
- **PDF & Plain-Text Ingestion**: Extracts text from uploaded `.pdf` (`PyPDF2.PdfReader`) and `.txt` documents directly inside the Streamlit form.
- **Token & Cost Observability**: Wraps generation with LangChain's `get_openai_callback()` to log prompt tokens, completion tokens, total tokens, and estimated USD cost.
- **Structured Tabular Export**: Parses JSON model output via `get_table_data()` into a clean `pandas.DataFrame` showing each question, formatted choices, and the correct answer.
- **Timestamped File Logging**: Modular logger (`src/mcqgenerator/logger.py`) records runtime execution logs.

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **LLM Orchestration** | LangChain (`LLMChain`, `SequentialChain`, `PromptTemplate`, `get_openai_callback`) |
| **Model Provider** | OpenAI (`ChatOpenAI`) |
| **Frontend & Data** | Streamlit, `pandas`, `PyPDF2`, `python-dotenv` |

---

## Project Structure

```text
MCQGenerator/
├── StreamlitApp.py                # Streamlit web UI & file upload form
├── Response.json                  # Target JSON output schema for generated MCQs
├── src/
│   └── mcqgenerator/
│       ├── MCQgenerator.py        # Two-stage SequentialChain (quiz + review)
│       ├── utils.py               # PDF/TXT reader & JSON-to-table parser
│       └── logger.py              # Timestamped file logging configuration
├── expermint/
│   └── mcq.ipynb                  # Prototyping notebook & sample dataset
├── data.txt                       # Sample input text for testing
├── requirements.txt               # Python package dependencies
├── setup.py                       # Local editable package configuration
├── .env.example                   # Safe environment variable template
└── README.md
```

---

## Quickstart

### 1. Clone the Repository

```bash
git clone https://github.com/ZiadAdelKhalifa/MCQGenerator.git
cd MCQGenerator
```

### 2. Install Dependencies

```bash
python -m venv .venv
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
# macOS / Linux
# source .venv/bin/activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and add your OpenAI API key:

```dotenv
OPENAI_API_KEY=your_openai_api_key_here
```

### 4. Launch the Application

```bash
streamlit run StreamlitApp.py
```

Open `http://localhost:8501`, upload a `.pdf` or `.txt` file (such as `data.txt`), specify the number of MCQs, subject, and difficulty tone, and click **Create MCQs**.
