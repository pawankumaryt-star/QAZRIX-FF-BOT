# QAZRIX FF

QAZRIX FF web application. The website logo is included in `assets/guild-emblem.png` and is referenced by the home, login, dashboard, and admin templates.

## Required admin password environment variable

The application reads the admin password from the `ADMIN_PASSWORD` environment variable at startup. There is no fallback or hardcoded password. If the variable is missing or empty, startup fails intentionally.

Set this variable in your hosting provider's private Environment Variables / Variables settings:

- **Key:** `ADMIN_PASSWORD`
- **Value:** your chosen admin password (for this deployment, set it to `pawanbro123`)

Do not commit a real `.env` file or put the password in public source code. After changing the variable, redeploy or restart the service.

## Render

1. Open your Render Web Service.
2. Go to **Environment**.
3. Add `ADMIN_PASSWORD` with value `pawanbro123`.
4. Save changes and trigger a deploy/redeploy.

## Railway

1. Open your Railway project and select the service.
2. Open **Variables**.
3. Add `ADMIN_PASSWORD` with value `pawanbro123`.
4. Save and redeploy.
5. If the app uses persistent data, attach a Railway Volume mounted at `/data` and set `DATA_DIR=/data`.

Railway supplies `PORT` automatically.

## Start command

`python app.py`

Keep the admin password private and share it only with trusted administrators.
