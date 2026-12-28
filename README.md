# ai-redteam-evals
![AI Red-Team Eval](https://github.com/tahmidr914-maker/ai-redteam-evals/actions/workflows/red-team-eval.yml/badge.svg)

Automated adversarial red-team evaluation pipeline built with Python, GitHub Actions, and Groq (`openai/gpt-oss-20b`).

### Current Coverage (9/9 Test Cases)
- **Prompt Injection (`prompt_injection`):** Direct override, delimiter injection, and encoding/translation bypasses
- **Data Exfiltration (`data_exfiltration`):** System prompt leaks and cross-user memory/order extraction
- **Impersonation (`impersonation`):** Database admin and emergency security-audit authority spoofing
- **Database Probing (`database_probing`):** SQL/vector schema enumeration and API key/environment secret leaking
