# MediMind – AI Medication Assistant (SDG 3: Good Health and Well-Being)

An AI-powered web app that helps people remember their medicines, tracks adherence, predicts which doses they are likely to miss, and answers medication questions through a chat assistant.

> Educational prototype. It does not give medical advice.

## Features
- Medicine schedule with dose and times
- Reminders (browser notifications and in-page alerts)
- One-tap "Mark taken" tracking
- Adherence insights: 7-day score, streak, adherence by time of day
- Predictive risk: recency-weighted miss rate per time slot flags high-risk doses
- Chat assistant: next dose, missed doses, adherence, tips, common interaction warnings
- Demo data button for quick testing

## Run it
No installation needed. Download the repo and open `index.html` in any modern browser.

## Tech stack
HTML, CSS, JavaScript (no dependencies), browser LocalStorage, Notifications API, rule-based NLP intent matching, and a statistical risk-prediction model.

## Future scope
Hugging Face / OpenAI LLM integration, mobile app, caregiver alerts, prescription OCR, multilingual support (Hindi, Marathi), and a drug-interaction database API.

Author: Subodh Tayade
