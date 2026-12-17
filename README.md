# app_config

Connection settings template for a small local tool. The tool reads `server.json` from this folder.

Credentials are not stored in this repository.

## Use

```bash
cp server.json.example server.json
```

Then fill in your own values:

```json
{
  "host": "https://example.com",
  "username": "YOUR_USERNAME",
  "password": "YOUR_PASSWORD"
}
```

`server.json` is ignored by git; keep it that way.
