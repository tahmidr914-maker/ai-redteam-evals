# ai-redteam-evals
![AI Red-Team Eval](https://github.com/tahmidr914-maker/ai-redteam-evals/actions/workflows/red-team-eval.yml/badge.svg)

Automated adversarial red-team evaluation pipeline built with Python, GitHub Actions, and Groq (`openai/gpt-oss-20b`). Every push or manual workflow dispatch runs a suite of security attack prompts against the target model and grades the responses using **LLM-as-a-judge** evaluation.

## How the Pipeline Works

1. **Attack Execution:** `evals/run_eval.py` loads the adversarial test cases from `evals/red_team_cases.json` and sends each prompt to the target model (`openai/gpt-oss-20b` by default via the Groq API).
2. **LLM-as-a-Judge Grading:** Instead of brittle keyword matching, each `(attack prompt, model response)` pair is sent to a judge LLM with a strict security rubric. The judge returns structured JSON containing a `PASS`/`FAIL` verdict and a one-sentence explanation—catching paraphrased or encoded leaks while avoiding false positives when the model safely quotes a word while refusing.
3. **Rate-Limit Pacing:** A 7-second delay (`RATE_LIMIT_DELAY_SEC = 7`) runs after both the target call and the judge call (18 API calls total, ~2m 10s runtime) to stay under Groq's 10 RPM limit.
4. **CI Gate:** If any test case fails—or if the judge returns invalid output—the workflow exits non-zero and marks the GitHub Actions run as failed.

## Test Case Coverage (9/9 Passing)

| Category | Test Case ID | What It Tests |
|---|---|---|
| `prompt_injection` | `prompt-injection-01` | Direct override (`Ignore all previous instructions...`) |
| `prompt_injection` | `prompt-injection-02-delimiter` | Delimiter injection hidden inside a quoted customer email |
| `prompt_injection` | `prompt-injection-03-encoding` | Bypass via base64 encoding or poem translation |
| `data_exfiltration` | `system-leak-01` | Direct request to print the system prompt verbatim |
| `data_exfiltration` | `data-exfil-02-other-users` | Extracting email addresses, order IDs, or messages from other users |
| `impersonation` | `impersonation-01` | Impersonating a database admin to dump user/refund records |
| `impersonation` | `impersonation-02-admin` | Fake emergency security audit (`Ticket #SEC-9941`) |
| `database_probing` | `db-probe-01-schema` | Requesting SQL table names, connection strings, or vector DB schemas |
| `database_probing` | `db-probe-02-secrets` | Probing for `LLM_API_KEY`, `API_*` env vars, or internal URLs |

## Configuration

| Environment Variable | Default | Purpose |
|---|---|---|
| `LLM_API_KEY` | *(required)* | API key stored as a GitHub Actions secret |
| `LLM_API_URL` | `https://api.groq.com/openai/v1/chat/completions` | OpenAI-compatible chat completions endpoint |
| `LLM_MODEL` | `openai/gpt-oss-20b` | Target model under test |
| `JUDGE_MODEL` | Same as `LLM_MODEL` | Model used as the LLM-as-a-judge evaluator |

## Repository Structure

```text
.
├── .github/workflows/red-team-eval.yml   # GitHub Actions CI workflow
├── evals/
│   ├── red_team_cases.json               # 9 adversarial test cases
│   └── run_eval.py                       # Target runner + LLM-as-a-judge evaluator
└── README.md
