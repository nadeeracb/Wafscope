<div align="center">

# 🛡️ Wafscope

**A zero-dependency, live-updating dashboard for Coraza / Caddy WAF logs.**

See what your WAF is actually catching — blocked IPs, attack categories,
targeted URLs, and rule hits — in a browser tab that updates itself,
with no database, no build step, and nothing to `pip install`.

![Python](https://img.shields.io/badge/python-3.8%2B-blue)
![Dependencies](https://img.shields.io/badge/dependencies-stdlib%20only-brightgreen)
![License](https://img.shields.io/badge/license-MIT-lightgrey)

</div>

---

## Why

[Coraza](https://coraza.io/) (running as a Caddy module with the OWASP
Core Rule Set) writes rich, structured JSON logs — but reading them
means grepping a wall of bracketed rule matches by hand. Wafscope
parses that format, groups scattered log lines back into one row per
request, and turns it into something you'd actually want to glance at
during a coffee break.

- 📊 **Live-updating dashboard** — no page reloads, charts animate to new data
- 🚫 **Blocked IPs, front and center** — with a one-click "copy list" button for feeding straight into `fail2ban` / `iptables`
- 🎯 **Attack-category breakdown** — SQLi, XSS, LFI, RCE, and friends, pulled from Coraza's own correlation scoring
- 🔍 **Searchable request table** — filter by IP, URI, rule ID, or request ID
- 🔒 **Built-in login** — HTTP Basic Auth, no reverse-proxy config required to get started
- 🪶 **Zero dependencies** — pure Python standard library on the backend, [Chart.js](https://www.chartjs.org/) via CDN on the frontend

---

## Quick start

```bash
git clone https://github.com/your-username/wafscope.git
cd wafscope

python3 coraza_live.py /path/to/your/caddy.log
```

Open `http://localhost:8090` — that's it. No install step, no config
file, no virtualenv.

Want a one-off static HTML snapshot instead of a live server?

```bash
python3 coraza_dashboard.py /path/to/your/caddy.log -o dashboard.html
```

`dashboard.html` is fully self-contained — send it to anyone, no
server required to view it.

---

## What it looks like

> *Add a screenshot or GIF of the dashboard here — drop the image in
> `docs/` and reference it, e.g.:*
> `![Wafscope dashboard](docs/screenshot.png)`

---

## Enabling the login

Basic Auth, on by default the moment you set a password — the
password lives in an environment variable, never a CLI flag, so it
never ends up in `ps aux` or your shell history:

```bash
export CORAZA_DASHBOARD_PASSWORD='choose-a-strong-password'
python3 coraza_live.py /path/to/your/caddy.log --auth-user admin
```

Skip `--auth-user` and it runs open — fine for local testing, but
you'll get a loud startup warning if you also bind to a non-localhost
address without it.

---

## Deploying it properly (systemd + reverse proxy)

For a server that's always watching your log, run it as a service
rather than a foreground process.

### 1. Copy the files into place

```bash
sudo mkdir -p /opt/wafscope
sudo cp coraza_dashboard.py coraza_live.py /opt/wafscope/
```

Both `.py` files need to stay together — `coraza_live.py` imports
`coraza_dashboard.py` for its parsing logic.

### 2. Point it at your log

Wafscope reads whatever path you give it — either your log file
directly, or a symlink to it, so the real file can stay wherever your
WAF already writes it:

```bash
sudo ln -s /var/log/caddy/caddy.log /opt/wafscope/caddy.log
```

### 3. Store the password separately

```bash
sudo tee /opt/wafscope/wafscope.env > /dev/null << 'EOF'
CORAZA_DASHBOARD_PASSWORD=choose-a-strong-password
EOF

sudo chmod 600 /opt/wafscope/wafscope.env
```

### 4. Install the systemd service

Save as `/etc/systemd/system/wafscope.service` — adjust `User=`/`Group=`
to whichever account can read your log file (often the same user your
web server runs as):

```ini
[Unit]
Description=Wafscope - Live WAF Dashboard
After=network.target

[Service]
Type=simple
User=www-data
Group=www-data

WorkingDirectory=/opt/wafscope
EnvironmentFile=/opt/wafscope/wafscope.env
ExecStart=/usr/bin/python3 /opt/wafscope/coraza_live.py \
    /opt/wafscope/caddy.log \
    --host 127.0.0.1 \
    --port 8090 \
    --interval 3 \
    --auth-user admin

Restart=on-failure
RestartSec=5

NoNewPrivileges=true
PrivateTmp=true
ProtectSystem=strict
ReadOnlyPaths=/opt/wafscope /var/log/caddy

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now wafscope
sudo systemctl status wafscope
```

### 5. Front it with your reverse proxy

Binding to `127.0.0.1` keeps it off the public network directly — put
your existing reverse proxy in front for TLS. A Caddy example:

```caddyfile
dashboard.yourdomain.com {
    reverse_proxy 127.0.0.1:8090
}
```

Nginx works just as well:

```nginx
server {
    listen 443 ssl;
    server_name dashboard.yourdomain.com;

    location / {
        proxy_pass http://127.0.0.1:8090;
        proxy_set_header Host $host;
    }
}
```

---

## Configuration reference

| Flag | Default | Description |
|---|---|---|
| `logfile` | *(required)* | Path to the Coraza/Caddy JSON log |
| `--port` | `8090` | Port to serve the dashboard on |
| `--host` | `0.0.0.0` | Interface to bind — use `127.0.0.1` if fronting with a reverse proxy |
| `--interval` | `3` | Seconds between log re-reads |
| `--auth-user` | *(none)* | Enables HTTP Basic Auth with this username. Password comes from `CORAZA_DASHBOARD_PASSWORD` |

---

## How it works

- Coraza/Caddy write one JSON object per log line, with rule matches
  embedded as `[key "value"]` pairs inside a `msg` string. Wafscope
  parses that format and re-groups scattered log lines back into a
  single record per HTTP request, using Coraza's `unique_id`.
- **Flagged** = tripped at least one CRS rule. **Blocked** = its
  anomaly score crossed your threshold and Coraza actually denied it.
  A request can be flagged without being blocked — useful for spotting
  what's sitting just under your threshold while tuning rules.
- The live server (`coraza_live.py`) re-reads the whole log file on
  every poll rather than tailing byte-by-byte. That's a deliberate
  simplicity trade-off: it means log rotation is handled for free, at
  the cost of re-parsing on each cycle — trivial for typical WAF log
  sizes even at a few seconds' interval.

---

## Contributing

Issues and PRs welcome. This project was built in collaboration with
[Claude Code](https://claude.com/claude-code), Anthropic's AI coding
agent — used throughout for the log-parsing logic, the dashboard
frontend, and this deployment tooling.

## License

MIT — see [`LICENSE`](LICENSE).
