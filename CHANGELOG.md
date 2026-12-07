# Changelog

## 2.7.1 (2026-12-07)

### Fixed
- Pass-through WebSockets from a `--cors` page opened through a connected machine were refused with a 403 in
  Chromium-based browsers. Browsers don't send `Sec-Fetch-*` on a WebSocket handshake, so the sender compared the
  page's `Origin` with the hub's name, which never matched. It now judges them against the page's own origin on the
  receiving machine (`app.localhost`, `<port>.<domain>.localhost`); a page on the hub's name no longer passes. On
  `<port>.<domain>.localhost` a port behind a `--cors` mapping now gets the pass-through for WebSockets too, as it
  already did for other requests. The proxy log now says why it refused a pass-through request or WebSocket.

## 2.7.0 (2026-10-02)

### Added
- Change which hosts a viewer sees after pairing: ⋯ → **Choose hosts…** on a viewer under Remote → Peers, `locadot
  peers:hosts <id> [hosts] [--add …] [--remove …]`, or `PUT /api/peers/:id {"hosts": [...]}`. Peers now show the hosts
  they see.
- Opening an unmapped `*.localhost` on a connected machine syncs with the machines it's connected to first, then
  carries on to the page if the name turned up. Otherwise the "not mapped" page says what each sync found, or its
  error, and has a **Sync again** link.
- A locadot logo (a padlock whose keyhole is the "dot"). The dashboard and sign-in page use it as their favicon
  (`/favicon.svg`; `/favicon.ico` serves the same) and in the sidebar.

### Changed
- Syncing a connection now also removes mappings (and aliases) the sender no longer shares with you, instead of
  leaving them behind. `remote:sync` lists them.
- The proxy's own pages ("not mapped", "upstream unreachable" and a remote's localhost page) have the dashboard's
  look: light and dark themes, the logo, buttons for the dashboard and docs, and copyable `locadot add` commands.

## 2.6.1 (2026-09-30)

### Fixed
- `startup:enable` on ports 80/443 now asks for admin rights. macOS only lets non-root bind ports below 1024 on
  all interfaces, and locadot listens on loopback, so the login LaunchAgent couldn't bind; it now installs a root
  LaunchDaemon (after a password prompt), and `sudo startup:enable` no longer drops the job to your user. On Linux
  a terminal gets a plain `sudo` prompt instead of a desktop-only dialog, and a missing prompt fails with a clear
  message. The dashboard and `doctor` report on macOS that 80/443 need root.

## 2.6.0 (2026-09-30)

### Added
- http → https redirect. `locadot https:redirect on` (or Settings → Proxy in the dashboard, or
  `PUT /api/settings {"httpsRedirect": true}`) sends plain `http://` requests for every domain and the dashboard to
  `https://` with a 307. Per domain, `locadot add/update --https-redirect on|off|default` (the edit row in the
  dashboard, `httpsRedirect: true|false|null` in the API) overrides it either way. Off by default; applies without a
  restart. Shared links, remote access, WebSockets and the dashboard's `/api` and `/healthz` are left alone.

### Fixed
- `locadot start --port/--https-port` no longer drops other settings saved in the config file.

## 2.5.0 (2026-09-29)

### Changed
- Dashboard redesign. Pages are grouped: Hosts has All/Shared tabs (Public sharing moved in), Remote has This
  machine/Connected machines tabs, Settings has General/Security/Preferences/Developer tabs. Old links redirect.
- Hosts: Add host opens a dialog; each row has one main action plus a ⋯ menu (edit, share, access, password, remove).
- Phones and tablets: bottom tab bar, bottom-sheet menus and dialogs, card layouts, icon rail below 1100px; subtle
  enter/exit animations that respect reduced motion. Logs get level colours, copy and a sticky toolbar.

## 2.4.0 (2026-09-29)

### Added
- Password protection per mapping: `locadot protect --host app.localhost --shared --remote --local` (or the lock on a
  row in the dashboard) asks for a password on the shared link, for connected machines and/or locally, whichever you
  pick; none by default. Visitors sign in on a locadot page and get a cookie for that host that isn't sent upstream.
  `PUT /api/hosts/:host {"protect": {"password": "…", "scopes": [...]}}`, `{"protect": null}` to remove.

