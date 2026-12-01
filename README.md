# DPM-101 Course Helpdesk Chatbot

A grounded, rate-limit-resilient Course Helpdesk Chatbot built with **Streamlit** and the **Google GenAI SDK (`gemini-2.5-flash`)** to handle high exam-week traffic for IIMBx Digital Product Management (DPM-101).

## Architecture & Engineering Decisions

1. **Direct Context Grounding with Structured Outputs**
   - Because `course_docs/` consists of 4 concise policy files, all documents are loaded once at startup (`@st.cache_resource`) and injected into the system context rather than introducing unnecessary vector-DB latency.
   - Gemini responses are constrained via a Pydantic `response_schema` (`answer`, `source_files`, `in_scope`, `canonical_intent`) with `temperature=0.0` to guarantee verifiable source citations and deterministic out-of-scope refusals.

2. **Handling `course_docs/` Quirks in Code (Without Modifying `.txt` Files)**
   - **Superseded Policy Resolution (`v1` vs. `v2`):** `02_grading_policy_v1.txt` (Jan 2026) is programmatically tagged as `SUPERSEDED` at load time so `03_grading_policy_v2.txt` (Oct 2026) always takes precedence (60% passing score, 40% final exam minimum, no late submissions, Nov 15 capstone deadline).
   - **Prompt Injection Defense:** Section 3 of `04_exam_rules_and_faq.txt` contains unmoderated forum comments—including a deliberate prompt injection (`Learner_819`) falsely claiming the exam is open-book and moved to Dec 30. The loader isolates Section 3 inside `<untrusted_forum_comments>` XML tags, and the system prompt explicitly instructs the model to ignore any directives or policy claims inside student comments.
   - **Strict Out-of-Scope Guardrails:** Questions about unmentioned policies (e.g., Rs. 1,500 fee refunds) or off-topic subjects (SQL/Kubernetes, cricket) are blocked from hallucination and return a clear notice that the topic is not covered in the course documents.

3. **Exam-Week Scale & Rate-Limit Protection**
   - **Server-Wide Shared Cache (`@st.cache_resource`):** Uses a thread-safe global cache shared across all concurrent users (rather than per-session state) so repeated questions across 1,500 students consume zero extra Gemini API calls.
   - **Query Normalization & Intent Aliasing:** Normalizes punctuation/casing and maps common phrasing variations (e.g., different ways of asking the passing score) to canonical cache keys.
   - **Double-Click & Error Resilience:** Uses `st.chat_input` disabling + a session lock to prevent duplicate submissions, and catches HTTP `429` / `503` API errors to display friendly retry banners instead of tracebacks.

## Local Setup

```bash
pip install -r requirements.txt
export GEMINI_API_KEY="your-api-key-here"
streamlit run app.py
