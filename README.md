# Market Crash

A multiplayer simulated stock-market game with rooms, price rounds, trading and chat. It uses simulated game balances.

**Tech stack:** Python, Flask, SQLite, HTML/CSS and JavaScript.

## Run locally

```sh
python3 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
export SECRET_KEY="$(python3 -c 'import secrets; print(secrets.token_hex(32))')"
python app.py
```

Open `http://127.0.0.1:8086`. The app creates its SQLite database on startup. `DATABASE_URL` is a SQLite file path here, not a PostgreSQL URL. The legacy `/opt/extra1_1tb/database/market_crash` directory takes precedence when it exists and is writable. Keep runtime databases private and backed up.

For Docker, set a private `SECRET_KEY` in your environment and run `docker compose up --build`. Missing or empty signing keys now stop both direct and Docker startup. Replace the former public signing-key default on existing deployments; this invalidates sessions signed with the old key.

## Status

TODO: Owner to confirm active / finished / archived. Proposed repository name: `market-crash-game`. No rename or archive has been performed.

## Reuse

TODO: Confirm whether this game is intended for reuse and choose a license.
