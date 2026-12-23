# DSH Desktop (Linux)

> Desktop shell for DeepSeek Harness on Linux — standalone window · tray · autostart · auto-update

[中文文档](./README.md)

## What is it

`dsh-desktop-linux` is an Electron shell wrapping the
[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)
Web GUI (with a configurable service address). It gives you:

- 🪟 Standalone window + system tray
- 🔔 Task-status signal → tray LED (done / ask / fail)
- 🚀 Autostart on login (XDG autostart)
- 🔗 Service URL manager: fill/choose the DSH address at startup, with remarks and
  dsh launch tokens; the desktop app **never starts, installs or restarts** dsh
- 🔐 Auth: exchanges dsh launch tokens for session cookies; self-signs a cookie
  when local credentials are readable
- 🔄 Auto-update via GitHub Releases

## One-line install (recommended)

One command sets up the dependencies: DSH backend + GUI client plugins + optional
XDG autostart + optional LAN proxy. The installer **does not** install, enable or
start any `dsh-web` service — manage dsh yourself:

```bash
curl -fsSL https://raw.githubusercontent.com/TerebiSAMA/dsh-desktop-linux/main/install.sh | bash -s --
```

Flags:

| flag | what it does |
|---|---|
| `--with-autostart` | install XDG autostart entry (boot into the desktop client) |
| `--with-lan-proxy` | install the LAN reverse proxy (with `--lan-host=` and `--lan-client=`) |

After it finishes, launch the desktop client via whichever package you grabbed
(double-click the icon / `./DSH-Desktop-*.AppImage` / `sudo dnf install ./...rpm`
— see the **Install** section below). The script is idempotent — re-running it
won't clobber existing config.

On success the script also drops a `dsh-desktop-linux.desktop` launcher into
`~/Desktop/` (Exec field is auto-detected: `/opt/...`, `/usr/bin/...`,
AppImage, or a wrapper that does `cd <repo> && npm start`). Headless hosts
without `~/Desktop` are skipped without error.

## Startup flow

The desktop app decides what to open from `~/.config/dsh-desktop/config.json`:

1. No saved addresses → show the launcher page (remark / URL / Token)
2. Exactly one address → probe it and open it directly
3. Multiple addresses → show the launcher page on every start and let you choose
4. Unreachable or auth failure → error page with retry / change address
5. The desktop app **never** starts, installs or restarts `dsh-web`; run and manage
   your dsh service yourself

## Optional: pre-install manually

The desktop app is only a shell; you need your own dsh web service:

1. Install from npm and run `dsh web`
   ```bash
   npm install -g @deepseek-ai/dsh
   dsh web
   ```
2. Or run from a source-tree build (see upstream `deepseek-ai/deepseek-harness`)
3. Or keep it under system-level systemd (or whatever you already use); this repo
   no longer ships a user-level dsh-web unit

**Before first launch**: for local no-token auth, make sure `dsh web` has been started
at least once — it writes the browser-session secret to `~/.dsh/.credentials.yaml`.
You can also paste the `?token=` URL printed by `dsh web` into the launcher; the app
splits out the token and uses it to sign in (the token changes on every dsh restart).

## Install

> **No prebuilt packages are published from this repo yet** — run from source.
> The CI workflow (`.github/workflows/release.yml`) is in place and will publish
> AppImage / deb / rpm to the Releases page automatically once a release tag is
> pushed.

### Run from source (recommended)

```bash
git clone https://github.com/TerebiSAMA/dsh-desktop-linux.git
cd dsh-desktop-linux
npm install
npm start
```

`npm start` boots Electron in dev mode — renderer changes hot-reload, but
main-process edits require a manual restart.

### Build packages locally (optional)

```bash
npm run pack        # unpacked runnable build (no installer)
npm run dist        # AppImage / deb / rpm under dist/
```

`npm run dist` needs `electron-builder`'s local toolchain (`rpm-build`,
`fakeroot`, etc.). To get prebuilt packages without setting that up locally,
trigger the `.github/workflows/release.yml` workflow in your fork — it drops
artifacts on the Releases page.

## LAN access (exposing dsh to other machines on the network)

DSH binds to `127.0.0.1:3080` by default, and the npm-shipped bundle
hard-blocks `0.0.0.0` even with `DSH_ALLOW_PUBLIC_BIND`. This repo ships a
**zero-dependency Node reverse proxy** (`tools/dsh-lan-proxy.js`) that listens
on `0.0.0.0:<LAN_PORT>` (default `5080`), forwards to `127.0.0.1:3080`, and
**re-issues the browser cookie itself** — because dsh's HMAC cookie is bound
to the request's `Host` header and gets dropped by dsh's host fence if you
just tunnel.

