# AI Resume Screener + Smart Job Matcher (n8n workflows)

**One line:** a public portfolio repo with two AI hiring prototypes built with n8n, Python and LLM APIs:
1. **AI Resume Screener:** an emailed PDF resume (Gmail) is scored by an LLM against a rubric, and the result becomes a Google Sheets row.
2. **Smart Job Matcher:** one resume is matched against all 15 open jobs. An embeddings shortlist picks candidates, then an LLM scores the top 3.

- **Code:** `~/n8n`. GitHub (public): https://github.com/arnav2293-afk/ai-resume-screener
- **Live demo page:** https://arnav2293-afk.github.io/ai-resume-screener/
- **Who it's for:** Arnav's portfolio and job applications, with no client. All resumes and jobs are made up and use `example.com` emails.
- **Status:** done. Both prototypes were tested end to end in n8n Cloud (Nov 23-24, 2026), and CI passes. This prototype grew into **PlaceFlow**; its brief is the untracked `PLACEFLOW_PROMPT.md` in this folder.

## Tech stack
- **Python 3.11:** anthropic, google-genai, pypdf, python-dotenv, reportlab. Dev tools: pytest and ruff.
- **Matcher:** sentence-transformers (all-MiniLM-L6-v2, CPU torch), streamlit, pandas.
- **n8n Cloud nodes:** Gmail Trigger, Extract from File, HTTP Request, Code (JS), Google Sheets.
- **Models:** Gemini `gemini-3.5-flash-lite` (free tier, the default) or Claude Haiku. Embeddings: Gemini `gemini-embedding-001`.
- **Showcase:** a static HTML page on GitHub Pages. CI runs on GitHub Actions (ruff and pytest; Node 22 runs the Code-node JS in tests).

## Where things are
```
n8n/              resume_screener_workflow.json (Gemini), resume_screener_workflow_claude.json,
                  smart_job_matcher_workflow.json   (no credentials inside)
prompts/          screening_prompt.md (rubric), matching_prompt.md, job_description.md
scripts/          test_scoring.py (--provider claude), generate_sample_resumes.py
matcher/          smart_job_matcher.py (CLI), app.py (Streamlit), jobs.json (15 jobs), results.csv
sample_resumes/   10 made-up PDFs (3 strong / 4 medium / 3 weak)
sheet_templates/  CSV header rows for the Google Sheets
showcase/         template.html, build_showcase.py -> index.html
tests/            test_parsing.py, test_workflows.py, test_repo.py
docs/screenshots/ 8 PNGs from real runs
```

## Commands
```bash
cp .env.example .env    # GEMINI_API_KEY, ANTHROPIC_API_KEY
python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt
python scripts/test_scoring.py [--provider claude]
pip install -r matcher/requirements.txt
streamlit run matcher/app.py                      # http://localhost:8501
python matcher/smart_job_matcher.py [--no-ai] [--pool JOB-09]
pip install -r requirements-dev.txt && ruff check . && pytest   # no keys needed
python showcase/build_showcase.py
```
To use the workflows in n8n Cloud, import them with "Import from File". Then set up credentials named `Gmail account`, `Gemini API Key` (Header Auth `x-goog-api-key`), `Anthropic API Key` (Header Auth `x-api-key`) and `Google Sheets account`, and replace `PASTE_YOUR_GOOGLE_SHEET_ID_HERE` with the sheet ID.

## Design decisions
- **Screening rubric (out of 100):** skills 40, projects/experience 30, tools 15, education 10, clarity 5. Shortlist at 70+, Maybe at 45-69, Reject below 45. The Code node recalculates the recommendation from the score.
- **Matcher cut-offs:** Shortlist 75+, Maybe 50-74. These are applied in code, never by the AI.
- **No candidate is ever lost:** every failure becomes a `NEEDS MANUAL REVIEW` row with a reason.
- **Reliability:** the HTTP node has a 60 s timeout and 3 retries. The Code node strips code fences, retries the JSON parse and clamps scores to 0-100.
- **Google Sheets:** "Append or Update Row" is keyed on the lowercased email. Cells use the RAW format so `+91` phone numbers aren't read as formulas.
- **Provider switch:** changing between Gemini and Claude only touches the HTTP Request node.
- **Commits:** Conventional commits (`feat:`, `fix:`, `docs:`, `chore:`, `test:`).

## Results and known limits
- **Screener scores:** strong resumes got 95/90/88 and weak ones 10/5/5. All 4 medium resumes got exactly 42, so the middle band is not separated.
- **Matcher:** 7 of 10 candidates had a better-fitting job. It used 80% fewer AI calls (30 instead of 150), about Rs 0.02 per resume.
- **Limits:**
  - Only the first attachment is read.
  - Scanned PDFs are not handled (no OCR).
  - Job embeddings are recomputed for every resume.
  - There is no BM25 keyword search.
  - The test set is small.
