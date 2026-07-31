# Timestamp Microservice

A freeCodeCamp back-end challenge — a small Express API that converts dates between Unix timestamps and UTC strings.

## Stack
- Node.js + Express
- No database required

## How to run
The workflow `Start application` runs `PORT=5000 node index.js` and serves the app on port 5000.

## API endpoints

| Endpoint | Description |
|---|---|
| `GET /api/:date` | Date string (e.g. `2015-12-25`) or Unix ms (e.g. `1451001600000`) |
| `GET /api/` | Empty param → current date/time |

### Response format
```json
{ "unix": 1451001600000, "utc": "Fri, 25 Dec 2015 00:00:00 GMT" }
```

Invalid dates return:
```json
{ "error": "Invalid Date" }
```

## User preferences
