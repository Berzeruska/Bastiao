# Bastião: sign-in and usage log for shared school laptops

**Who used which laptop, and when?** Bastião answers that for a school's shared Windows laptops, without admin rights on the machines.

Each laptop runs a small client that covers the screen until a student signs in with their class, school e-mail and a 4-digit PIN, all verified by the server. A hosted web server keeps the records: sign-in, a heartbeat every 60 s, sign-out, incidents and an audit trail, all in **tamper-evident hash chains**. Staff review everything in a web panel.

The system was built for a public technical high school in Brazil and has been tested on real school hardware. This repository is a sanitized copy: no school, no server address and no real data. The UI and the code identifiers are in **Brazilian Portuguese**; the docs are in English.

```
laptop (Windows, no admin)                  server (Flask + SQLite)              people
┌─────────────────────────────┐   HTTPS    ┌──────────────────────────┐       ┌──────────────┐
│ Bastiao.exe                 │ ─────────▶ │ /api/notebook/...        │       │ web panel    │
│  screen ⇄ watchdog (2 proc.)│  machine   │ rules + hash chains      │ ◀───▶ │ admin        │
│  reads browser history      │  token     │ /painel/...              │       │ teacher      │
└─────────────────────────────┘            └──────────────────────────┘       │ operator     │
                                                                              └──────────────┘
```

## Highlights

- **904 automated tests** (pytest). The private original has 944; the difference is tests that checked the wording of internal docs, which were not published. The tests that check the install guide's commands against the real CLI were kept. Tests never open a window: `conftest.py` forbids tkinter. Everything Windows-only sits behind a `Plataforma` interface with a fake for tests.
- **CI builds and smoke-tests the real `.exe` on Windows** (GitHub Actions, PyInstaller, actions pinned by SHA, no secrets). The smoke test checks that the lock screen comes back when closed, that the watchdog comes back, that only one instance runs and that the client starts at logon.
- **Credentials:** PINs are salted PBKDF2 with a **pepper** kept outside the database, and the iteration count is calibrated per server to about 100 ms. Comparisons use `hmac.compare_digest`. Nothing is in plaintext, not even in logs.
- **Attempt limits that cannot be turned against users:** PIN errors trigger a 30 s wait. Staff passwords never lock the account, so nobody on the internet can lock out a teacher; they get growing per-IP delays instead.
- **Hash chains plus daily anchors:** sessions, incidents, events, browsing records and the audit log are each a hash chain. A dated anchor of the last hash goes to a separate backup, so even someone with full database access cannot quietly rewrite the end of the chain (`verificar-cadeia`).
- **Nothing deletes records.** A test fails on any new `DELETE` that lacks a recorded decision.
- **Honest threat model.** Without admin rights the client is a strong deterrent and a recorder, **not an absolute lock**. [`docs/SECURITY.md`](docs/SECURITY.md) spells out what it can and cannot detect.
- **Deployment as code:** `implantar/` generates the Caddyfile, the systemd units and the daily backup from one config file, and it was rehearsed end to end on throwaway Ubuntu 24.04 and Debian 12 machines. A WSGI entry point covers PaaS hosting.

## How a session works

1. Logon: the client opens full screen and always on top, with no close button. A second process (the watchdog) reopens it if it is closed, and reopening never counts as an incident.
2. The student picks a class, then types the school e-mail and PIN. The server verifies them. **There is no offline login.**
3. During use: a heartbeat every 60 s. After 5 min idle (or Win+L, a user switch, or waking from sleep), the screen asks for the same student's PIN again. After 50 min there is a fresh sign-in, with a 1-minute warning. After 30 min on the locked screen, the session ends as inactive.
4. If another window is used on top of the lock screen for 5 s straight, the server records a **"BURLA DO LOGIN"** (login bypass) incident. It shows in black in the panel, with a red banner, until staff mark it verified.
5. Browsing history (Edge, Chrome, Firefox) is linked to the open session. The login screen always tells students this, and only admins and teachers can see it.

## Quick demo (fake data, local)

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m pytest -q                                                       # the test suite
python -m servidor --banco demo/demo.sqlite3 --config demo/servidor.json semear-demo
python -m servidor --banco demo/demo.sqlite3 --config demo/servidor.json rodar
# open http://127.0.0.1:8080/painel/ (the demo command prints the passwords)
```

`semear-demo` refuses to run on a database that already holds data.

## Repository map

| Path | What |
|---|---|
| `cliente/` | Windows client: Tkinter lock screen, watchdog, bypass heuristic, browsing reader, offline event queue |
| `servidor/` | Flask API, business rules (`regras.py`), hash chains (`cadeia.py`), attempt limits, CLI, web panel (Jinja, **no JavaScript**, strict CSP) |
| `implantar/` | Installer for a Linux VPS (Caddy + systemd + backups) and a throwaway-machine rehearsal |
| `empacotar/` | PyInstaller spec, packaging and the Windows smoke test |
| `tests/` | pytest suite |
| `docs/` | [Architecture](docs/ARCHITECTURE.md) · [Security and limits](docs/SECURITY.md) · [Install](docs/INSTALL.md) |

## Stack

Python 3.11+ · Flask · SQLite (`sqlite3`, no ORM) · waitress / Caddy · Tkinter (stdlib only) · Win32 via `ctypes` · PyInstaller · GitHub Actions (Linux + Windows runners) · pytest

## How it was built

I wrote the specification, took the decisions with the school's IT staff, and ran the tests on the target laptops. The code was written with [Claude Code](https://claude.com/claude-code), one stage and one commit at a time, each stage gated by its tests.

## License

[MIT](LICENSE)
