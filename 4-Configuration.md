# Configuration

Tweak how **Sudomatic 5000** maps realm users → Unix accounts, grants sudo, and (optionally) enforces a Microsoft Graph group.

---

## Where to configure things

* **Runtime secrets & IDs (Entra/Graph):** `/etc/sudomatic.env`
  Managed by the installer, loaded by systemd via `EnvironmentFile=`.

* **Behavioral knobs (mapping, sudo, paths, timers, etc.):** in `sudomatic5000.py` near the top under **“Tweakers”**.
  After editing, **restart**:

  ```bash
  sudo systemctl restart sudomatic.service
  ```

---

## Quick reference (defaults)

```python
# --- Tweakers ---
REALM = "SSOREALMNAME-HERE"       # Must match the Proxmox realm name exactly.
DEFAULT_SHELL = "/bin/bash"       # /bin/bash | /bin/sh | /bin/zsh

EXTRA_GROUPS = ["sudo"]           # Extra groups to add the user to ([] = none).
GRANT_SUDO = True                 # Create /etc/sudoers.d snippet for the user.
SUDO_NOPASSWD = False             # True = passwordless sudo; False = require password. - I don't recommend passwordless sudo

LOG_FILE = "/var/log/sudomatic5000/thelog.log"
STATE_DIR = "/var/lib/sudomatic5000/pve_oidc_sync"
STATE_PATH = os.path.join(STATE_DIR, "state.json")
LOCK_PATH  = os.path.join(STATE_DIR, ".lock")
MANAGED_SUDOERS_PREFIX = "/etc/sudoers.d/pve_realm-"

DELETE_AFTER = timedelta(hours=24) # Locked users are deleted after this grace period.
PASSWORD_LENGTH = 38               # Initial random password length (forced reset on first login).

# Only allow these IdP UPN domains (empty set means "allow none"; set real domains!)
ALLOWED_UPN_DOMAINS = {"yourdomain.com"}   # e.g., {"corp.example", "example.com"}

# Never manage these accounts (create/sudo/delete).
RESERVED_USERS = {
  "root","daemon","bin","sys","sync","games","man","lp","mail","news",
  "uucp","proxy","www-data","backup","list","irc","gnats","nobody"
}

# --- UPN → Unix mapping ---
USERNAME_MODE = "useronly"        # "useronly" -> "user"; "upn_concat" -> "user_domain_com"
USERNAME_SEPARATOR = "_"          # Used only when USERNAME_MODE == "upn_concat"
USERNAME_LOWERCASE = True
USERNAME_MAXLEN = 32

# Pin the binaries (defense-in-depth)
BIN = {
  "pvesh":    "/usr/bin/pvesh",
  "useradd":  "/usr/sbin/useradd",
  "usermod":  "/usr/sbin/usermod",
  "userdel":  "/usr/sbin/userdel",
  "passwd":   "/usr/bin/passwd",
  "chage":    "/usr/bin/chage",
  "chpasswd": "/usr/sbin/chpasswd",
  "visudo":   "/usr/sbin/visudo",
  "id":       "/usr/bin/id",
  "getent":   "/usr/bin/getent",
}

# --- Microsoft Graph enforcement (WIP-safe, fail-open) ---
GRAPH_ENFORCE = True              # Intersect PVE users with Graph group members (strict UPN).
GRAPH_FAIL_OPEN = True            # If Graph errors, skip enforcement (no user changes from Graph side).
GRAPH_GROUP_ID = os.getenv("ENTR_SUPERUSR_ID", "")
GRAPH_TIMEOUT = 8                 # Seconds
```

---

## Detailed options

### Realm & shell

* **`REALM`** – must **exactly** match your Proxmox realm (as shown by `pvesh get /access/users`). Case-sensitive.
* **`DEFAULT_SHELL`** – login shell for new users (e.g., `/bin/bash`, `/usr/bin/fish`).

### Groups & sudo

* **`EXTRA_GROUPS`** – additional groups to join. If you only want sudo via a sudoers file, you can set `[]`.
* **`GRANT_SUDO`** – create `/etc/sudoers.d/<prefix><user>` with either `ALL=(ALL) ALL` or `NOPASSWD:ALL`.
* **`SUDO_NOPASSWD`** – set to `True` for passwordless sudo; otherwise users must enter their password.
* **`MANAGED_SUDOERS_PREFIX`** – filename prefix for per-user snippets.
  *All sudoers files are validated with `visudo -cf` before installing.*