### Fixed
- Sharing on a custom domain used whatever Cloudflare login was on the machine, so a hostname outside that login's zone
  showed as live while cloudflared had created `<hostname>.<other zone>` instead. locadot now keeps one login per zone,
  signs you in for the hostname's zone when it has none (the dashboard's Share dialog opens Cloudflare in a new tab and
  follows the sign-in until the share is live), and fails with a clear error when the authorized zone doesn't include it.
- `locadot tunnel --host …` retries a share that failed; it used to report the old error again.

## 2.3.0 (2026-09-29)

### Added
- Share on your own hostname: `locadot tunnel --host app.localhost --domain app.example.com`, or **Share** in the
  dashboard and choose **Custom domain**. Runs a named Cloudflare tunnel for the mapping (login once, the DNS record is
  created for you), so the URL doesn't change. `PUT /api/hosts/:host {"tunnel": true, "domain": "…"}`.
- The dashboard no longer uses the browser's confirm and prompt boxes; confirmations and inputs open in-app dialogs.
- Internal access for shared mappings: `locadot allow --host app.localhost localhost:3000` (or **Access** on a row in the
  dashboard) lets tunnel visitors and connected machines, viewers included, reach the listed internal addresses through
  that `--cors` domain's pass-through. Normally they're limited to public hosts. locadot's own ports stay blocked.
  `add --allow`, `PUT /api/hosts/:host {"allow": [...]}`.

## 2.2.0 (2026-09-29)

### Added
- Share the dashboard in a browser: `locadot hub:panel on` (or **Share this dashboard** under Remote access) serves the
  control panel at the hub's public URL, behind the dashboard password. It can't be turned on without a password, and
  removing the password turns it off. The visitor's browser never gets the API token; sign-in is rate limited per visitor IP.
  `GET /api/hub` reports `panel`; `PUT /api/hub/panel` turns it on or off.

### Fixed
- Start at boot on macOS: `sudo locadot startup:enable` wrote a LaunchAgent into root's home, which never runs; it now
  installs a LaunchDaemon that starts at boot, before login, as the sudo user with their state dir. Without sudo, the
  LaunchAgent (starts at login) now clears a disabled override left by an earlier `startup:disable`, carries port
  overrides, escapes paths, and survives a dashboard restart. Enabling or disabling no longer stops a running proxy.
- `locadot trust` on macOS failed with "The authorization was denied since no user interaction was possible". It ran
  `security` through an osascript admin prompt, which can't show the trust-settings dialog macOS requires; it now runs
  `sudo security` in the terminal (or `security` directly from the dashboard). `sudo locadot trust` is refused on macOS,
  since it trusted root's CA rather than the one the proxy serves.
- Through a tunnel or remote access, a stopped or unmapped upstream is now a 503 with locadot's "upstream unreachable"
  page. With 502, Cloudflare replaced the page with its own "origin bad gateway" error, which hid the real cause.

## 2.1.0 (2026-09-27)

### Added
- Dashboard pages: every sidebar item now opens its own page (`#/overview`, `#/hosts`, `#/sharing`, `#/remote`, `#/machines`,
  `#/logs`, `#/settings`); they are bookmarkable and work with back/forward.
  - **Overview**: tiles for hosts, down targets, requests, public shares, remote access and connected machines, plus host health, proxy checks and recent activity.
  - **Public sharing**: a per-host share list.
  - **Logs**: filter, level, line count, live mode and download.
- Settings page:
  - HTTP/HTTPS ports with a **Restart proxy** button, which follows the dashboard to the new port.
  - Bind address, state directory, log level and the API token (reveal/copy).
  - Dashboard preferences: theme, refresh interval, start page, collapsed sidebar, confirm-before-remove.
  - New-host defaults (insecure TLS, CORS) and a danger zone.
- API: `GET/PUT /api/settings` and `POST /api/proxy/restart`.
- Remote localhost for admins: an admin peer reaches any port on the sender's machine at `<port>.<domain>.localhost`, where
  `<domain>.localhost` is a landing page listing that machine's shared hosts. The domain is chosen with
  `connect --domain` or in the dashboard, and otherwise defaults to two random words (e.g. `brave-otter`). Change it with
  `remote:domain`. The sender checks the role on every request, never exposes its own proxy ports, and can turn this off
  with `hub:localhost off` or the dashboard switch.

