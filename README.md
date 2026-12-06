# Inclusive Reading Assistant

An AI-powered academic reading assistant designed to help university students understand complex English academic texts through three user-controlled features: **Simplify, Summarize, and Explain**.

The project focuses on improving text accessibility while preserving the user's control over AI-generated transformations.

## 1. Project Overview

Academic materials often contain complex vocabulary, long sentences, and difficult concepts. The Inclusive Reading Assistant aims to make these materials easier to understand without removing access to the original content.

### Core Features

- **Simplify:** Rewrites complex academic text using clearer and simpler language.
- **Summarize:** Produces a concise version of the provided text while preserving its main ideas.
- **Explain:** Provides an accessible explanation of difficult academic content.

### Design Principle: User Control and Agency

The project ladder is **Inform → Explain → Control → Feedback**.

- **Inform** opens with supported functions and input formats. The first tour uses a labelled static example.
- **Explain** identifies generated results as drafts and prompts readers to compare them with the source.
- **Control** requires an explicit action and a JSON Boolean `user_action: true`. Pasting, loading a file, highlighting and changing preferences make no Gemini request.
- **Feedback** keeps the original available and gives readers Show Original, Undo, Restore Original and an explicit Retry. The source is kept in the current session. A new session or reload clears it.

The existing source and preferences drawers keep settings out of the main reading flow. Their names, focus handling and Escape dismissal are available from the keyboard.

## 2. System Architecture

The current implementation includes a FastAPI backend connected to Google's Gemini model.

```text
                 User Request
                      |
                      v
              FastAPI Backend
                      |
                      v
             Request Validation
                      |
             +--------+--------+
             |        |        |
             v        v        v
          Simplify Summarize Explain
             |        |        |
             +--------+--------+
                      |
                      v
                Prompt Design
                      |
                      v
                Gemini API
                      |
                      v
             Generated Response
                      |
                      v
                API Response
```

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend development |
| FastAPI | REST API development |
| Google Gemini API | AI text generation |
| Google Gen AI SDK | Communication with Gemini |
| Pydantic | Request validation |
| Uvicorn | Local API server |
| Hugging Face Datasets | WikiLarge dataset access |
| Evaluate / SARI | Text simplification evaluation |

## 4. Backend and frontend structure

The current Milestone 4 implementation is in `Week 6,7/Backend` and `Week 6,7/Frontend`:

```text
Week 6,7/
├── Backend/
│   ├── main.py
│   ├── requirements.txt
│   └── .env.example
└── Frontend/
    ├── index.html
    ├── app.js
    └── styles.css
```

### Main Backend Components

- `main.py`: Defines the FastAPI application, API endpoints, request validation, and Gemini integration.
- `requirements.txt`: Contains the backend runtime dependencies.
- `Week 6,7/evaluation/`: Contains historical dataset preparation, evaluation scripts and results.

## 5. Getting Started

### Prerequisites

- Python 3.10 or later
- A Google Gemini API key for live AI responses
- Git

### Step 1: Clone the Repository

```bash
git clone https://github.com/Nesma-h/HCAI-Project.git
cd HCAI-Project
```

### Step 2: Navigate to the current Backend

```bash
cd "Week 6,7/Backend"
```

### Step 3: Create a Virtual Environment

```bash
python -m venv .venv
```

Activate it on macOS/Linux with `source .venv/bin/activate` or in Windows PowerShell with `.\.venv\Scripts\Activate.ps1`.

### Step 4: Install dependencies and run tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

For runtime only, install `requirements.txt`. The automated suite uses simulated model results and does not need a key.

### Step 5: Configure Gemini for live responses

Copy `.env.example` to `.env` in this backend directory. Set `GEMINI_API_KEY` in the ignored file or inject it as a private environment variable. `GEMINI_MODEL` defaults to `gemini-3.5-flash-lite` and accepts an override available to your Gemini account. Optional `GEMINI_TIMEOUT_SECONDS` and `ALLOWED_ORIGINS` are described in `.env.example`. Keep keys out of source files, the frontend, logs and screenshots.

Both services start without a key. A reading request that requires Gemini returns HTTP 503 with a visible error and Retry while the original remains available.

### Step 6: Run the Backend

```bash
python -m uvicorn main:app --host 127.0.0.1 --port 8000
```

The API will be available locally at:

`http://127.0.0.1:8000`

### Step 7: Open the frontend

In a second terminal at the repository root, start a static server from the frontend folder:

```bash
cd "Week 6,7/Frontend"
python -m http.server 5500 --bind 127.0.0.1
```

Then open `http://127.0.0.1:5500` in your browser. Keep the backend running in the first terminal.

For a live connectivity smoke check, use a terminal in `Week 6,7/Backend` and run `python scripts/live_smoke.py http://127.0.0.1:8000`. This checks the API response contract. Score the returned text against the checked-in Week 6–7 Test Set for meaning, qualifiers and factual accuracy.

### Team checkpoint evidence

