# rustdesk-repo

Self-updating package repository serving RustDesk preconfigured for the
Blacklog server (`help.blacklog.net`), hosted at https://pkgs.blacklog.net.

## How it works

A daily GitHub Actions run (`.github/workflows/build.yml`):

1. Fetches the latest official RustDesk release.
2. Mirrors the Linux packages (`.deb`, `.rpm`, `.pkg.tar.zst` when upstream
   ships one) unchanged.
3. Builds `rustdesk-blacklog-config` — a small companion package for each
   format whose post-install points the RustDesk service at the Blacklog
   server (`--option custom-rendezvous-server / relay-server / key`).
4. Mirrors the official **Proton desktop apps** — Mail, Pass, Authenticator
   and Meet (`.deb` + `.rpm`) — from Proton's release feeds
   (`proton.me/download/<app>/linux/version.json`): newest **Stable**
   release only, each file verified against Proton's published SHA512
   (mismatch fails the build), published unchanged as `proton-mail`,
   `proton-pass`, `proton-authenticator`, `proton-meet`. Proton has no Linux
   repo and the apps' autoUpdater is a no-op on Linux, so this is how Linux
   clients stay current. Calendar has no separate Linux app (it is in Mail).
   Add an app = one line in `PROTON_APPS` in `scripts/build-all.sh`.
5. Generates signed **apt**, **dnf** and **pacman** repo trees.
6. Prepares Windows/macOS downloads: the official Windows installer renamed
   with filename-embedded config (`rustdesk-host=…,key=….exe` — RustDesk
   reads its own filename on first run), a silent-deploy `install.ps1`, the
   macOS dmgs and a one-shot configure script.
7. Ships everything in an nginx image → `ghcr.io/reventlow/rustdesk-repo:latest`.

Watchtower on zima auto-deploys the new image; clients then update through
their normal package manager (`apt upgrade` / `dnf upgrade` / `pacman -Syu`).

A failed build posts a high-priority ntfy to `ntfy.blacklog.net/rustdesk-updates`
(same topic as the version-check nag) with a link to the run.

## Secrets

- `GPG_PRIVATE_KEY` — armored private key signing the apt Release and rpm
  repomd. Public half is served at `/blacklog-repo.key`. Keep an offline
  copy; rotating it means clients re-import the key.

## Client setup

See the landing page at https://pkgs.blacklog.net (generated from
`web/index.html.tmpl`) for per-distro one-liners.

## Branded custom clients (normal + admin)

Two pre-built branded clients from the RustDesk Pro console are committed
here (Debian/Fedora/Arch each), both baking in the server address, api-server
and public key (no access password):

- `normal/` → **`gorm-help`** — locked down for supportees (settings, account
  and address book disabled; can't change the server).
- `admin/` → **`gorm-help-admin`** — full-control technician client (account
  login + address book enabled). App-name "Gorm-Help-Admin" so it installs
  under a distinct package name and can sit alongside `gorm-help`.

The build script folds both into the apt and dnf indexes. For pacman the
admin client gets its **own repo** (`/arch-admin`, db `blacklog-admin`) so
the public `[blacklog]` index only carries `rustdesk`, the config package and
`gorm-help`:

```
sudo pacman -Sy gorm-help          # [blacklog]     — or apt / dnf install
sudo pacman -Sy gorm-help-admin    # [blacklog-admin], Server = https://pkgs.blacklog.net/arch-admin
```

`gorm-help-admin` is intentionally **not** linked from the landing page or
blacklog.net; the `[blacklog-admin]` pacman snippet is only documented on the
private start page (dashy.blacklog.net, BlackLog → Repositories). The repos
are public and unauthenticated, so it's discoverable by listing the tree;
nothing in it is secret beyond the (public) server key.

To refresh after a RustDesk version bump, run the helper — it logs in, builds
all six console clients, downloads them into `normal/`/`admin/` and drops the
old version. It reads the console password from `pass` and pauses once for
the authenticator-app (TOTP) code; nothing else is manual:

```
./scripts/rebuild-branded.sh
# enter the TOTP code from your authenticator app when prompted, then review + push as it instructs
```

(RustDesk's build server is ephemeral, so the artifacts must be rebuilt each
time rather than re-downloaded from an old URL.)