- Dashboard password (UI only): `locadot ui:password` sets or resets it from the terminal (scrypt hash, 0600 file), `--off` removes it,
  and **Settings → Dashboard password** changes it in the UI. When it is set, the dashboard shows a sign-in page and never serves the API token
  to a signed-out visitor. It uses a 7-day HttpOnly SameSite=Strict session, rate-limits wrong passwords, and adds a Sign out button to the sidebar.
  Mapped hosts are not affected, and neither are scripts or the CLI that send `X-Locadot-Token`.

### Changed
- `<domain>.localhost` now opens the sender's own dashboard for an admin peer, with full control (hosts, sharing, peers,
  settings), instead of a landing page; no port needed. The port picker moved to `<domain>.localhost/_locadot/ports`.
  The page never carries the sender's API token, the API only accepts calls from that `<domain>.localhost` origin, the sender
  checks the admin role on every request, `hub:localhost off` turns it off, and a dashboard password still asks for sign-in.
  Senders must run this version too; an older sender answers `<domain>.localhost` with a 404.

### Fixed
- `--cors` pages that call an API on a bare `localhost:<port>` (e.g. `VITE_SERVER_URL=http://localhost:3100`) now send those
  calls through the page's own origin (`/__locadot/x/http/localhost:3100/…`) like any other cross-origin call. Opened through
  remote access, the API used to be called on the *viewer's* localhost, where it doesn't exist. A peer's pass-through reaches
  the sender's localhost only with localhost access (admin, `hub:localhost on`), and never the proxy's own ports.
- The proxy can now tell a user's `LOCADOT_HTTP_PORT`/`LOCADOT_HTTPS_PORT` from the copies the CLI pins on every spawn
  (`LOCADOT_USER_PORTS`), so saved ports aren't reported as env-overridden.
- `--cors` through remote access: a shared `--cors` mapping is now `--cors` on the receiver too (shown in `list` and the
  dashboard, kept in step by `remote:sync` and `remote:update`). The sender used to rewrite its apps' origins in pages to its
  *own* local URLs, which don't exist on the receiver. Now the receiver sends the names it uses (`X-Locadot-Names`), so a
  page's API calls go to the receiver's name for that mapping (e.g. `api.alice.localhost` after a clash), on the receiver's
  port. The upstream still sees the calling page's real origin. `<port>.<domain>.localhost` gets the CORS handling of a
  `--cors` mapping on that port. The sender keeps names only for mappings the peer can see, and only as `*.localhost` URLs.
  Both machines need this version for the rewriting; with an older receiver the sender behaves as before.

## 2.1.0-beta.0 (2026-09-27)

### Added
- Remote access: share your whole locadot with another locadot over a Cloudflare named tunnel, a quick tunnel, or any URL.
  Receivers pair with a one-time string (5 minutes) and get viewer, editor or admin access, which the sender can change or
  revoke. The sender's mappings appear in the receiver's locadot; clashing names become `<host>.<remote>.localhost`.
  New commands: `hub*`, `share`, `peers*`, `connect`, `remotes`, `remote:*` and `disconnect`. There are also new dashboard cards.
- Dashboard: a collapsible sidebar with section links, active-section highlighting and counts. Collapse it to an icon rail
  (remembered per browser); on small screens it is a slide-out drawer.

## 2.0.0 (2026-09-26)

### Changed
- Internal restructure into `cli/commands/*`, `server/*` and `proxy/*` modules. There are no behaviour changes; see `tasks/README.md`.

### Breaking
- The proxy binds to `127.0.0.1` and `::1` only. Set `LOCADOT_BIND=0.0.0.0` for the old LAN-exposed behaviour.
- The registry format is now v2 (`{version, hosts:{host:{target,…}}}`). The old `{host: port}` files are migrated
  automatically, but older locadot versions can't read the new format.
- `-h` means `--host` on every command. Help is `--help` only.
- Bare `localhost` is reserved for the dashboard and can't be mapped.

