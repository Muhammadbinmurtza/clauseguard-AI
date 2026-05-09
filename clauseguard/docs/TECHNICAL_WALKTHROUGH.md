# ClauseGuard — Technical Walkthrough

## How I Built an AI Contract Risk Analyzer with Qwen on AMD

### 1. Project Concept

ClauseGuard analyzes legal contracts and flags risky clauses. Instead of reading through 20 pages of legalese, you upload a PDF or DOCX and get a structured risk report with plain English explanations, safer alternatives, and negotiation scripts.

The core idea: chain multiple specialized AI agents together, each handling one part of the analysis, rather than asking a single model to do everything at once.

---

### 2. Architecture Decisions

**Why a 5 Agent Pipeline**

Early experiments with a single prompt (extract clauses AND classify AND score risks) produced inconsistent results. The model would skip steps or produce shallow analysis. Splitting into 5 dedicated agents gave each one a narrow, focused task:

```
Extractor → Classifier → Risk Scorer → Translator → Reporter
```

Each agent receives the output of the previous one. If any agent fails, the pipeline degrades gracefully rather than crashing entirely.

**Why Streamlit**

FastAPI + React would have given more control but Streamlit let me build the full UI in hours instead of days. Session state handles data sharing between pages naturally. The dark theme customization with custom CSS gave it a polished look without frontend overhead.

**Why Qwen 2.5 1.5B on AMD**

DeepSeek API was the original backend but switching to a self hosted open source model was the goal. Qwen 2.5 1.5B is small enough to run with low latency but capable enough for structured legal analysis when given focused prompts. AMD MI300X with vLLM provided the OpenAI compatible API layer, so the same Python SDK worked without changes.

---

### 3. Data Models

Everything flows through Pydantic models. This enforced type safety across all 5 agents and made parsing reliable:

```python
class ClauseType(str, Enum):
    NDA = "NDA"
    IP_ASSIGNMENT = "IP_ASSIGNMENT"
    NON_COMPETE = "NON_COMPETE"
    # ... 12 types total

class Clause(BaseModel):
    id: int
    raw_text: str
    plain_english: Optional[str]
    clause_type: ClauseType
    section_heading: Optional[str]
    position: int

class RiskFinding(BaseModel):
    clause_id: int
    severity: Severity  # CRITICAL, HIGH, MEDIUM, LOW, INFO
    risk_title: str
    risk_reason: str
    recommended_action: str
    safer_clause_version: str
    negotiation_message: str
    impact_scenarios: list[str]
```

The `FinalReport` model ties everything together with summary statistics, a machine readable markdown report, and a CSV export.

---

### 4. File Parsing Layer

Three file types needed support: PDF, DOCX, TXT.

For PDF I used PyMuPDF as primary with pdfplumber as fallback. Some scanned PDFs have no extractable text (PyMuPDF returns empty), so pdfplumber catches those edge cases. For DOCX, python docx extracts paragraphs while preserving order. TXT files use chardet for automatic encoding detection (UTF 8, Latin 1, Windows 1252).

```python
def extract_text(file_bytes: bytes, filename: str) -> str:
    ext = _get_extension(filename)
    reader = READER_MAP[ext]  # .pdf -> read_pdf, .docx -> read_docx, .txt -> read_txt
    return reader(file_bytes)
```

Files over 10MB are rejected before processing.

---

### 5. Model Service Layer

The key insight: instead of each agent creating its own API client, a single shared service handles all communication with the model.

```python
# services/model_service.py
_async_client: AsyncOpenAI | None = None

def get_client() -> AsyncOpenAI:
    global _async_client
    if _async_client is None:
        _async_client = AsyncOpenAI(api_key="EMPTY", base_url=BASE_URL)
    return _async_client

async def call_model(system_prompt, user_prompt, agent_name, max_retries=1):
    for attempt in range(max_retries + 1):
        try:
            response = await asyncio.wait_for(
                client.chat.completions.create(
                    model=MODEL_NAME,
                    messages=[
                        {"role": "system", "content": system_prompt},
                        {"role": "user", "content": user_prompt},
                    ],
                    temperature=0.0,
                    max_tokens=4096,
                ),
                timeout=120,
            )
            content = response.choices[0].message.content
            json.loads(clean_json_response(content))  # validate JSON
            return content
        except json.JSONDecodeError:
            user_prompt += "\nIMPORTANT: Output ONLY raw JSON."
        except asyncio.TimeoutError:
            return None
    return None
```

Temperature 0.0 ensures deterministic outputs. Each agent gets one retry on JSON parse failure with a stronger prompt appended. Timeouts prevent hanging if the model endpoint is slow.

This eliminated about 150 lines of duplicated retry, timeout, and JSON cleaning code across 6 files.

---

### 6. Prompt Engineering

The hardest part was getting a 1.5B parameter model to produce consistent structured JSON. Key techniques that worked:

**Explicit schemas with examples.** Every prompt includes a concrete JSON schema and at least one input/output pair. The model follows patterns better than abstract instructions.

**Short focused prompts.** Long system prompts confuse smaller models. I cut each prompt to under 30 lines. If a rule could be demonstrated by example, I removed the text description.

**Severity rubrics.** Instead of asking the model to judge risk, I gave it a decision tree:

```
CRITICAL → IP covers personal work, unlimited liability, no termination
HIGH     → Non-compete >1yr, auto-renewal no opt-out, one-sided indemnification
MEDIUM   → Standard non-compete ≤1yr, net-60 payment, out-of-state law
LOW      → Standard governing law, standard confidentiality
INFO     → Definitions, severability, entire agreement
```

