# Komga Comics Hub (komga-sso)

TOS 7 Deb application (iframe / `.sock`): a TOS-authenticated gateway, access-audit portal and
webhook event bridge for Komga.

## Integration points

- **TOS authentication**: platform `Cookie` + `X-Csrf-Token` headers required (HTTP 401 otherwise).
- **Upstream health probe**: `GET /api/actuator/health` probes the configured upstream Komga
  `/actuator/health` endpoint (default `http://127.0.0.1:25600`).
- **Webhook bridge**: `POST /v2/proxy/komga-sso/api/webhook` normalizes Komga event payloads
  (`type`/`action` or `event` strings; `library`/`book`/`series`/`readlist`/`collection`/`user`/`data` blocks):
  - scans: `scan-started`/`scan-completed` (low), `scan-event` (medium), `scan-failed` (high)
  - books: `book-added`/`book-updated` (low), `book-deleted`/`book-event` (medium), `book-error` (high)
  - series: `series-added`/`series-updated` (low), `series-deleted`/`series-event` (medium), `series-error` (high)
  - readlists / collections: `*-created`/`*-updated` (low), `*-deleted` (medium)
  - read progress / users / auth: `read-progress` (low), `user-*`, `login-failed` (high), `login-success` (low), `config-*`, `error`
- **Audit**: `GET /api/audit` records access and normalized webhook events (JSONL, 2 MB rotation).

## Build / test

```bash
python3 gateway-kit/generate.py --app=komga-sso --name="Komga Comics Hub" \
  --adapter=komga --upstream=http://127.0.0.1:25600 \
  --repo=https://github.com/yv-meng/komga-sso --version=1.0.0
python3 test_deb_local.py komga-sso <work_dir>
```

## Runtime permissions

| Permission / path | Purpose |
|---|---|
| Unix socket `/var/api/komga-sso.sock` | TOS platform proxy |
| `/usr/local/komga-sso/data`, `logs` | config + audit logs |
| system user/group `komga-sso` (created by postinst) | isolated runtime |
| Shared Folder: None | no shared folders used |
