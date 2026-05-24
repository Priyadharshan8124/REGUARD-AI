# Deploying Reguard AI (Render backend + Vercel frontend)

This document explains the recommended quick deployment flow:

1) Backend (Render)

- Ensure `backend/requirements.txt` exists (we added one). You can update with `pip freeze > backend/requirements.txt` from a clean venv.
- Ensure your backend uses environment variables (MONGODB_URI, SECRET_KEY, OPENAI_API_KEY, S3 credentials).
- Add a health endpoint at `/api/health` if you want Render to use the provided `healthCheckPath`.
- Push your repo to GitHub.
- In Render, create a new Web Service and connect your GitHub repo. Set the root to `backend`.
- Build command: `pip install -r backend/requirements.txt`
- Start command: `gunicorn -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:$PORT`
- Configure environment variables in the Render dashboard (do NOT commit secrets to the repo).

Optional: Use `render.yaml` (provided) in repo root for deployments via Render CLI.

2) Frontend (Vercel)

- Ensure `frontend/package.json` has a `build` script (Vite projects usually do).
- In Vercel, create a new Project and import the same GitHub repo. Set the build directory to `frontend`.
- Set Build Command: `npm run build` and Output Directory: `frontend/dist` (or use `vercel.json` provided which assumes root `frontend` deployment).
- Set an Environment Variable: `VITE_API_URL=https://<your-backend-url>/api`

3) Storage and OCR

- For production uploads, use S3 (or equivalent) and set S3 env vars; update backend to store uploads to S3.
- Ensure Tesseract is available on the host. Using Docker to package Tesseract is recommended for Render/custom images.

4) Testing

- After both services deploy, open the frontend URL and log in using seeded credentials (or create an account).
- Test file upload and AI analysis.

5) Useful Commands

Frontend (local build):
```bash
cd frontend
npm install
npm run build
```

Backend (local prod test with Gunicorn):
```bash
cd backend
python -m pip install -r requirements.txt
gunicorn -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000
```

If you'd like, I can:
- Create a Dockerfile for the backend (with Tesseract) and test-build it locally.
- Update the backend to use S3 for file uploads and add instructions for Render-specific addons.
