# Portfolio site

A static portfolio page (`public/`) served by a small Express server
(`server.js`). The server exists for two things a static host cannot do:

- **Visit log.** The page posts its public IP to `/update-ip`; the server
  appends a row to a Google Sheet through the Apps Script web app in
  `apps-script/Code.gs`. The shared token never reaches the browser.
- **Visitor count.** `/get-count` returns the sheet's row count, cached for
  30 seconds, for the page's WATCHERS readout.

A visit arriving through `/home` (`/?source=home`) also sends a notification
email over SMTP.

## Running locally

```bash
npm ci
npm start              # http://localhost:8080, reads .env if present
```

Without the Sheets variables the page still serves; logging and the count are
disabled and the server says so at startup.

| Variable | Purpose |
|---|---|
| `PORT` | Listen port, default 8080 |
| `SHEETS_WEBAPP_URL` | The Apps Script web app's `/exec` URL |
| `SHEETS_TOKEN` | Shared secret; must equal the script's `TRAFFIC_TOKEN` property |
| `SMTP_HOST`, `SMTP_PORT`, `SMTP_SECURE` | Outgoing mail server |
| `EMAIL_USER`, `EMAIL_PASS` | SMTP login (for Gmail, an app password) |
| `EMAIL_RECIPIENT` | Where visit notifications go |

## Apps Script

`apps-script/Code.gs` is a copy of the script bound to the traffic sheet; its
header comment has the setup steps. It reads two script properties,
`SPREADSHEET_ID` and `TRAFFIC_TOKEN`, so neither lives in this repo.

## Deployment

Production runs the `Dockerfile` image on a self-hosted machine under Docker
Compose, published through a Cloudflare Tunnel: the `cloudflared` container
forwards the domain to this service on the compose network, so no inbound
port is open. Environment variables come from an `env_file` on that machine.

```bash
docker compose build <service> && docker compose up -d --no-deps <service>
```