- **Prototype and principle feature:** Nesma reported a working local Gemini integration. The screenshot below is historical team evidence. The Milestone 4 audit verified local startup and UI workflows with an explicitly simulated provider.
- **UI screenshot:** The screenshot below shows the reading workspace with the Preferences drawer open. It documents the interface only; it does not show a live AI/model response.
- **Live result screenshot:** The second screenshot below was uploaded by Nesma and shows the app with a simplified version of the sample text produced by the AI, next to the original text, with the control buttons (Show original, Undo, Restore original, Simpler, Closer to original, Shorter summary, Not what I wanted). A follow-up refinement request is shown still processing ("Processing Refined result with Gemini... Please wait"), so a finished refined result is not shown.

![Inclusive Reading Assistant UI with the Preferences drawer open](docs/Screenshot%202026-11-29%20195932.png)

![Inclusive Reading Assistant showing an AI-simplified result with user control buttons; a refinement request is still processing](docs/checkpoint_principle.png)

## 6. API Documentation and Endpoints

Interactive API documentation is available through Swagger UI:

`http://127.0.0.1:8000/docs`

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Backend health check |
| POST | `/simplify` | Simplifies the submitted text |
| POST | `/summarize` | Summarizes the submitted text |
| POST | `/explain` | Explains the submitted text |

### Example Request

The three POST endpoints accept a text input and a user action indicator.

```json
{
  "text": "Your academic text goes here.",
  "user_action": true
}
```

### Request Validation

The backend validates incoming requests:

- Empty or whitespace-only text is rejected.
- Text exceeding the configured 12,000-character limit is rejected.
- Requests with `user_action` set to `false` are rejected.
- AI generation failures are handled through API error responses. Errors are surfaced in the chat with a retry or academic support guidance.
- An Explain term must occur in the passage. With no term, the API explains the passage. For Week 6–7 cases TS-015 and TS-032, the prompt uses “random assignment” while the source describes it with different wording. The API rejects those exact requests. In the UI, select the phrase that appears in the source.
- For a source under 40 words, an equally long or longer generated summary is replaced by the original. The interface identifies this fallback.
- Input supports English passages and TXT/MD uploads. PDF, Word, images, OCR, translation and independent fact verification are outside the current scope. The chat has limited handling of direct unsupported or unsafe commands. Read generated output critically and compare it with the source.

## 7. Model Evaluation

The text simplification feature was evaluated using the **WikiLarge Test Split** dataset.

A pilot evaluation was conducted using 30 randomly selected examples.

| Evaluation Item | Result |
|---|---|
| Dataset | WikiLarge Test Split |
| Model | Gemini 3.5 Flash Lite |
| Evaluated Examples | 30 |
| SARI Score | **34.81** |

SARI is an evaluation metric commonly used for text simplification. It measures the quality of operations such as adding, deleting, and keeping words compared with reference simplifications.

**Evaluation Note:** This is an initial pilot evaluation, not a comprehensive assessment. Since WikiLarge mainly contains general Wikipedia text, further evaluation on academic passages and manual assessment of readability and meaning preservation are needed.

Evaluation scripts and generated results are available in `Week 6,7/evaluation/`.

## 8. Implementation Status

| Component | Status |
|---|---|
| FastAPI backend | Implemented |
| Simplify endpoint | Implemented and tested |
| Summarize endpoint | Implemented and tested |
| Explain endpoint | Implemented and tested |
| Request validation | Implemented and tested |
| Gemini integration | Implemented |
| WikiLarge pilot evaluation | Completed |
| Frontend interface | Implemented in `Week 6,7/Frontend` |
| Frontend-backend integration | Local HTTP connection, error handling and simulated-provider user control verified |
| Milestone 4 live model quality | Completed 06 Dec 2026: all 40 Week 6-7 cases run with a live Gemini key, 33 pass, 4 partial, 3 fail. The failures and partials are recorded as observed, with the five worst listed, in the Milestone 4 Test Results workbook |

## 9. What this project does not do

- It only works on English academic text. Translation into another language is refused on purpose.
- It takes pasted text or a `.txt` / `.md` file. PDF, Word, photo and OCR input are not supported.
- It does not check facts and cannot verify the original source. Every AI result is a draft and can be wrong; the original text stays on screen so it can be compared.
- The backend is stateless. It does not store, save or share the text that is pasted.
- There are no accounts, no saved history and no sharing between users. Reloading the page clears the session.
- One request per user action. No streaming, and nothing runs automatically.
- Explain works only on a term that already appears in the supplied text.
- Only three operations exist: Simplify, Summarize, Explain. There is no general chat and no document question answering.
- It needs a Google Gemini API key supplied by whoever runs it. Without a valid key the app returns a clear configuration error instead of a result.

## 10. Backend Demonstration

Watch the backend demonstration video, showcasing the API endpoints and their responses:

[Watch the Backend Demo on Google Drive](https://drive.google.com/drive/folders/1PrXm_n6Lh8fk0Nygxikit38mTvwqyHli?usp=sharing)

## 11. Repository

GitHub Repository:

https://github.com/Nesma-h/HCAI-Project

---

**Inclusive Reading Assistant**  
Human-AI Interaction Project  
Faculty of Computers and Artificial Intelligence – Benha University