### Install (systemd user units)

```bash
# Install the proxy and token watcher to standard locations
sudo install -m755 tools/dsh-lan-proxy.js /usr/local/lib/dsh-desktop-linux/dsh-lan-proxy.js
sudo install -m755 tools/dsh-lan-proxy-env.sh /usr/local/bin/dsh-lan-proxy-env
sudo mkdir -p /usr/local/lib/dsh-desktop-linux

# Drop the systemd units into your user config
mkdir -p ~/.config/systemd/user
cp extra/systemd/dsh-lan-proxy.service ~/.config/systemd/user/
cp extra/systemd/dsh-lan-proxy-env.service ~/.config/systemd/user/

# Fill the two placeholders: DSH_LAN_HOST, DSH_ALLOWED_REMOTE
$EDITOR ~/.config/systemd/user/dsh-lan-proxy.service
#   Environment=DSH_LAN_HOST=192.168.x.y          ← this host's LAN IP
#   Environment=DSH_ALLOWED_REMOTE=192.168.x.z     ← client IP(s) allowed in (comma-separated)

systemctl --user daemon-reload
systemctl --user enable --now dsh-lan-proxy-env.service
systemctl --user enable --now dsh-lan-proxy.service
```

**Tell dsh to trust the LAN authority**: this repo no longer writes a dsh-web
systemd drop-in, nor manages/restarts dsh-web. Add `--trusted-host <LAN_IP>:5080`
to your own dsh-web service (`<LAN_IP>` must match `DSH_LAN_HOST`) and restart it
yourself. For example (adjust unit paths/names to your setup):

```ini
# /etc/systemd/system/dsh-web.service.d/public-bind.conf
[Service]
ExecStart=
ExecStart=/usr/local/bin/dsh web --no-open --trusted-host 192.168.x.y:5080
```

### firewalld (strongly recommended)

Limit the 5080/tcp port to only the LAN clients you trust:

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="192.168.x.z" port port="5080" protocol="tcp" accept'
sudo firewall-cmd --reload
```

For belt-and-braces default-deny, also add a reject rule for everything else:

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" port port="5080" protocol="tcp" reject'
sudo firewall-cmd --reload
```

### How it works (one-paragraph summary)

The proxy listens on `0.0.0.0:5080`. On the first request, it internally
issues a GET to `127.0.0.1:3080/?token=<token>` with `Host: <LAN_IP>:5080`,
lets dsh mint its own HMAC cookie against that authority, and caches it.
Every subsequent request has that cookie + a rewritten `Host` / `Origin` /
`Referer` injected, so dsh sees a single consistent browser session and its
host fence passes. WebSocket upgrades for `/api/remote.mux` are passed through
verbatim with `Upgrade` and `Connection` headers intact. When dsh restarts and
mints a fresh token, `dsh-lan-proxy-env.service` tails the systemd journal,
writes the new `DSH_TOKEN` to `/run/user/<uid>/dsh-lan-proxy.env`, and the
proxy re-primes on the next request — no human intervention needed.

### Configuration

The proxy reads these environment variables (set via `Environment=` in the
systemd unit):

