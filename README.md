# ConceptLab - Maharashtra SSC visual learning platform

Student app (web), email-OTP login, profile, plans and purchase, admin upload, per-user progress and an optional AI tutor, in one FastAPI service.

## Run
    python -m venv venv && venv\Scripts\Activate.ps1      (Mac/Linux: source venv/bin/activate)
    pip install -r requirements.txt
    $env:ADMIN_TOKEN="pick-a-secret"; $env:SECRET_KEY="a-long-random-string"
    uvicorn app.main:app --port 8000
Open http://localhost:8000 (student) and /admin.html (content). Demo content loads on first start (set SEED_DEMO=0 to skip).

## Settings (environment variables)
| Variable | Purpose |
|---|---|
| ADMIN_TOKEN, SECRET_KEY | Admin password and the key that signs login tokens. Always change both |
| SMTP_HOST, SMTP_PORT, SMTP_USER, SMTP_PASS, SMTP_FROM | Sends the OTP email. Without SMTP_HOST the app is in dev mode: the code is printed in the server window and shown on the login screen |
| RAZORPAY_KEY_ID, RAZORPAY_KEY_SECRET | Real payments. Without them purchase runs in demo mode (no money moves) |
| ANTHROPIC_API_KEY (+ TUTOR_MODEL) | Switches on the AI tutor |

## Before real students use it
Turn off dev mode (set SMTP), set Razorpay keys, serve over HTTPS, change the default prices in app/auth.py, add Razorpay webhooks, and get parental-consent/privacy wording reviewed.
