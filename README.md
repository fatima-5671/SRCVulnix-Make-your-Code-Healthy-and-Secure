# SRCVulnix: Make Your Code Healthy and Secure

An intelligent, closed-loop Python source code vulnerability detection, localization, remediation, and verification system.

---

## Overview

**SRCVulnix** bridges the gap between noisy Static Application Security Testing (SAST) alerts and unverified AI-generated patches. By uniting deep learning code analysis, Abstract Syntax Tree (AST) parsing, risk scoring, LLM-guided remediation, and automated patch validation into a single pipeline, SRCVulnix helps developers and security analysts find, prioritize, and safely fix vulnerabilities in Python code.

---

## Key Features

* **Vulnerability Detection & Multi-Class CWE Classification:** Uses a fine-tuned **GraphCodeBERT** Transformer to classify Python snippets as `Safe` or `Vulnerable` (with confidence scores) and categorize weaknesses across seven target CWE classes (`CWE-20`, `CWE-22`, `CWE-79`, `CWE-89`, `CWE-94`, `CWE-613`, and `CWE-918`).
* **AST-Based Line-Level Localization:** Parses source code via Python's built-in `ast` module (with a regex fallback for malformed snippets) to pinpoint exact vulnerable line ranges and risky function calls/sinks.
* **CVSS Severity & Transformer-Based MRA Prioritization:** Evaluates exploitability and impact through **CVSS** severity scoring alongside a Transformer-based **MRA (Matters Requiring Attention)** classifier to highlight high-priority findings.
* **AI-Powered Remediation & Follow-Up Q&A:** Integrates the **Gemini Flash-Lite API** to generate structured root-cause explanations, actionable remediation guidance, candidate replacement code, and interactive security Q&A.
* **Four-Stage Closed-Loop Patch Verification:** Automatically checks candidate patches before acceptance using:
1. **AST Syntax Validation** (verifies valid Python syntax)
2. **GraphCodeBERT Re-Detection** (confirms the vulnerability is no longer flagged)
3. **Bandit Static Security Scan** (checks for residual or newly introduced security flaws)
4. **Functional Assertion Testing** (executes user-supplied test assertions in an isolated temporary sandbox with a 5-second timeout)





---

## Target CWE Coverage

| CWE ID | Vulnerability Category |
| --- | --- |
| **CWE-20** | Improper Input Validation |
| **CWE-22** | Path Traversal |
| **CWE-79** | Cross-Site Scripting (XSS) |
| **CWE-89** | SQL Injection |
| **CWE-94** | Improper Control of Generation of Code (Code Injection) |
| **CWE-613** | Insufficient Session Expiration |
| **CWE-918** | Server-Side Request Forgery (SSRF)

 |

---

## System Workflow

```
Python Code Input (Paste / .py Upload)
                 │
                 ▼
  ┌──────────────────────────────┐
  │  GraphCodeBERT Detection &   │
  │    7-Class CWE Prediction    │
  └──────────────┬───────────────┘
                 │
                 ▼
  ┌──────────────────────────────┐
  │   Python AST Localization    │
  │  (Line Ranges & Risky Sinks) │
  └──────────────┬───────────────┘
                 │
                 ▼
  ┌──────────────────────────────┐
  │  CVSS Severity Assessment &  │
  │ Transformer MRA Prioritization │
  └──────────────┬───────────────┘
                 │
                 ▼
  ┌──────────────────────────────┐
  │  Gemini Flash-Lite Patch &   │
  │    Root-Cause Explanation    │
  └──────────────┬───────────────┘
                 │
                 ▼
  ┌──────────────────────────────┐
  │   4-Stage Patch Verifier:    │
  │  AST • ML • Bandit • Tests   │
  └──────────────────────────────┘

```

---

## Dataset

* **Size & Balance:** 1,622 Python source code samples (811 vulnerable, 811 safe), binary-balanced within each of the seven CWE categories.


* **Leakage Prevention:** Deduplicated by normalized code SHA-256 hash and partitioned using `StratifiedGroupKFold` to prevent duplicate-snippet leakage across train/test splits.



---

## Tech Stack

* **Machine Learning & NLP:** PyTorch, Hugging Face Transformers (`microsoft/graphcodebert-base`), Scikit-Learn
* **Static Analysis & Security:** Python `ast`, Bandit
* **Generative AI:** Google Gemini API (`Gemini Flash-Lite`)
* **Backend & Deployment:** FastAPI, Uvicorn, Google Colab (T4 GPU), `ngrok`
* **Frontend:** HTML, CSS, Bootstrap



---

## API Endpoints

| Method | Endpoint | Description |
| --- | --- | --- |
| `GET` | `/health` | Verifies service status and model readiness. |
| `POST` | `/analyze` | Runs vulnerability detection, CWE classification, AST localization, CVSS/MRA scoring, and optional remediation generation. |
| `POST` | `/verify` | Executes the four-stage verification pipeline (AST, GraphCodeBERT re-scan, Bandit, functional assertions) on a candidate fix. |
| `POST` | `/chat` | Handles follow-up security and remediation queries via Gemini Flash-Lite.

 |

---

## Getting Started

### Prerequisites

* Python 3.10+
* Google Gemini API key
* `ngrok` authentication token (for Colab deployment)



### Environment Variables

Configure your API credentials securely via environment variables or Colab Secrets (never hard-code keys in source files):

```bash
export GEMINI_API_KEY="your_gemini_api_key"
export NGROK_AUTHTOKEN="your_ngrok_authtoken"

```



### Running the Backend

```bash
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8000

```

---

## Team & Supervision

* **Group ID:** F26DS005 — Department of Applied Computing & Technologies, Faculty of IT & CS, University of Central Punjab (Lahore).


* **Fatima (`L1F23BSDS0040`):** Scrum Master & Lead Developer — Dataset preparation, GraphCodeBERT detection/classification, AST localization, and backend integration.


* **Maryam (`L1F23BSDS0039`):** Co-Developer & Research Contributor — Transformer-based MRA classification, CVSS severity assessment, Gemini remediation workflow, frontend UI, and patch verification/testing.


* **Dr. Rabbia Alamdar:** Product Owner & FYP Supervisor.
