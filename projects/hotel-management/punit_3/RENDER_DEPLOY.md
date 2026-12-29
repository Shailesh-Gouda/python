# Deploy to Render (Flask + Gunicorn)

## Files already added
- `render.yaml` (Render Blueprint)
- `requirements.txt` (Python deps)
- `wsgi.py` (Gunicorn entrypoint)

## Steps
1. Push this repo to GitHub.
2. On Render: **New** → **Blueprint** → select your repo.
3. Render creates a web service using `render.yaml`.

## Notes
- The app uses SQLite (`punit 2/database.db` by default). On Render free instances, filesystem data can be lost on redeploy/restart.
- If you want the database to persist, create a **Persistent Disk** in Render and set an env var:
  - `DB_PATH=/var/data/database.db`
  - Then mount the disk at `/var/data`.
- Change default owner credentials in Render env vars:
  - `OWNER_LOGIN_ID`
  - `OWNER_LOGIN_PASSWORD`
