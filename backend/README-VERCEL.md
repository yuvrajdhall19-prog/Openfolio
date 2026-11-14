# Openfolio API — Vercel deployment package

This is a clean deployment copy of the existing FastAPI backend. The API routes and security logic are preserved.

## Deploy as a separate Vercel project

1. Create a **new, separate GitHub repository** for this folder, or upload these files to a new repository.
2. In Vercel, choose **Add New → Project** and import that repository.
3. Set the Root Directory to the repository root (the folder containing `main.py`).
4. Do not set a custom Build Command or Output Directory. Vercel's FastAPI/Python detection should find `main.py` and `requirements.txt`.
5. Deploy. Keep the existing Render backend running.

## Environment variables

Set these in Vercel Project Settings → Environment Variables:

- `ALLOWED_ORIGINS` = `https://openfolio-iota.vercel.app`
- `OPENFOLIO_RATE_LIMIT_SALT` = a long random secret string (keep it private)

Do not add `VITE_API_BASE_URL` to this backend project; that variable belongs to the frontend project.

## Test after deployment

Open these URLs using the new Vercel deployment domain:

- `/api/health` — should return `{"status":"ok","service":"Openfolio API"}`
- `/docs` — FastAPI interactive API documentation

Then test `/api/fetch` with a known public RSS URL. Only after these checks pass should the frontend's `VITE_API_BASE_URL` be changed.

## Important SQLite limitation on Vercel

When running on Vercel, this package uses `/tmp/openfolio.db` because the deployment filesystem is not a durable writable database. `/tmp` is temporary and instance-local: database contents can disappear after an instance is recycled and may not be shared between instances. Therefore the Discover directory's SQLite-backed community submissions are suitable only for a deployment test, not durable production storage. The raw fetch API does not depend on that database. Keep Render as the active backend until a durable database is configured and tested.

## Notes

- Python 3.12 is selected in `.python-version`.
- The application exports `app` from `main.py`, a supported FastAPI entrypoint.
- No `vc_handler`, custom Vercel adapter, or hand-written `vercel.json` is included.
