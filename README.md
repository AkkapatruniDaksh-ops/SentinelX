<h1 align="center">SENTINEL<span>X</span></h1>
<p align="center"><b>Open-source XDR / SOC platform: endpoint telemetry, rule + behavioural detection, MITRE ATT&CK mapping, incident response and digital forensics in one console.</b></p>

<p align="center">
  <img src="docs/screenshots/overview.png" alt="SentinelX command center" width="100%">
</p>

## What it is

SentinelX is a full-stack security monitoring platform built from scratch in Python (FastAPI) and React. A lightweight **agent** collects endpoint telemetry, a **backend** normalises it and runs a detection pipeline, and an analyst **console** turns the results into alerts, incidents, investigations and reports.

| | |
|---|---|
| **Detection** | 23 versioned rules (`SX-R001`–`SX-R023`), each mapped to a MITRE ATT&CK technique, plus behavioural baselining / anomaly scoring |
| **Telemetry** | 13 agent collectors: process, network, DNS, file integrity, registry, PowerShell script blocks, Windows Event Log, Sysmon, posture, tamper, app execution |
| **Response** | Playbooks with preflight checks. Dry-run by default; real actions need lab mode **and** dry-run off **and** explicit confirmation |
| **Investigation** | Incident cases, attack timeline, process tree, threat hunting, IOC store, malware static analysis, forensic case export |
| **Accounts** | E-mail + password login (scrypt) on a SQLite user database, first-run admin setup, RBAC (viewer / analyst / admin), brute-force lockout, server-side revocable sessions, admin user management, optional Google OAuth |
| **Platform** | CSRF protection, AES-256-GCM sealing of data at rest, signed agent updates, encrypted offline agent buffer, backups |
| **Quality** | 172 automated tests including a kill-chain regression suite and an account-security suite; CI on Linux and Windows |

~20k lines of Python, ~6k lines of React/JSX, 140 API routes.

## Screenshots

| First-run setup | Sign in |
|---|---|
| ![setup](docs/screenshots/setup-filled.png) | ![login](docs/screenshots/login.png) |
| **User management (admin)** | **My account** |
| ![users](docs/screenshots/users.png) | ![account](docs/screenshots/account.png) |
| **Live alerts** | **ATT&CK coverage** |
|---|---|
| ![alerts](docs/screenshots/alerts.png) | ![mitre](docs/screenshots/mitre.png) |
| **Incidents** | **SOC dashboard** |
| ![incidents](docs/screenshots/incidents.png) | ![soc](docs/screenshots/soc.png) |

## Quick start (2 minutes, no Windows needed)

```bash
git clone <your-repo-url> sentinelx && cd sentinelx
python -m venv .venv && source .venv/bin/activate     # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env
python run.py                                          # http://127.0.0.1:8000
```

Open the console. On first run you will see **Initialize console**: create the administrator account (e-mail + password). After that, sign in normally; admins add analysts and viewers from **Govern → Users**.

Then, in a second terminal, replay a realistic intrusion so the dashboard comes alive:

```bash
python scripts/attack_simulator.py            # full kill chain: phishing → credential theft → C2 → ransomware
python scripts/attack_simulator.py --list     # individual scenarios
```

The simulator sends telemetry through the same ingest API the real agent uses. Nothing is executed on your machine.

### Run the real agent (Windows)

```powershell
$env:SX_API_URL = "http://127.0.0.1:8000/api/events"
python -m agent.main
```

### Docker

```bash
cp .env.example .env
docker compose up --build            # add --profile postgres for PostgreSQL storage
```

## Architecture

```mermaid
flowchart LR
  subgraph Endpoint
    A[Agent collectors] --> B[(Encrypted offline buffer)]
  end
  B -->|X-Agent-Token over HTTP(S)| C[Ingest API]
  C --> D[Normalise + enrich]
  D --> E[Detection engine<br/>23 rules]
  D --> F[Behavioural / AI scoring]
  E --> G[Alert manager<br/>dedup · tuning]
  F --> G
  G --> H[Correlation → Incidents]
  H --> I[Response engine<br/>dry-run by default]
  G --> J[(Store: JSONL / PostgreSQL<br/>AES-GCM sealed)]
  J --> K[React console · polled live feed]
```

See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) for module-level detail and design decisions.

## Accounts and database

| | |
|---|---|
| **Database** | `data/sentinelx.db` (SQLite, WAL mode, versioned migrations). Tables: `users`, `sessions`, `login_attempts`, `schema_migrations`. Zero config; telemetry can still use PostgreSQL (`SX_DATABASE_URL`). |
| **Passwords** | scrypt (N=2^15, r=8, p=1), per-user random salt, constant-time compare; 12+ chars, common-password and e-mail-name checks. |
| **Sessions** | Signed HttpOnly cookie **plus** a server-side session row: logout, password change, role change and "disable user" take effect immediately. |
| **Brute force** | Per (e-mail, IP) lockout after 5 failures, plus a per-IP cap, so an attacker cannot easily lock a victim out from elsewhere. Unknown e-mails cost the same CPU as real ones (no user enumeration by timing). |
| **Roles** | `viewer` read-only, `analyst` triage and dry-run response, `admin` user and policy management. The last active admin can never be removed. |
| **Recovery** | `python scripts/manage_users.py list / create / reset-password / set-role / disable / unlock / backup` works without the server. |

```bash
python scripts/manage_users.py backup backups/users.db   # consistent online backup of the user DB
```

## Testing

```bash
python -m unittest discover -s backend/tests -t .
```

`backend/tests/test_attack_simulator.py` replays every simulator scenario through the detection engine and fails if any stage of the kill chain stops being detected or loses its ATT&CK mapping.

## Security model

- **Safe by default:** the response engine never touches the host unless dry-run is disabled, lab mode is on and the action is confirmed.
- **Auth:** local accounts (scrypt) and optional Google OAuth with allow-lists; RBAC enforced server-side; CSRF origin checks; the passwordless dev login is **off by default**.
- **Data:** sensitive stores sealed with AES-256-GCM; secrets live in `data/` (git-ignored) or environment variables.
- **Supply chain:** the console ships React and fonts locally (no CDN), so the Content-Security-Policy is `script-src 'self'`.

Report vulnerabilities per [SECURITY.md](SECURITY.md).

## Limitations (honest scope)

- This is a research / portfolio platform, not a replacement for a commercial EDR. It has no kernel driver or tamper-proof sensor.
- Windows collectors (Event Log, Sysmon, registry, PowerShell) were validated on a small number of lab endpoints; Linux/macOS agent coverage is partial.
- Default storage is JSONL for easy setup; use PostgreSQL for larger volumes.
- The AI scoring is a statistical baseline / anomaly model, not a trained deep-learning classifier.

## Roadmap

All 15 planned phases are shipped (see the in-app **Roadmap** page, which links every task to its module). Ideas next: Linux eBPF collector, Sigma rule import, STIX/TAXII feed, Kubernetes deployment.

## License

MIT, see [LICENSE](LICENSE).
