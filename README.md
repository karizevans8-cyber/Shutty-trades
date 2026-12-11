# Shutty Trades — multi-user demo platform

This is a **demo-only educational trading simulator**. It uses simulated market prices and virtual balances. It does not accept deposits, withdrawals, crypto transfers, or real-money orders. It is not a broker or investment service.

## Run locally (Windows)

1. Install Python 3.10 or newer.
2. Extract this ZIP.
3. Open Command Prompt or PowerShell in the `shutty_trades_full` folder.
4. Run:

   ```powershell
   py -m venv .venv
   .venv\Scripts\activate
   pip install -r requirements.txt
   python app.py
   ```

5. Open `http://127.0.0.1:5000` in Chrome.

## Create an administrator account

Set these environment variables **before** starting the app. Use a strong unique password.

PowerShell:
```powershell
$env:SHUTTY_ADMIN_USER="your_admin_username"
$env:SHUTTY_ADMIN_PASSWORD="a-long-unique-password"
$env:SHUTTY_SECRET_KEY="a-long-random-secret"
python app.py
```

The admin account is created on first database initialization. Visit `/admin` after logging in.

## Important before any public deployment

This package is a development starter, not production-certified software. Before public hosting, a developer should configure HTTPS, a strong secret key, secure production hosting, backups, monitoring, rate limiting, email verification, password reset, privacy/terms pages, security testing and database migration/backup procedures. Do not use the built-in Flask development server as the public production server.

The quote engine is intentionally simulated. It is not live exchange data. All accounts receive separate virtual wallets. There is no real-money functionality in this code.
