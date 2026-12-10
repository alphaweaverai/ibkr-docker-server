# Use IB Gateway with Docker Desktop (Windows)

This guide runs the repository's **paper trading** IB Gateway on your own Windows
computer. Docker Compose pulls the pinned Gateway image from `compose.yml`; there
is no image to build. For deployment on a Linux server, use the steps in
[README.md](README.md).

## 1. Start Docker Desktop

Start Docker Desktop and select its Linux containers engine. In PowerShell, check
that the engine is available:

```powershell
docker info
docker compose version
```

If `docker info` cannot connect, wait for Docker Desktop to finish starting. If
your default Docker context points elsewhere, check `docker context ls` and use
the `desktop-linux` context.

## 2. Configure the paper account

Open PowerShell in this repository. If `.env` does not exist yet, create it from
the example:

```powershell
cd path\to\ibkr-docker-server
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
notepad .env
```

Set `TWS_USERID` to your **Paper Trading Username**. A `DU...` identifier is the
paper **account number**, not the login username. To find the username, sign in
to IBKR Client Portal and open **Settings > Paper Trading Account**.

```dotenv
TWS_USERID=your_paper_username
READ_ONLY_API=no
```

`READ_ONLY_API=no` permits API orders in the paper account. Use `yes` if you only
want to read data. `TRADING_MODE` is fixed to `paper` in `compose.yml`.

Create the two password files if they do not already exist:

```powershell
New-Item -ItemType Directory -Path secrets -Force | Out-Null
if (-not (Test-Path secrets\tws_password.txt)) { New-Item -ItemType File -Path secrets\tws_password.txt | Out-Null }
if (-not (Test-Path secrets\vnc_password.txt)) { New-Item -ItemType File -Path secrets\vnc_password.txt | Out-Null }
notepad secrets\tws_password.txt
notepad secrets\vnc_password.txt
```

Put the paper login password alone on one line in `tws_password.txt`. Put a
separate, unique password for the VNC viewer alone on one line in
`vnc_password.txt`. Do not add quotes. These files and `.env` are ignored by Git;
do not commit or share them.

## 3. Start and sign in

```powershell
docker compose up -d
docker compose ps
docker compose logs --tail=100 ib-gateway
```

Use a VNC viewer to connect to `127.0.0.1:5900`. The viewer asks for the password
in `secrets\vnc_password.txt`. Gateway uses the username from `.env` and the
password in `secrets\tws_password.txt`. Complete any IBKR login or two-factor
authentication prompt shown in Gateway. A running container alone does not prove
that Gateway has logged in.

The paper API is available on `127.0.0.1:4002`. Both ports are bound to the local
computer by `compose.yml`.

## 4. Check the API (optional)

With Python 3.12 or 3.13 installed, run:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe connect.py
```

Use `py -3.13` in the first command if that is the version you installed. A
successful check prints `Connected: True` and a server version.

## Update the username or passwords

Edit the files **on your computer**, in the same directory as `compose.yml`.
Do not edit files inside the container: those changes will not persist when the
container is replaced.

| To change | Edit |
| --- | --- |
| Paper login username | `TWS_USERID` in `.env` |
| Paper login password | `secrets\tws_password.txt` |
| VNC viewer password | `secrets\vnc_password.txt` |

After saving changes, recreate Gateway so Compose passes the updated username
and mounts the updated secret files:

```powershell
docker compose up -d --force-recreate ib-gateway
docker compose logs --tail=100 ib-gateway
```

Reconnect the VNC viewer with the new VNC password if you changed it. Complete
any IBKR login or two-factor prompt. Updating `.env` or a secret file alone does
not update an already-running Gateway container.

## Common problems

- **The VNC viewer asks for a password:** Enter the VNC password, not the IBKR
  password.
- **Gateway asks for a login password:** Check the paper username and matching
  paper password file. A `DU...` account number cannot be used as the username.
  Recreate the container after correcting either value.
- **`docker info` cannot connect:** Start Docker Desktop, select Linux containers,
  and check the active Docker context.
- **The API check cannot connect:** Confirm `docker compose ps` shows Gateway
  running, then inspect `docker compose logs --tail=100 ib-gateway` and the login
  screen over VNC.