This mechanical approach produced more consistent results than asking for abstract risk assessment.

**Negotiation generation.** For CRITICAL and HIGH clauses, the Translator agent also generates a safer clause rewrite plus a ready to send negotiation email. The email follows a template: opening concern, specific suggestion, fairness rationale, closing.

---

### 7. Pipeline Orchestration

The orchestrator runs all 5 agents in sequence with error isolation. Each agent call is wrapped in `asyncio.wait_for` with a configurable timeout:

```python
async def _step_extract(file_content, filename):
    try:
        result = await asyncio.wait_for(
            run_extractor(file_content, filename),
            timeout=120,
        )
        return result
    except asyncio.TimeoutError:
        return ClauseList()  # empty, pipeline continues
    except Exception:
        return ClauseList()
```

If the Extractor fails, the pipeline still produces a report (marked as partial). If the Risk Scorer fails, a fallback assigns MEDIUM severity to all clauses with a "Needs Human Review" label so the user can still see the clauses instead of getting a misleading "no issues found" message.

A live event callback system emits status updates (running, completed, failed) for each agent. The UI renders these as a real time pipeline status panel.

---

### 8. Frontend Design

Streamlit's native components handle most of the UI. The dark theme is set in `.streamlit/config.toml`:

```toml
[theme]
base="dark"
primaryColor="#667eea"
backgroundColor="#0e1117"
```

Custom CSS handles the polish: gradient buttons, animated agent status indicators, severity color coding, responsive expanders. Each severity level has a consistent color scheme used everywhere (badges, borders, backgrounds, chart bars).

The multi page structure splits the single screen into focused views:

| Page | Purpose |
| Home | Upload, analysis trigger, risk score dashboard |
| Clauses | Individual clause cards with filters |
| Negotiation | Side by side current vs safer, email templates |
| Chat | AI assistant with contract context |
| Downloads | Markdown, CSV, safer contract exports |

Session state is initialized once in `_init_session_state()` with defaults for report, error, analyzing status, agent statuses, chat history, and cache keys. All pages read from the same state, so navigating between pages preserves all data.

---

### 9. Error Handling Strategy

The biggest problem with the first version: when the model API was unreachable, the pipeline silently produced an empty report and showed "No issues found" with a green checkmark. Completely misleading.

The fix had three parts:

**Pre flight connectivity check.** Before analysis starts, a 10 second call to `client.models.list()` tests the endpoint. If unreachable, the user sees a specific error: "Connection refused" or "Cannot resolve host" with instructions.

**Zero clause detection.** If the pipeline produces a FinalReport with 0 clauses, the UI shows a red error banner identifying which agent failed, instead of the empty report.

**Fallback scoring.** When the Risk Scorer agent fails, a fallback function builds ScoredClause objects with MEDIUM severity and "Needs Human Review" labels. Users still see their clauses with a clear warning that automated scoring was incomplete.

---

### 10. Testing

13 tests cover the critical paths:

**Extractor tests** verify JSON parsing handles both dict and list response formats, strips markdown fences, validates minimum clause counts, and processes real sample contracts.

**Risk scorer tests** verify severity assignment logic (IP assignment should be CRITICAL, governing law should be LOW), ensure every clause gets a non empty risk reason, and confirm all 5 severity levels are parseable.

**Pipeline tests** mock the model service to verify the full 5 agent chain produces valid FinalReport objects, detects at least one CRITICAL or HIGH finding in known risky contracts, generates non empty markdown, and handles extractor failure gracefully.

All mocks use `unittest.mock.patch` on the agent module's `call_model` import paths. Each test builds realistic JSON responses matching what the model would return.

---

### 11. Key Files

```
clauseguard/
  app.py                   # Main page: upload + overview
  ui.py                    # All rendering functions and constants
  pages/                   # Streamlit multi-page files
  agents/
    orchestrator.py        # Pipeline controller
    extractor.py            # Agent 1: clause segmentation
    classifier.py           # Agent 2: type labeling
    risk_scorer.py          # Agent 3: severity assessment
    translator.py           # Agent 4: plain English + negotiation
    reporter.py            # Agent 5: markdown report
    copilot.py             # Chat assistant
  services/
    model_service.py       # Shared Qwen/vLLM client
  config/
    settings.py            # API config, timeouts
    prompts.py             # All 5 agent system prompts
  models/
    clause.py, findings.py, report.py  # Pydantic schemas
  tools/
    file_tools.py          # PDF/DOCX/TXT extraction
    clause_tools.py        # Regex clause splitting
    report_tools.py        # Formatting helpers
  tests/                   # 13 pytest tests
```

---

### 12. What I Would Do Differently

**Better prompt iteration tooling.** I wrote prompts by hand and tested by running the full pipeline. A side by side comparison tool that shows the same contract analyzed with different prompts would have saved hours.

**Streaming responses.** Currently the pipeline blocks until each agent completes. Streaming token by token would give users real time visibility into what the model is thinking, and the 5 agent panel would feel more alive.

**Caching layer.** The same clause analyzed twice produces the same result. A clause hash to response cache would eliminate redundant API calls when users reupload similar contracts.

**PDF table support.** Multi column layouts and tables in PDFs get garbled during text extraction. A layout preserving parser would handle employment contracts and SaaS agreements with tabular fee schedules better.

**Model fallback chain.** Currently the app uses one model endpoint. A chain that tries Qwen first, falls back to DeepSeek API, and finally uses local regex based extraction would make the demo work reliably on any deployment platform.