### Added
- `locadot tunnel --host <h>` (with `--off`, and `tunnel:install`) shares a mapping on a public `https://*.trycloudflare.com` URL through a Cloudflare quick tunnel, with no account needed. `cloudflared` is downloaded on demand into the state dir. The dashboard has a Cloudflare Tunnel card, a Public URL column and Share/Unshare per row. The API accepts `PUT /api/hosts/:host {"tunnel": true}` and has `POST /api/cloudflared/install`. `--cors` also works for tunnel visitors (the shim, preflights and origin rewriting to the public URL), but their pass-through calls may only reach public addresses; loopback, LAN and metadata addresses are refused at connect time.
- The dashboard is redesigned: a two-column layout, a host filter, loading/offline/empty states, cards on small screens, and a system / light / dark theme toggle.
- `locadot start --port <http> --https-port <https>` (also on `restart`) runs the proxy on other ports than 80/443. The choice is saved in the state dir, so `add`, `status`, `open` and start-at-boot keep using it; `--port 80 --https-port 443` goes back. Running it while the proxy is up on other ports restarts it on the new ones.
- `--cors` per mapping (CLI, API and dashboard). `Origin`/`Referer` are sent as the target's own origin, CORS preflights are answered locally, and any origin may call the domain with credentials. Absolute URLs of other mapped domains in text responses are rewritten to their `.localhost` names, and a mapped caller is sent as its real origin, so a site plus its API both work locally. Pages also get a small script that sends calls to any other origin through the page's own origin (`/__locadot/x/…`), so no mapping per API or third-party domain is needed. (ENH-12, BUG-15)
- A control panel at `https://localhost` with a dark theme. You can add, edit and remove mappings, toggle CA trust and start-at-boot, see root/admin and privileged-port status,
  tail and clear logs, and stop the proxy. (FEAT-05)
- A token-protected JSON API for scripts and AI agents (`POST/PUT/DELETE /api/hosts`, `/api/startup`, `/api/trust`, `/api/logs`, `/api/proxy/stop`),
  and `locadot token` to print the token. (FEAT-05)
- Generic targets: `--target` takes a port, `host:port` or any http(s) URL (`google.localhost` → `https://google.com`).
  `--insecure` accepts self-signed upstreams. Redirects and cookies are rewritten back to the `.localhost` name. (ENH-08)
- A dashboard at `http(s)://localhost` shows each domain, its target, health, hits, errors and latency, with `/api/status`,
  `/api/hosts` and `/healthz`. (ENH-09)
- New commands and options: `status [--json]`, `doctor [--host]`, `open [host]`, `start`, `trust`, `untrust`,
  `logs -n/--no-follow`, `list --json`, the `rm`/`ls` aliases, `--no-start`, and a full `path` listing. (ENH-02, ENH-04, ENH-10, FEAT-01, FEAT-02)
- A trusted local CA with one certificate per domain served by SNI, pre-generated when a mapping loads. (BUG-02)
- Environment variables `LOCADOT_HOME`, `LOCADOT_HTTP_PORT`, `LOCADOT_HTTPS_PORT`, `LOCADOT_BIND` and `LOCADOT_LOG_LEVEL`.
- Test suite (`pnpm test`) and a `prepublishOnly` build.

### Fixed
- Windows: `startup:enable` no longer needs admin rights. It used to fail with "Access is denied". Start at logon now uses the user's Startup folder instead of a scheduled task. (BUG-14)
- Windows: console windows no longer flash up from the background proxy's `certutil`/`schtasks` checks. Start at logon now runs hidden and writes to the log. (BUG-13)
- Upstream `Connection`/`Upgrade` headers are no longer forwarded. Apache sites proxied through locadot kept dropping the connection and lost assets. (BUG-12)
- `stop`, `restart` and `kill` now actually stop the proxy. (BUG-01)
- A failed start is reported with the log tail and exits 1. (BUG-07)
- `update` accepts http targets and `add` accepts https ones. (BUG-03)
- Ports are validated. (BUG-06)
- An unknown host passed to `update` or `remove` exits 1. (BUG-10)
- An unmapped host no longer causes a double response or a crash. (BUG-04)
- The 502 page escapes the Host header. (BUG-05)
- `startup:*` is consistent, and a proxy started at boot is visible to the CLI. (BUG-08)
- Logs are kept across a restart. (BUG-09)
- An empty lock file is no longer read as a running proxy. (BUG-11)
- Every command exits non-zero on failure. (ENH-01)
- Registry writes are atomic and locked, and a corrupt registry is backed up instead of wiped. (ENH-03)
- The log is rotated above 5 MB. (ENH-05)
- The proxy no longer loses its stderr when the CLI exits, and http-proxy's deprecation noise is silenced. (ENH-11)
