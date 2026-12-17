# Bank Invoice Auditing & Human-in-the-loop Fraud Triage App

Flask and Python web application for scanning invoice images, checking line-item and total math deterministically, evaluating fraud rules, and assisting auditors with AI triage before human sign-off.

## Features
- Structured invoice data extraction with fallback handling for incomplete or degraded scans
- Deterministic math and fraud-rule checks using `Decimal` precision
- Bounded AI triage assistant that drafts recommended status, risk level, escalation reason, and auditor notes for human approval
- Shift tracking, audit decision logging, and timestamped JSON exports
- Web UI for queue filtering, line-item inspection, and email draft generation

## Tech Stack
- Python, Flask
- MySQL
- Pydantic, Google GenAI SDK
- HTML, CSS, JavaScript

## Quick Start
1. Install dependencies:
   `pip install flask mysql-connector-python pydantic google-genai`
2. Set environment variables for your database connection and `GEMINI_API_KEY`.
3. Create your MySQL tables (including an audit triage log table).
4. Start the app (`python <your_entry_file>.py`) and open `http://127.0.0.1:number`.

## Notes
- Final audit status and escalations remain human-approved.

