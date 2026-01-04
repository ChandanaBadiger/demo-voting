# Demo Polls App

Run locally using the bundled virtualenv.

Activate the venv (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

Install deps (if needed):

```powershell
python -m pip install -r requirements.txt
```

Run (development):

```powershell
# set env vars (example)
$env:FLASK_DEBUG='0'
$env:SECRET_KEY='dev-secret'
python app.py
```

Run (production-like) with Waitress:

```powershell
.\venv\Scripts\waitress-serve --listen=127.0.0.1:5001 app:app
```

Notes:
- Keep `SECRET_KEY` secret in production (use real secrets manager or env vars).
- Do not enable `FLASK_DEBUG=1` in production.
