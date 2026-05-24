# Reguard AI

Autonomous AI Compliance Intelligence for Banks — a hackathon-ready prototype for Canara Bank SuRaksha 2.0.

## Overview

Reguard AI simulates an enterprise banking compliance platform that:

- accepts KYC uploads
- extracts identity data via OCR
- performs AI compliance analysis
- assigns risk scores and flags suspicious accounts
- generates downloadable compliance reports
- provides explainable AI reasoning and assistant chat
- displays everything in a futuristic fintech dashboard

## Architecture

```mermaid
flowchart TD
  U[User Interface] -->|Upload KYC| B[FastAPI Backend]
  B -->|OCR| O[OCR Engine (Tesseract)]
  B -->|AI Analysis| A[AI Compliance Agent]
  B -->|Reports| R[PDF Generator]
  B -->|Store| D[Data Store (MongoDB / JSON fallback)]
  U -->|Chat Query| B
  B -->|Alert Events| U
```

## Folders

- `frontend/` — React + Tailwind UI
- `backend/` — FastAPI API, OCR, AI agent, report generator

## Quick Start

### Backend

1. Create a Python environment:
   ```bash
   python -m venv .venv
   .venv\Scripts\activate
   pip install -r backend/requirements.txt
   ```
2. Create `.env` in `backend/` with:
   ```ini
   OPENAI_API_KEY=your_openai_api_key
   MONGODB_URI=mongodb://localhost:27017
   JWT_SECRET=supersecretkey
   ```
3. Run backend:
   ```bash
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

### Frontend

1. Install dependencies:
   ```bash
   cd frontend
   npm install
   ```
2. Run frontend:
   ```bash
   npm run dev
   ```

## Deployment Notes

- Frontend: Vercel
- Backend: Render / any FastAPI host
- Store secrets via environment variables

## System Workflow

```mermaid
flowchart LR
  Upload[Document Upload] --> OCR[OCR Extraction]
  OCR --> AI[AI Compliance Analysis]
  AI --> Score[Risk Scoring]
  Score --> Report[Report Generation]
  Report --> Alerts[Dashboard Alerts]
  Alerts --> Officer[Notify Compliance Officer]
```

## Sample Test Data

- `backend/sample_data.json` includes a simulated KYC record, extracted fields, and AI risk assessment output.

## Features

- Dark cyber banking UI with neon gradients
- Role-based login for `Compliance Officer` and `Admin`
- KYC document upload and preview
- OCR extraction of PAN, Aadhaar, DOB, address, phone
- AI analysis with risk scoring and explainability
- Report export to PDF
- AI assistant chatbot for compliance questions
- Simulated autonomous workflow
