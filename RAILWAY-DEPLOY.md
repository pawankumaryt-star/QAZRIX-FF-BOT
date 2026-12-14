# Railway deployment

This project includes `railway.json` and a `Procfile`. Railway supplies `PORT` automatically.

## Deploy

1. Extract this ZIP and upload the CONTENTS (not the enclosing ZIP folder) to the root of a GitHub repository.
2. In Railway, create a project using **Deploy from GitHub Repo** and select that repository.
3. In the Railway service, open **Variables** and add:
   - `ADMIN_PASSWORD` = `pawanbro123` (or another private password you choose)
   - `DATA_DIR` = `/data` (recommended when using a persistent volume)
4. In **Volumes**, create a volume and set its mount path to `/data` if persistent storage is required.
5. Save variables and redeploy. Check deployment logs for startup errors.

## Admin password security

`ADMIN_PASSWORD` is required at startup. The app has no hardcoded fallback password and intentionally fails to start if the variable is missing or empty. Keep the value only in Railway Variables; never commit a real `.env` file to GitHub.

## Persistent storage

The app stores application data under `DATA_DIR`. A Railway Volume mounted at `/data` is needed to preserve data across redeploys/restarts when `DATA_DIR=/data`. The ZIP cannot create a Volume inside your Railway account automatically.

## First-visit Telegram community gate

The website can show a first-visit prompt linking to https://t.me/QAZRIXFF. This prompt does not verify Telegram membership.
