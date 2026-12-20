# Security and known limits

## Protections

| Threat | Defense |
|---|---|
| Database leak | PINs: salted PBKDF2 plus an HMAC **pepper** kept in `servidor.json`, outside the database, with iterations calibrated to ~100 ms. Staff passwords: PBKDF2 with 600k iterations. Constant-time comparison. Nothing in plaintext, logs included |
| PIN guessing | From the 5th wrong PIN in a row, a 30 s wait, plus a yellow flag in the panel |
| Locking out staff from the internet | Staff passwords **never lock the account**. Instead there are per-IP limits and growing delays. Minimum length: 10 (teacher), 12 (admin) |
| Brute force across machines | Limits per machine and per student. Per IP, only for panel login and invalid tokens, because a whole school may share one public IP |
| Network attacker | HTTPS required end to end. The server listens on 127.0.0.1 behind the proxy and **refuses** plain HTTP (403) instead of redirecting. The client checks certificates, refuses redirects and treats any non-Bastião reply, such as a captive portal, as "offline" |
| Web panel attacks | HttpOnly + SameSite=Strict cookies, CSRF token on every form, a CSP that forbids inline script and style, no JavaScript at all |
| Rewriting history | Hash chains on every record table, daily dated anchors in a separate destination, and `verificar-cadeia` to check them |
| Silent deletion | No code path deletes records; a test fails on any new `DELETE` / `DROP` that lacks a recorded decision |
| Tampered client | Version = hash of the whole program folder. The server flags machines that run an unknown version. The panel only serves the exact published file |
| Stolen laptop | The machine token can be revoked from the panel |

## What the client can and cannot do (no admin rights)

Without administrator rights on the laptops, Bastião is **a strong deterrent and a recorder, not an absolute lock**. Think of it as a curtain, not a door.

- **Killing both processes at once** passes unrecorded until the next logon. It then shows up as "closed by force" (a bypass incident). Windows events 41 and 6008 separate that from a power loss; if the events cannot be read, the incident is filed as an unexpected shutdown, never as a false alarm. **The real control is physical:** laptops are handed out only to authorized classes, and the handout is logged.
- **Only the primary screen is covered.** A second monitor or a projector is not covered, for now.
- A Windows user can disable autostart, which is per user. A Windows account that never ran the client is not locked, unless IT registers the client for the whole machine.
- With both processes dead, anyone who can write to the program folder can delete it. Installing under `C:\Program Files` prevents that.
- Closing the screen alone is not an incident: it comes back in about 0.1 to 0.3 s.

**Recommended hardening, if IT can apply it:** standard (non-admin) student accounts, Task Manager disabled by policy, and kiosk mode (Shell Launcher) where the Windows edition allows it.

The unsigned `.exe` behaves like something antivirus tools tend to flag: two processes that respawn, a window that covers the screen, and autostart. Allow it **by hash** before deploying, and never by disabling the antivirus (see [INSTALL.md](INSTALL.md)).

## Privacy

- The laptop never stores student data.
- Browsing history is collected only on school-owned laptops. It is linked to the open session, and only admins and teachers can see it. **The login screen always tells students.**
- Before using real data, a school needs written authorization for hosting student data (many students are minors) and must notify the students. The backup destination holds student data, so it must be protected.
