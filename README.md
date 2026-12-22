# Wayback: RFID Bus Attendance Logger

A small **Flask + SQLite** server that receives RFID scans from a bus-mounted reader and shows today's boardings on a live dashboard with a map. It is the data-collection backend behind the [wayback-bus](https://github.com/mrinnovator503/wayback-bus) management portal.

```text
RFID reader (HTTP client) --POST /scan--> Flask server --> SQLite (student_logs.db)
                                              |
                             /logs/today (JSON) <--- static/dashboard.html (Leaflet map + table, refreshes every 5 s)
```

## Features

- `POST /scan` stores `name`, `admissionNo`, `scanType`, optional `latitude` / `longitude`, with a server-side timestamp
- `GET /logs/today` returns today's scans as JSON
- `GET /` (or `/dashboard`) serves a live table plus an OpenStreetMap / Leaflet map
- Any device that can send JSON over HTTP works as the reader (an ESP32 with an MFRC522 module, for example)

## Run locally

```bash
pip install -r requirements.txt
python server.py            # http://localhost:3000
```

Send a test scan:

```bash
curl -X POST http://localhost:3000/scan \
  -H "Content-Type: application/json" \
  -d '{"name":"Demo User","admissionNo":"DEMO001","scanType":"boarding","latitude":9.7,"longitude":76.6}'
```

Then open `http://localhost:3000` to see it appear.

## API

| Method | Path | Body / response |
| --- | --- | --- |
| POST | `/scan` | JSON: `name`, `admissionNo`, `scanType` (required); `latitude`, `longitude` (optional) |
| GET | `/logs/today` | JSON array of today's scans |
| GET | `/`, `/dashboard` | Dashboard page |

## Notes

- The database (`student_logs.db`) is created on first run and is git-ignored. No real student data is stored in this repository.
- `server.py` runs Flask's debug server; put it behind gunicorn and add authentication before any real deployment, because the endpoints are currently open.

## License

MIT. See [LICENSE](LICENSE).