| variable | default | meaning |
|---|---|---|
| `DSH_LAN_HOST` | `127.0.0.1` | LAN-visible IP (set this to your host's LAN IP) |
| `DSH_LAN_PORT` | `5080` | LAN port |
| `DSH_UPSTREAM` | `http://127.0.0.1:3080` | dsh upstream |
| `DSH_TOKEN_FILE` | `/run/user/%U/dsh-lan-proxy.env` | token file (written by watcher) |
| `DSH_COOKIE_TTL_MS` | `600000` | cookie reuse window (10 minutes) |
| `DSH_ALLOWED_REMOTE` | `""` | comma-separated client IP whitelist; empty = allow all |
| `DSH_ALLOW_FILE` | `""` | alternative whitelist file path (newline-separated IPs); the GUI editor below writes to this |

### Editing the IP allowlist from the GUI

`plugins/dsh-client-ui-lan-allowlist/` is a DSH web client plugin that
adds a **Settings → "LAN access — IP allowlist"** section (right under the
Plugin Store). The section has a textarea where you can list IPs:

- One IPv4 / IPv6 / CIDR per line (`#` starts a comment)
- **Save** writes to `~/.dsh/profiles/web/dsh-lan-proxy-allow.txt`
- The proxy `fs.watchFile`s that file every 2s — **takes effect automatically,
  no service restart needed**
- The **Restart proxy** button is the optional immediate flush
  (`systemctl --user restart dsh-lan-proxy.service`)

This GUI-managed list is **additive** with `DSH_ALLOWED_REMOTE` (the systemd
hardcoded list) — either one matching lets the client through. Use the GUI
for day-to-day edits; use the systemd variable for "always allowed" anchors.

**Install**:

```bash
mkdir -p ~/.dsh/profiles/web/node_modules/@deepseek-ai/dsh-client-ui-lan-allowlist/lib
cp plugins/dsh-client-ui-lan-allowlist/package.json \
   ~/.dsh/profiles/web/node_modules/@deepseek-ai/dsh-client-ui-lan-allowlist/
cp plugins/dsh-client-ui-lan-allowlist/lib/*.js \
   ~/.dsh/profiles/web/node_modules/@deepseek-ai/dsh-client-ui-lan-allowlist/lib/
# In cordis.patch.yml:
#   - insert:
#       - id: ui-lan-allowlist
#         name: '@deepseek-ai/dsh-client-ui-lan-allowlist'
```

Requires desktop client v0.2.1+ (preload exposes `dshDesktop.lanAllowlist`
and `dshDesktop.restartLanProxy`; older builds will fail silently when the
plugin calls them).

### Security caveats

- This proxy **does not terminate TLS**. For untrusted networks put a
  TLS terminator in front (caddy / nginx / stunnel), or your cookies and
  chat content go over the wire in plaintext.
- **`DSH_ALLOWED_REMOTE` must be set** — empty means open to every IP.
- The firewalld rule is a second line of defense; use both.
- The proxy does not modify dsh state — it only forwards. To revoke access
  to a LAN client, just remove their IP from `DSH_ALLOWED_REMOTE` and
  reload the proxy.

## Auto-update

The desktop checks GitHub Releases periodically and shows a tray notification when
a new version is available; the upgrade is applied on the next launch
(`electron-updater`).

To disable auto-update there is no UI switch in this version — disconnect from the
network before quitting if you want to keep the current build. A UI toggle is
planned.

## Development

```bash
git clone https://github.com/TerebiSAMA/dsh-desktop-linux.git
cd dsh-desktop-linux
npm install
npm start
```

Build local artefacts:

```bash
npm run pack        # unpacked dev build
npm run dist        # AppImage + deb + rpm into dist/
```

## Project layout

```
src/
  main.js          # main process: window, tray, autostart, service URLs, auth cookie
  preload.js       # context-isolated IPC bridge (including service URL management)
  launcher.html    # startup page: choose / fill / manage DSH service URLs
  error.html       # error page for unreachable service / auth failure
assets/
  *.png            # app icon + tray state frames
tools/
  gen-tray-assets.py  # tray frame generator (skin x state x DPI)
plugins/           # DSH GUI client plugin backups (not desktop code)
install.sh         # one-line installer (backend + plugins + autostart; never manages dsh)
.github/workflows/
  release.yml      # build AppImage / deb / rpm
extra/
  systemd/         # systemd user unit templates for the LAN proxy (optional)
  autostart/       # XDG autostart template (optional)
```

## FAQ

### "Connection failed" after launch

The desktop app does not start dsh services. Make sure your own dsh-web service
is running:

```bash
systemctl status dsh-web          # system-level unit (use your actual unit name)
curl http://127.0.0.1:3080/        # direct probe
```

Also make sure the URL saved on the launcher page matches the port the service
listens on; use **Retry** or **Change service address** on the error page.

### Login/auth fails (401) or the token stops working

`dsh web`'s launch token changes on every restart. Edit the address on the
launcher page and paste a fresh `?token=` URL (or update only the Token field).
Local no-token auth requires the desktop user to read the same
`~/.dsh/.credentials.yaml` as the service; if the secret is lost, restart
`dsh web` to regenerate it, or just use a token.

### Service start steals focus from my minimized browser

If you start the service directly with `dsh web`, it auto-opens the default
browser. Pass `--no-open` in your service command to keep the desktop app as
the only UI.

## License

MIT — see [LICENSE](./LICENSE).

## Links

- Upstream DSH: <https://github.com/deepseek-ai/deepseek-harness>
- This repo: <https://github.com/TerebiSAMA/dsh-desktop-linux>