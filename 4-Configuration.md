# Configuration

Tune how **Entramox Reconciler** maps Proxmox realm users to Unix accounts, manages groups and sudo, and optionally enforces Microsoft Entra (Graph) group membership.

---

## Where configuration lives

### Primary configuration (environment file)

**Path:** `/etc/entramoxreconciler.env`

* This file is created and maintained by the installer
* It is loaded by systemd using `EnvironmentFile=`
* **Any value defined here overrides all in-code defaults**
* File permissions are enforced as `0600 root:root`

You should treat this file as the **authoritative runtime configuration**.

### Code defaults (fallbacks only)

**File:** `entramoxreconciler.py`

* Defaults live near the top of the file (Tweakers / defaults section)
* These values are used **only if the env variable is not present**
* In normal operation, you should not need to edit the code

After changing configuration, restart the service:

```bash
sudo systemctl restart entramoxreconciler.service
```

---

## Important integrity note (read this before editing code)

Entramox Reconciler enforces **runtime integrity** using a checker script.

* The installed Python script is verified using a **SHA256 checksum**
* This checksum is captured during `installer.py install` or `installer.py update`
* The systemd service **will refuse to run** if the checksum does not match

### What this means in practice

* **Editing `/usr/local/sbin/entramoxreconciler.py` directly will break execution**
* The service will fail with a checksum mismatch until the hash is refreshed

### If you modify the code

If you intentionally change the code:

1. Pull or copy the updated version from GitHub
2. Run the installer update to recalculate the checksum

```bash
cd /opt/EntramoxReconciler
sudo ./installer.py update
```

This regenerates the checker script with the new expected hash.

> This is deliberate. It prevents silent tampering, partial edits, or accidental drift from breaking production behaviour.

---

## Quick reference (env-driven configuration)

Most behaviour is controlled via `/etc/entramoxreconciler.env`.

Example:

```ini
# --------------------
# Core runtime
# --------------------
REALM='SSO_REALM_NAME'                 # Must match Proxmox realm exactly
DEFAULT_SHELL='/bin/bash'              # Shell for newly created users

ALLOWED_UPN_DOMAINS='example.com sub.example.com'
                                       # Space or comma separated
                                       # Empty = allow all domains

# --------------------
# Groups and sudo
# --------------------
GRANT_SUDO='false'                     # true | false
SUDO_NOPASSWD='false'                  # true | false

# --------------------
# Microsoft Graph enforcement (optional)
# --------------------
GRAPH_ENFORCE='true'                   # true | false
GRAPH_FAIL_OPEN='true'                 # true = do not lock/delete on Graph errors

ENTRA_ALLUSERS_GROUP_ID='xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
ENTRA_ALLUSERSERS_PVE_ROLE='PVEUser'

ENTRA_SUPERADMIN_GROUP_ID='yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy'
ENTRA_SUPERADMIN_PVE_ROLE='PVEAdmin'
SUPERADMIN_GROUP_AUTO_SUDO='true'

# Optional additional role mappings (JSON)
ENTRA_ROLE_MAP='[{"group":"guid","pve_role":"PVEAuditor"}]'

# --------------------
# Graph authentication (application mode)
# --------------------
AUTH_MODE='application'
ENTR_TENANT_ID='tenant-guid'
ENTR_CLNT_ID='app-client-guid'
ENTR_CLNT_SEC=''                       # always blank
ENTR_CLNT_SEC_ENC='fernet:ENCRYPTED_BLOB'
```

> Values that accept multiple entries (`ALLOWED_UPN_DOMAINS`) support both space and comma separation.

---

## Core settings

### Realm and shell

* `REALM`
  Exact Proxmox realm name as shown by:

  ```bash
  pvesh get /access/users
  ```

* `DEFAULT_SHELL`
  Login shell assigned when a user is first created.

---

## Domain filtering

### `ALLOWED_UPN_DOMAINS`

Restricts which IdP users are considered valid.

* Empty value means **allow all domains**
* If set, only users whose `userPrincipalName` ends in one of the listed domains are processed

Example:

```ini
ALLOWED_UPN_DOMAINS='corp.example.com example.org'
```

---

## Sudo behaviour

### `GRANT_SUDO`

* When `true`, Entramox Reconciler creates per-user sudoers files
* Files are written to `/etc/sudoers.d/`
* Each file is validated with `visudo -cf` before being applied

### `SUDO_NOPASSWD`

* When `true`, sudo is passwordless
* When `false`, standard sudo password prompting applies

---

## Microsoft Graph enforcement (optional)

Graph enforcement allows Entramox Reconciler to strictly enforce membership based on Entra ID groups.

### Key controls

* `GRAPH_ENFORCE`
  Enables Graph-based enforcement

* `GRAPH_FAIL_OPEN`
  Controls safety behaviour if Graph fails:

  * `true`: no users are locked or deleted for this run
  * `false`: Graph failure is treated as authoritative

Fail-open is strongly recommended.

---

## Group to role mapping

### Baseline group

* `ENTRA_ALLUSERS_GROUP_ID`
* `ENTRA_ALLUSERS_PVE_ROLE`

This defines the default role for all synced users.

### Super admin group

* `ENTRA_SUPERADMIN_GROUP_ID`
* `ENTRA_SUPERADMIN_PVE_ROLE`
* `SUPERADMIN_GROUP_AUTO_SUDO`

This group does **not** replace baseline access. It layers on top.

### Additional mappings

`ENTRA_ROLE_MAP` accepts JSON:

```ini
ENTRA_ROLE_MAP='[
  {"group":"guid-1","pve_role":"PVEAuditor"},
  {"group":"guid-2","pve_role":"PVESysAdmin"}
]'
```

---

## Graph authentication modes

### Application credentials (recommended)

Used for unattended service operation.

```ini
AUTH_MODE='application'
ENTR_TENANT_ID='...'
ENTR_CLNT_ID='...'
ENTR_CLNT_SEC_ENC='fernet:...'
```

Important notes:

* The installer encrypts the client secret
* `ENTR_CLNT_SEC` is always blank at rest
* Manually editing the secret bypasses encryption and weakens defenses
* To change the secret, re-run the installer

### Delegated token (testing only)

```ini
AUTH_MODE='access'
GRAPH_ACCESS_TOKEN='eyJ...'
```

* Short-lived
* Not suitable for timers or automation
* Intended only for manual testing

---

## Precedence and safety model

1. Environment file values always win
2. Code defaults are used only if env vars are missing
3. Integrity checker validates:

   * Script checksum
   * Env file ownership and permissions
   * Key file ownership and permissions
4. Graph failures default to fail-open unless explicitly disabled

---

## After changes

Always restart the service after modifying configuration:

```bash
sudo systemctl restart entramoxreconciler.service
```