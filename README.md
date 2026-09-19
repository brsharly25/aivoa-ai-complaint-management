# aivoa-ai-complaint-management
AI-powered customer complaint management system for pharmaceutical manufacturing using React, Redux, FastAPI, LangGraph, and Groq.
# AIVOA AI-Powered Customer Complaint Management System

AI-powered Customer Complaint Management System for pharmaceutical API/FDF manufacturing.

The system supports natural-language complaint intake, AI-based structured extraction, complaint updates, document extraction, AI-assisted risk assessment, and complaint persistence.

## Tech Stack

- Frontend: React + Redux Toolkit
- Backend: Python + FastAPI
- AI Agent Framework: LangGraph
- LLM: Groq
- Database: SQLAlchemy with SQLite for the local demo
- Font: Google Inter

## AI Model

The original assignment specified Groq `gemma2-9b-it`.

That model has since been decommissioned by Groq. Therefore, the working implementation uses:

`openai/gpt-oss-20b`

## Features

- Natural-language customer complaint intake
- AI extraction of complaint fields
- Complaint correction and updates using natural language
- Complaint document extraction
- AI-assisted severity, priority and risk assessment
- Recommended QA actions
- Complaint saving
- React + Redux frontend
- FastAPI backend
- LangGraph workflow

## Demo Workflow

### 1. Create Complaint

Example:

Apollo Pharmacy reported discolored amoxicillin capsules 500 mg. Batch number BMX24601, affected quantity 32 capsules. Manufacturing date 2026-04-10 and expiry date 2028-03-31.

The AI extracts the complaint information and generates a risk assessment.

### 2. Update Complaint

Example:

Sorry, the batch number is BMX24602 and the affected quantity is 48 capsules.

The system preserves the existing complaint information while updating the specified fields.

### 3. Upload Complaint Document

Upload:

`sample_data/metformin_customer_complaint.txt`

The system extracts structured complaint information from the document and performs AI-assisted risk assessment.

### 4. Save Complaint

The completed complaint and risk assessment can be saved using the **Save Complaint** button.

## Project Structure

```text
backend/
├── app/
│   ├── agents.py
│   ├── database.py
│   ├── main.py
│   ├── models.py
│   ├── parser.py
│   └── __init__.py
└── requirements.txt

frontend/
├── src/
│   ├── main.jsx
│   └── style.css
├── index.html
└── package.json

sample_data/
└── metformin_customer_complaint.txt
