# Installation

## Requirements

- **Python 3.10+** — the codebase uses PEP 604 (`X | None`) annotations that
  are evaluated at runtime, so 3.9 and earlier fail at import.
- **`python3-venv`** — on Debian and Ubuntu this is a **separate package** that
  is not installed alongside Python. Without it `python3 -m venv` fails with
  *"ensurepip is not available"*. `sudo apt install python3-venv`.
- **ISC Kea** (optional) — `kea-dhcp4` and/or `kea-dhcp6`. Without it, EZ-KEA
  runs in DEMO mode against a local sandbox.

EZ-KEA serves plain HTTP through [waitress](https://pypi.org/project/waitress/).
It does not terminate TLS itself.

## Installing Kea

Skip this if Kea is already running — EZ-KEA will find it.

Distro repositories lag badly (Ubuntu 24.04 still ships Kea 2.x), so ISC
publishes its own packages. For Kea 3.2 on Ubuntu `noble`:

```bash
curl -1sLf https://dl.cloudsmith.io/public/isc/kea-3-2/gpg.key \
  | sudo gpg --dearmor -o /usr/share/keyrings/isc-kea-3-2.gpg
echo "deb [signed-by=/usr/share/keyrings/isc-kea-3-2.gpg] \
https://dl.cloudsmith.io/public/isc/kea-3-2/deb/ubuntu noble main" \
  | sudo tee /etc/apt/sources.list.d/isc-kea-3-2.list
sudo apt update && sudo apt install isc-kea-dhcp4 isc-kea-dhcp6
```

(Use ISC's own keyring rather than piping Cloudsmith's `setup.sh` into a root
shell.) What these packages give you, all of which EZ-KEA has to work around:

| | |
| --- | --- |
| Units | `isc-kea-dhcp4-server`, `isc-kea-dhcp6-server` — **disabled by default** |
| Config | `/etc/kea/kea-dhcp4.conf`, `/etc/kea/kea-dhcp6.conf` |
| Runs as | `_kea` |
| `keactrl` | **not shipped at all** — see [Reloading Kea 3.x](#reloading-kea-3x) |
| Default config | listens on **no interfaces** and won't serve until you add them |
| Default logging | `stdout` (journald), so there is no log file for EZ-KEA's log viewer until you point a logger at one under `/var/log/kea` |
| Control socket | a **relative** `socket-name`, resolved by Kea against `/var/run/kea` |

Other distributions, and building from the tarball with `meson`, are covered in
ISC's own [installation documentation](https://kea.readthedocs.io/).

## Giving EZ-KEA access to Kea's files

**This is the step that stops most first installs.** ISC's packages lock
everything down to `_kea:_kea`, mode 0750/0640 — *including the binaries*:

```
-rwxr-x--- 1 _kea _kea /usr/sbin/kea-dhcp4
drwxr-x--- 2 _kea _kea /etc/kea/
-rw-r----- 1 _kea _kea /etc/kea/kea-dhcp4.conf
drwxr-x--- 2 _kea _kea /var/lib/kea  /var/log/kea  /var/run/kea
```

So an unprivileged EZ-KEA cannot read the config, cannot run `kea-dhcp4 -t` for
the syntax check, cannot read leases or logs, and cannot reach the control
socket. Put EZ-KEA's account in Kea's group and make the configs group-writable:

```bash
sudo usermod -aG _kea ezkea     # or $USER when running it by hand
sudo chmod g+w /etc/kea/kea-dhcp4.conf /etc/kea/kea-dhcp6.conf
```

Group membership only applies to **new** sessions — log out and back in, or
restart the service. On distributions that name the account `kea` rather than
`_kea`, substitute that.

Only the config **files** need to be group-writable; EZ-KEA rewrites them in
place and never needs to create files in `/etc/kea`. Note that the systemd unit
sets `ConfigurationDirectoryMode=0750`, so a `chmod` on the *directory* is
reapplied on every Kea start — another reason to grant access by group instead.

If you get this wrong, EZ-KEA tells you so directly: pages return a 503 saying
it cannot read the file, and nothing is modified.

## Reloading Kea 3.x

Kea 3.2 **ships no `keactrl`**, so EZ-KEA's default `keactrl reload` strategy
cannot work on it. Under **Global Settings → Reload Strategy**, choose **Control
socket (config-reload)** — or set `KEA_RELOAD_STRATEGY=control-socket`. It talks
to the daemon's own UNIX socket, needs no external binary, and is the only
strategy that reports whether the reload actually succeeded.

This requires the daemon to have a `control-socket` (2.x) or `control-sockets`
(3.0+) block. ISC's shipped config already does, using a bare relative name that
Kea resolves against `/var/run/kea`; EZ-KEA resolves it the same way.

## From source

```bash
sudo apt install python3-venv      # Debian/Ubuntu — see Requirements above
git clone https://github.com/fenleytech/ez-kea.git
cd ez-kea
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python3 app.py
```

Open <http://127.0.0.1:8080> and sign in with `admin` / `changeme`. Both the
username and password must be changed at first login.

## Binding to a network address

EZ-KEA binds `127.0.0.1:8080` by default. Two environment variables change
that, and they interact:

```bash
export HOST=0.0.0.0
export PORT=8080
export SECRET_KEY="$(python3 -c 'import secrets;print(secrets.token_hex(32))')"
python3 app.py
```

**EZ-KEA refuses to start** on a non-loopback `HOST` while `SECRET_KEY` is
still the default `dev`. This is deliberate: the secret key signs session
cookies and CSRF tokens, and a predictable one on a reachable address is worth
refusing to boot over. On loopback it's a loud warning instead of a hard stop.

## Running as a systemd service

First create the service account and put the code where the unit expects it —
the unit below runs as `ezkea` out of `/opt/ez-kea`, and neither exists yet on a
fresh machine:

```bash
sudo useradd --system --home-dir /opt/ez-kea --shell /usr/sbin/nologin ezkea
sudo git clone https://github.com/fenleytech/ez-kea.git /opt/ez-kea
sudo python3 -m venv /opt/ez-kea/venv
sudo /opt/ez-kea/venv/bin/pip install -r /opt/ez-kea/requirements.txt
sudo mkdir -p /opt/ez-kea/data
sudo chown -R ezkea:ezkea /opt/ez-kea
```

If it is managing a packaged Kea, `ezkea` also needs Kea's group — see
[Giving EZ-KEA access to Kea's files](#giving-ez-kea-access-to-keas-files). For
a service, set it in the unit rather than with `usermod`, so it is declared in
one place:

```ini
SupplementaryGroups=_kea
```

```ini
# /etc/systemd/system/ez-kea.service
[Unit]
Description=EZ-KEA
After=network.target

[Service]
Type=simple
User=ezkea
Group=ezkea
# Needed only when Kea's files are group-owned by Kea's own account, which is
# the case for every packaged install. Drop it if Kea is not on this host.
SupplementaryGroups=_kea
WorkingDirectory=/opt/ez-kea

Environment=HOST=127.0.0.1
Environment=PORT=8080
EnvironmentFile=/etc/ez-kea.env

ExecStart=/opt/ez-kea/venv/bin/python /opt/ez-kea/app.py
Restart=always
RestartSec=2

NoNewPrivileges=true
PrivateTmp=true

[Install]
WantedBy=multi-user.target
```

Create the environment file holding the secret key separately, so it isn't
world-readable in the unit:

```bash
sudo install -o ezkea -g ezkea -m 0600 /dev/null /etc/ez-kea.env
echo "SECRET_KEY=$(python3 -c 'import secrets;print(secrets.token_hex(32))')" \
    | sudo tee -a /etc/ez-kea.env
sudo systemctl daemon-reload
sudo systemctl enable --now ez-kea
```

> **Watch out:** the unit above binds loopback. If you want EZ-KEA reachable
> from the rest of your network, either put a reverse proxy in front of it
> (recommended) or set `Environment=HOST=0.0.0.0` — and note that this only
> works once `SECRET_KEY` is set, per the refusal described above.

### File permissions

The service account needs to read and write:

- the Kea config file(s) it manages — typically `/etc/kea/kea-dhcp4.conf`
- the backup directory (`BACKUP_DIR`)
- its own data directory (settings JSON and SQLite database)

and read:

- the Kea lease CSVs (`/var/lib/kea/`) and logs (`/var/log/kea/`)

and **execute** the `kea-dhcp4`/`kea-dhcp6` binaries, which EZ-KEA runs with
`-t` to syntax-check a config before applying it. Packaged installs ship those
mode 0750 `_kea:_kea`, so this is not a given.

On a packaged Kea, `SupplementaryGroups=_kea` covers all of the above at once —
see [Giving EZ-KEA access to Kea's files](#giving-ez-keas-access-to-keas-files).
The backup and data directories are EZ-KEA's own, so `chown ezkea:ezkea` on
`/opt/ez-kea/data` is enough for those.

The backup directory matters more than it looks: EZ-KEA takes a backup before
**every** config write, and refuses the write outright if that backup cannot be
taken. If `BACKUP_DIR` is not writable, edits fail with an explicit error rather
than proceeding unprotected.

## Behind a reverse proxy

Bind EZ-KEA to loopback and terminate TLS at the proxy:

```nginx
server {
    listen 443 ssl;
    server_name kea.example.com;

    ssl_certificate     /etc/ssl/certs/kea.example.com.pem;
    ssl_certificate_key /etc/ssl/private/kea.example.com.key;

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Caddy

Caddy gets and renews the certificate itself, which is the whole Caddyfile:

```caddyfile
kea.example.com {
    reverse_proxy 127.0.0.1:8080
}
```

Caddy sets `X-Forwarded-For` and `X-Forwarded-Proto` by default, so there is
nothing else to configure.

## Kea running in Docker

If Kea runs in a container on the same host, point EZ-KEA's Kea commands at
`docker exec`:

```bash
KEA_DHCP4_CMD="docker exec my-kea kea-dhcp4"
KEA_CTRL_CMD="docker exec my-kea keactrl"
```

That alone isn't enough. `docker exec ... kea-dhcp4 -t <path>` runs inside the
container's filesystem namespace, where the *host* path EZ-KEA reads and writes
usually doesn't exist — the volume mount exposes the same file somewhere else.
Tell EZ-KEA both paths:

```bash
DHCP_CONFIG_FILE=/srv/kea/kea-dhcp4.conf              # host path EZ-KEA edits
DHCP_CONFIG_FILE_IN_CONTAINER=/etc/kea/kea-dhcp4.conf # path to pass to the binary
DHCP_LOG_FILE=/srv/kea/kea-dhcp4.log
DHCP_LOG_FILE_IN_CONTAINER=/var/log/kea-dhcp4.log
```

Minimal Kea images often ship without `/etc/kea/keactrl.conf`, which `keactrl`
requires in order to run at all — so `keactrl reload` fails even once the paths
are right. Use the SIGHUP reload strategy instead:

```bash
KEA_RELOAD_STRATEGY=sighup
KEA_DOCKER_CONTAINER=my-kea
```

which runs `docker kill -s HUP my-kea`. This is never inferred automatically:
guessing wrong about how to reload a production DHCP server is worse than
asking for one more setting.

All of these are also editable in the UI under **Global Settings → Docker
Deployment**, and a worked example lives in [Testbed](Testbed).
