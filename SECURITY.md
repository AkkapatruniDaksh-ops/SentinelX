# Security policy

SentinelX is a research platform. If you find a vulnerability, please open a private security advisory on GitHub (Security → Report a vulnerability) rather than a public issue. Include reproduction steps and the affected version. Expect an acknowledgement within a few days.

## Hardening checklist for any real deployment

- Set `SX_ENV=production` and `SX_AUTH_REQUIRED=1`; keep `SX_ALLOW_DEV_LOGIN=0` and `SX_ALLOW_SIGNUP=0`.
- Create the first administrator immediately after deploying (before exposing the port), and back up `data/sentinelx.db`.
- Configure Google OAuth and restrict access with `SX_ALLOWED_DOMAINS` / `SX_ALLOWED_EMAILS`.
- Set `SX_AGENT_TOKEN`, `SX_DATA_KEY` and `SX_AGENT_UPDATE_SECRET` to long random values.
- Terminate TLS in front of the API (reverse proxy); the container binds to `127.0.0.1` by default.
- Keep response in dry-run unless you are in an isolated lab.
- Never commit `.env` or the `data/` directory (both are git-ignored).