### Lifecycle (leavers)

* **`DELETE_AFTER`** – after a user is removed from the realm/Graph set, the account is **locked** and **deleted** after this period.
  Example: `timedelta(hours=24)` or `timedelta(days=3)`.

### Passwords

* **`PASSWORD_LENGTH`** – length of the initial random password.
  The password is **not logged or stored**, and is **expired immediately** to force reset on first login.

### Domain allow-list

* **`ALLOWED_UPN_DOMAINS`** – set of allowed IdP UPN domains. Members outside these domains are ignored.
  Example:

  ```python
  ALLOWED_UPN_DOMAINS = {"example.com", "subsidiary.example.com"}
  ```

  > Don’t leave `""` in here; use real domains. An empty set `{}` means “allow none”.

### Reserved users

* **`RESERVED_USERS`** – usernames Sudomatic **never** touches (no create/sudo/delete).
  Add your own if needed (e.g., backup agents), but be careful.

### Username mapping (UPN → Unix)

* **`USERNAME_MODE`**

  * `"useronly"` → `alice@corp.example` → `alice`
  * `"upn_concat"` → `alice@corp.example` → `alice_corp_example`
* **`USERNAME_SEPARATOR`** – used only with `"upn_concat"`.
* **`USERNAME_LOWERCASE`** – lowercase the result.
* **`USERNAME_MAXLEN`** – truncate to a safe length (typ. 32).

> If you hit collisions with `"useronly"` (e.g., two different domains both have `alice`), switch to `"upn_concat"`.

### Binary pinning

* **`BIN`** – absolute paths for the tools Sudomatic calls.
  If your distro uses different paths, update here. Calling is always done like `fncRun("useradd", [...])`.

---

## Microsoft Graph enforcement

**What it does:**
If `GRAPH_ENFORCE=True`, Sudomatic intersects PVE’s realm users with **strict UPN** members of your chosen Graph **group**. Only those present in both sets are provisioned/kept.

**Safety:**
If Graph fails (403/timeout/etc.), Sudomatic logs a clear warning and **fails-open**: **no add/remove/lock** based on Graph for that run. PVE realm users still sync normally.

**Knobs**

* **`GRAPH_ENFORCE`** – enable/disable enforcement.
* **`GRAPH_FAIL_OPEN`** – keep users untouched on Graph error (`True`), or treat as empty set (`False`, *not recommended*).
* **`GRAPH_GROUP_ID`** – group object ID (read from env).
* **`GRAPH_TIMEOUT`** – HTTP timeout seconds.

**Env file (`/etc/sudomatic.env`)**

```ini
# created by the installer; 0600 root:root
ENTR_TENANT_ID=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
ENTR_CLNT_ID=yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy
ENTR_CLNT_SEC=your-super-secret
ENTR_SUPERUSR_ID=75a68561-7a39-4eef-9a59-d9666d7533b3
```

**Permissions (Entra → App Registration → API permissions → Application)**

* `GroupMember.Read.All` (required)
* `User.Read.All` (required for `userPrincipalName`)
* `Member.Read.Hidden` (only if group hides membership)
  Click **Grant admin consent**.

> For delegated/user-token testing, add `email`, `openid`, `profile` (Delegated). The service itself uses app-only tokens.

---

## Timer interval (optional)

Installer drops a timer that runs roughly every **30 minutes**. To change:

```bash
sudo systemctl edit sudomatic.timer
```

Example:

```ini
[Timer]
OnCalendar=
OnCalendar=*:0/20   # every 20 minutes
```

Apply:

```bash
sudo systemctl daemon-reload
sudo systemctl restart sudomatic.timer
```

---

## After changes

Most config edits require a restart:

```bash
sudo systemctl restart sudomatic.service
journalctl -u sudomatic.service -f
```

If you changed Entra IDs/secrets, you can **re-run the installer** to rewrite `/etc/sudomatic.env` and refresh units:

```bash
sudo ./installer.py update --restart
```

---

## Tips

* If users are being skipped, check:

  * `REALM` spelling (matches Proxmox exactly)
  * `ALLOWED_UPN_DOMAINS` includes the user’s domain
  * Graph permissions include **Application** `User.Read.All`
* If sudo isn’t granted, ensure script **ownership/perms** are strict (`root:root`, `0700`)—the security gate refuses sudo otherwise.
