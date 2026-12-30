# User Activity Tracker

A dashboard for watching API activity live. A Flask server reads request logs from MongoDB, and a React page shows them as numbers, charts and a live stream.

## Features

- Today's unique users, API calls, logins and error rate
- Charts for activity by hour, busiest endpoints and errors by status code
- A live log stream over Socket.IO, checked for new entries every second
- Log search by user and date range
- API paths shown as readable actions, such as "Logged In"

## Requirements

- Python 3 and Node.js 20.19 or newer
- A MongoDB collection that your application already writes request logs to. This project only reads logs.

Each log document should have these fields:

```
timestamp (date), path, method, ip, blueprint, org_id, user_id,
api_status: { code (string), message }
```

## Setup

1. In `dashboard.py`, fill in the settings that are blank or placeholders. The server does not start until you do:
   - `MONGO_URL`, `MONGO_DB` and `MONGO_COLLECTION`
   - the users collection name, in `users_collection = db[""]`
   - the login path in `filter_log`, and the one in `get_dashboard_stats`
   - the organization ID in `get_users_for_org`
2. Start the server, on http://localhost:5000:

   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Windows: .venv\Scripts\activate
   pip install flask flask-cors flask-socketio pymongo
   python dashboard.py
   ```

3. Start the front end, on http://localhost:5173, in a second terminal:

   ```bash
   npm install
   npm run dev
   ```

The readable action names are in `src/utils/logTranslator.js`. Change them to match your own API paths.

## API

| Method | Path | What it does |
|---|---|---|
| GET | `/logs` | Logs, filtered by `user_id`, `start_date`, `end_date`, `limit` (default 50) and `order` |
| GET | `/report/dashboard_stats` | The numbers and chart data |
| GET | `/users` | Active users of the organization |

For live logs, connect to the `/logs` Socket.IO namespace and send `subscribe` with `{"type": "latest"}`.

## Security

The API has no login, and the server listens on all network interfaces in debug mode. Run it only on a trusted network, and keep your real database password out of git.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.
