# Architecture

## Components

| Component | Where it runs | Role |
|---|---|---|
| **Server** (`servidor/`) | A hosted machine, behind an HTTPS proxy | API, business rules, SQLite database, hash chains. **The single source of truth**: no student data lives on the laptops |
| **Web panel** (`/painel/`) | Same server | Admin, teacher and operator work. Jinja templates, no JavaScript |
| **Client** (`cliente/`) | Each shared Windows laptop, as a normal user | The lock screen. It asks the server and obeys |

The server runs as **one process**. The attempt counters live in its memory, so two processes would double every limit.

## Identity

- A student belongs to a **class** and is identified by a **school e-mail** (lowercase ASCII). The accepted domains are configurable (`dominios_email`).
- On the laptop: pick the class from a fixed list, then type the e-mail and the PIN. An unknown e-mail or class is refused cleanly, and the refusal is recorded.
- The PIN is created once, at first access, after staff open enrollment for that class (30 min). If a student forgets it, staff delete it ("Excluir PIN", with a confirmation that names the student), and the student creates a new one at next sign-in.

## Session lifecycle

```
logon ─▶ lock screen ─▶ class + e-mail + PIN ─▶ server verifies ─▶ unlocked
                                                                    │ heartbeat every 60 s
          ◀── 5 min idle / Win+L / user switch / resume: same student's PIN
          ◀── 50 min: fresh sign-in (1-min warning)
          ◀── 30 min on the locked screen: session closed as "inactive"
```

- **Online only.** With no network the screen stays locked. During a short outage of an already-verified session, the heartbeats wait in memory and are sent later.
- If the client dies, the server closes the session at its last heartbeat.

## The client: two processes

The **screen** and the **watchdog** are the same program in two roles, and each one reopens the other. Reopening is normal behavior and never an incident. The client starts at logon from `HKCU\...\Run`, so no admin rights are needed.

Every 250 ms the screen re-asserts full-screen and always-on-top, and follows the user to a new virtual desktop (through `IVirtualDesktopManager`).

**Bypass heuristic** (`cliente/burla.py`): it triggers when, without a valid session, another window is visible on top of the lock screen **and** the keyboard or mouse is in use, continuously for 5 s. There is a 10 s grace period after the screen opens. Any uncertain reading resets the count, because a black incident must be trustworthy.

**On disk** (`C:\ProgramData\Bastiao\cliente.json`): the server URL, the machine number, the machine token and a PBKDF2 fingerprint of that machine's maintenance password. While offline, machine events (forced close, unexpected shutdown, maintenance password used; type and time only) wait in `%LOCALAPPDATA%\Bastiao`, up to 7 days or 200 items. No student data and no logs are kept on the laptop.

## Machine identity

The URL ships inside the program. On first run the only input is the machine number, which is written on the back of the laptop. `POST /api/notebook/configurar` returns a token. A new number creates the machine; an existing number moves to this laptop, and the old one asks again.

The **version is a hash of the whole program folder**. A machine running a folder with a changed, extra or missing file is flagged as suspicious.

## Records

- Sessions, incidents, machine events, browsing records and the audit log are each a **hash chain**: every row carries the hash of the previous one.
- **Names for display, keys for the chain:** the recorded types (`uso_sem_sessao`, `apagar_pin`…) are part of the hash and never change; renaming only changes the label.
- **A daily anchor** stores the last hash of each chain, dated, in a separate backup destination.
- **Nothing deletes records.** Minimum retention is one month; any later cleanup is a separate, deliberate process.

## Roles

| Role | Can |
|---|---|
| Operator (laptop room, non-technical) | See records and alerts, mark incidents verified, delete a PIN, open class enrollment |
| Teacher | All of the above, plus reset error counters, send laptops back to the login screen, see browsing records |
| Admin | Manage classes, students, machines and staff (people who leave are **deactivated, never deleted**), redo a whole class's PINs, see each machine's maintenance password, publish client versions |

## Deployment options

- **VPS:** `python3 -m implantar instalar` writes the Caddyfile, the systemd service and the daily backup timer from `implantacao.conf`. See [INSTALL.md](INSTALL.md).
- **PaaS:** `servidor/wsgi.py` trusts the platform's proxy (`proxy_confiavel`, `proxies`) and requires an absolute database path.
