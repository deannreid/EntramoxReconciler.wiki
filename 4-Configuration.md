# Configuration

Tune how **Sudomatic 5000** maps realm users → Unix accounts, grants sudo, and (optionally) enforces a Microsoft Graph group.

---

## Where to configure

* **Primary config (env vars):** `/etc/sudomatic5000.env`
  The installer creates/updates this file and the systemd service loads it via `EnvironmentFile=`.
  **Anything set here overrides the in-code defaults.**

* **Code defaults (fallbacks):** `sudomatic5000.py` (“Tweakers” block near the top)
  These are **only** defaults. If an env var with the same name exists, the env value wins.

After changing config, restart:

```bash
sudo systemctl restart sudomatic.service
```

---

## Quick reference (env-driven)

Most knobs can be set straight in `/etc/sudomatic5000.env`:

```ini
# --- Runtime ---
REALM='SSOREALMNAME-HERE'          # Must match the Proxmox realm exactly
DEFAULT_SHELL='/bin/bash'          # e.g. /bin/bash, /bin/zsh

EXTRA_GROUPS='sudo wheel'          # Space or comma separated; empty = none
GRANT_SUDO='true'                  # true|false
SUDO_NOPASSWD='false'              # true|false (passwordless sudo)

ALLOWED_UPN_DOMAINS='example.com sub.example.com'  # empty = allow all

# --- Microsoft Graph (optional enforcement) ---
GRAPH_ENFORCE='true'               # true|false
GRAPH_FAIL_OPEN='true'             # true = do not lock/delete on Graph errors
ENTR_SUPERUSR_ID='00000000-0000-0000-0000-000000000000'   # Group (object) ID

# Auth mode 1: app-only (recommended for service)
ENTR_TENANT_ID='tenant-guid'
ENTR_CLNT_ID='app-client-guid'
ENTR_CLNT_SEC='super-secret'

# Auth mode 2: delegated (testing only; short-lived token)
GRAPH_ACCESS_TOKEN='eyJ0eXAiOiJKV1Qi…'
```

> Fields that accept multiple values (`EXTRA_GROUPS`, `ALLOWED_UPN_DOMAINS`) can be **space or comma separated**.

---

## Detailed options

### Realm & shell

* `REALM` — **exact** Proxmox realm name (as shown by `pvesh get /access/users`).
* `DEFAULT_SHELL` — login shell for new users.

### Groups & sudo

* `EXTRA_GROUPS` — extra groups to add (leave empty to skip).
* `GRANT_SUDO` — write per-user sudoers snippet in `/etc/sudoers.d`.
* `SUDO_NOPASSWD` — `true` for passwordless sudo; otherwise password required.

### Domain allow-list

* `ALLOWED_UPN_DOMAINS` — only these IdP UPN domains are considered.
  Leave **empty** to allow all domains.

### Graph enforcement (optional)

* `GRAPH_ENFORCE` — intersect PVE users with **strict UPN** members of `ENTR_SUPERUSR_ID`.
* `GRAPH_FAIL_OPEN` — on Graph error, **don’t** disable/delete users this run.
* `ENTR_SUPERUSR_ID` — Entra group **object ID**.

**Auth options**

* **Application (service) tokens:** `ENTR_TENANT_ID`, `ENTR_CLNT_ID`, `ENTR_CLNT_SEC`
* **Delegated testing token:** `GRAPH_ACCESS_TOKEN` (short-lived; not for timers)

> The Python “Tweakers” block keeps sane **defaults**, but your **env file is the source of truth** at runtime.
