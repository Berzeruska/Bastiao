# Install guide

There are two parts: **host the server** once, then **install the client on each laptop**.

> **Before any real data:** get written authorization from the school to host student data, and notify the students. Until then, use the demo (section 7).

## 1. Requirements

| Item | Requirement |
|---|---|
| Hosting | A Linux VPS (or a PaaS with a WSGI entry point) with Python 3.11+ and a **persistent disk**: the database is one SQLite file |
| Address | A domain name with **HTTPS** |
| Process | **Exactly one**, because attempt counters live in its memory |
| Laptops | Windows with internet access. No admin rights are needed to run it, but IT must allow the `.exe` (section 5) |
| Student list | A CSV with the columns `nome`, `email` and `turma` |

## 2. Host the server (VPS)

The VPS is dedicated to Bastião and runs Ubuntu 24.04 or Debian 12. The domain, paths, port and backup destinations all live in one file, `implantacao.conf`; none of them is in the code.

```
sudo apt install python3-venv caddy
sudo install -d -m 755 /etc/bastiao
sudo install -m 644 implantar/implantacao.conf.exemplo /etc/bastiao/implantacao.conf
sudo nano /etc/bastiao/implantacao.conf
```

Open only ports 80 and 443 (plus your admin access) in the firewall. **Never open the internal port** (8080 by default).

| `implantacao.conf` key | Purpose | Default |
| --- | --- | --- |
| `DOMINIO` | Site name, without `https://`. **Required** | (empty) |
| `EMAIL_CERTIFICADO` | Who gets certificate-expiry notices | (empty) |
| `CERTIFICADO` | `automatico` (public CA) or `interno` (testing only) | `automatico` |
| `PORTA` | Internal port, bound to 127.0.0.1 only | `8080` |
| `USUARIO` | System user that runs the service | `bastiao` |
| `PASTA_PROGRAMA` | Code (replaced on every update) | `/opt/bastiao` |
| `PASTA_DADOS` | Database and the published client | `/var/lib/bastiao` |
| `ARQUIVO_SERVIDOR_JSON` | Secrets, outside the data folder | `/etc/bastiao/servidor.json` |
| `ARQUIVO_ANCORA` | Chain anchors | `/var/lib/bastiao/ancoras/ancoras.jsonl` |
| `ARQUIVO_CADDY` | Where to write the Caddyfile | `/etc/caddy/Caddyfile` |
| `BACKUP_BANCO`, `BACKUP_ANCORA` | Two different destinations (section 4) | (empty: no backup) |
| `BACKUP_HORA` | Backup time (Brasília) | `02:30` |
| `BACKUP_CHAVE_SSH` | SSH key, for a remote destination | (empty) |
| `BACKUP_MESMO_DISCO` | `sim` accepts a folder on the same disk as the data | `nao` |

From the program folder:

```
python3 -m implantar conferir --conf /etc/bastiao/implantacao.conf
python3 -m implantar gerar --conf /etc/bastiao/implantacao.conf --saida /tmp/preview
sudo python3 -m implantar instalar --conf /etc/bastiao/implantacao.conf --substituir-caddyfile
```

`gerar` only writes the files to a folder, so you can read them first. `instalar` creates the user and folders and generates `servidor.json` (once). It then writes the Caddyfile and the systemd units, starts everything and checks that the server answers. The service runs unprivileged: it cannot modify its own code or `servidor.json`.

From here on, `python -m servidor` means `sudo /opt/bastiao/bastiao`. During development, `python -m servidor` uses `config/servidor.json`, which `python -m servidor instalar` creates.

`servidor.json` holds the **PIN pepper** and the login key. It is never overwritten, because overwriting it would invalidate every PIN. **Copy it right away (section 4).**

Check: `https://<domain>/painel/` shows the login. On the server, `curl http://127.0.0.1:8080/painel/login` answers `https_obrigatorio`. For a full rehearsal on a throwaway machine (install, use, back up, restore), run `implantar/teste/no_docker.sh`.

**PaaS instead of a VPS:** point the platform's WSGI config to `servidor.wsgi:application`, with `BASTIAO_CONFIG` and `BASTIAO_BANCO` as absolute paths. Run `python -m servidor instalar --proxy-confiavel "*"` only if nothing but the platform's proxy can reach the app.

## 3. Accounts and data

```
python -m servidor criar-adm
```

Everything else happens in the panel as `adm`: staff (role and an initial password, changed at first login), classes and students (CSV import with a preview), and client publishing. Laptops register themselves when someone types their number on first run. The same tasks are also available from the command line: `python -m servidor criar-professor`, `python -m servidor importar-alunos` and `python -m servidor registrar-maquina`.

## 4. Backups

- **`servidor.json` is kept separately from the database.** If it is lost, no PIN verifies. If it leaks together with the database, PINs can be guessed offline. Copy it by hand to two places outside the server, never to the database's backup destination.
- **Database and anchor, daily:** fill in `BACKUP_BANCO` and `BACKUP_ANCORA`, then run `instalar` again. Each backup writes an anchor (`python -m servidor gravar-ancora`), takes a live copy (`python -m servidor copiar-banco`), checks the chain **on the copy**, sends it and verifies what arrived. It never overwrites or deletes a copy. A backup disk that is not mounted makes the backup fail instead of writing to the wrong disk.

```
python -m servidor verificar-cadeia --ancora /path/to/copy/ancoras.jsonl
```

## 5. Client

1. **Allow the `.exe` before deploying.** It is unsigned, so allow it **by hash** in the antivirus and SmartScreen. Do not disable the antivirus. The panel shows the SHA-256 of `Bastiao.zip` and of the `Bastiao.exe` inside it (`certutil -hashfile Bastiao.exe SHA256`). Hashes change with every version.
2. **Build:** GitHub Actions (`.github/workflows/exe.yml`) builds and smoke-tests the client on Windows. Download the `Bastiao` artifact, then publish it in the panel (*Baixar o programa → Programa novo*) or run `python -m servidor publicar-cliente Bastiao.zip --versao 1.0.0`.
3. **Install:** download from the panel, unblock the `.zip`, and extract it to a fixed folder. `C:\Program Files\Bastiao` is the best choice, because students cannot change it. On first run, type the machine number. The client then starts at every logon for that Windows user.

## 6. Day-to-day commands

| Command | Purpose |
| --- | --- |
| `python -m servidor trocar-senha-adm` | Change the admin password |
| `python -m servidor revogar-maquina --nome NB-07` | Invalidate a machine token |
| `python -m servidor reemitir-token --nome NB-07` | New token for a revoked machine |
| `python -m servidor alterar-numero-fisico --maquina NB-07 --numero 07` | Fix a machine number |
| `python -m servidor listar-pin-compartilhado` | Signs of shared PINs |
| `python -m servidor medir-pin` | Time of one PIN check on this machine |

## 7. Demo (fake data)

```
python -m servidor --banco demo/demo.sqlite3 --config demo/servidor.json semear-demo
python -m servidor --banco demo/demo.sqlite3 --config demo/servidor.json rodar
```

Open `http://127.0.0.1:8080/painel/` on the same machine; the command prints the passwords. It refuses to run on a database that already holds data.
