# Troubleshooting

Quick fixes for the most common Entramox Reconciler issues.

If something looks wrong, start by running the script once in the foreground using the same environment the service uses (systemd loads `/etc/entramoxreconciler.env` for you, your shell does not).

## Run once in the foreground (recommended)

Option A: source the env file explicitly (simple and reliable)

```bash
set -a
source /etc/entramoxreconciler.env
set +a
sudo -E python3 /usr/local/sbin/entramoxreconciler.py
````

Option B: run under systemd with the env file (closest to the service)

```bash
sudo systemd-run --pty \
  --property=EnvironmentFile=/etc/entramoxreconciler.env \
  python3 /usr/local/sbin/entramoxreconciler.py
```

Tail service logs:

```bash
journalctl -u entramoxreconciler.service -f
```

---

## Fast checklist

* OK Running on a Proxmox host (or nested host) and `/usr/bin/pvesh` exists
* OK Python 3.10+
* OK Installed script owned by root:root and `chmod 700`
* OK `/etc/entramoxreconciler.env` present, `chmod 600`, and referenced by the service unit
* OK Outbound HTTPS to `login.microsoftonline.com` and `graph.microsoft.com` (if using Graph)
* OK Log dir exists: `/var/log/entramoxreconciler` (and logrotate if configured)
* OK Timer is enabled and firing

---

## Common symptoms and fixes

### "Graph: creds missing" / token unavailable

Cause: Env vars not loaded by systemd or not set.

Fix:

```bash
systemctl show entramoxreconciler.service -p EnvironmentFiles -p Environment
# Should list /etc/entramoxreconciler.env
sudo systemctl daemon-reload && sudo systemctl restart entramoxreconciler.service
```

Ensure `/etc/entramoxreconciler.env` contains the required values for your selected auth mode.

If using application tokens (recommended for systemd service):

```ini
ENTR_TENANT_ID='...'
ENTR_CLNT_ID='...'
ENTR_CLNT_SEC_ENC='fernet:...'
ENTR_CLNT_SEC=''   # should be blank
AUTH_MODE='application'
```

If using access token mode (testing only):

```ini
GRAPH_ACCESS_TOKEN='eyJ...'
AUTH_MODE='access'
```

Note: Entramox Reconciler encrypts the client secret at install time. Do not paste a cleartext secret into the env file unless you understand the tradeoff (you will bypass the "no cleartext secret at rest" protection).

---

### Graph 403 / Authorization_RequestDenied

Cause: Missing Application permission or admin consent.

Fix: In Entra App registration -> API permissions (Application):

* Add `GroupMember.Read.All` and `User.Read.All` (and `Member.Read.Hidden` if needed)
* Click Grant admin consent

Re-run. If `GRAPH_FAIL_OPEN=true`, Entramox will fail-open and avoid risky lock/delete actions until fixed.

---

### UPNs are null (members skipped)

Cause: App token lacks `User.Read.All` (Application), or the API returns non-user objects without UPN.

Fix:

* Ensure `User.Read.All` (Application) is granted and admin consented
* Ensure you are querying the user view (the script should request `microsoft.graph.user` and select `userPrincipalName`)

Also confirm your domain allow-list is not filtering everything:

```ini
ALLOWED_UPN_DOMAINS='example.com sub.example.com'  # empty means allow all
```

---

### "Graph failed; no user changes this run (fail-open)"

Cause: Graph network/HTTP error, permission issue, timeout, etc.

Behaviour: With fail-open enabled, Entramox does not lock/delete users on that run and avoids making risky changes based on incomplete data.

Fix: Resolve Graph permissions/connectivity and wait for the next timer run.

---

### "visudo validation failed" when granting sudo

Cause: Generated sudoers snippet invalid or permissions are wrong.

Fix:

```bash
sudo visudo -cf /etc/sudoers.d/<your-snippet-file>
sudo ls -l /etc/sudoers.d/
# Files must be mode 0440 and owned root:root
```

Entramox should write atomically and refuse to install broken sudoers content.

---

### Sudo never granted (standard user only)

Cause: GRANT_SUDO disabled, user not in allow-list, or security checks blocked changes.

Fix:

* Confirm config:

```ini
GRANT_SUDO='true'
SUDO_NOPASSWD='false'
```

* Check logs for a reason (allow-list mismatch, reserved user, security check refusal).

---

### "Insecure permissions" / "Script must be owned by root"

Cause: Installed script or env file is not root-only.

Fix:

```bash
sudo chown root:root /usr/local/sbin/entramoxreconciler.py
sudo chmod 700 /usr/local/sbin/entramoxreconciler.py

sudo chown root:root /etc/entramoxreconciler.env
sudo chmod 600 /etc/entramoxreconciler.env
```

---

### "binary not found: <key> -> None"

Cause: Pinned binary map is missing an entry or the path differs on your OS.

Fix: Add the missing tool and correct path in the BIN map, then re-run.

---

### Realm users not detected / list empty

Cause: Wrong REALM name or Proxmox has no users for that realm.

Fix:

```bash
sudo /usr/bin/pvesh get /access/users --output-format json | jq '.[].userid' | grep '@YOURREALM'
```

Update `REALM` to match exactly (case-sensitive).

---

### Users constantly "re-added" or "re-sudoed"

Cause: State mismatch, config churn, or older versions logging idempotent actions as changes.

Fix:

* Check state file (if used):

```bash
sudo ls -la /var/lib/entramoxreconciler
sudo jq . /var/lib/entramoxreconciler/state.json
```

* Confirm the timer is not running overlapping executions.

---

### Users never delete after 24h

Cause: Timer not running, clock skew, or state timestamps not advancing.

Fix:

```bash
systemctl status entramoxreconciler.timer
journalctl -u entramoxreconciler.timer --since "2 hours ago"
timedatectl
```

---

### Lockfile busy / script runs overlapping

Cause: Previous run still active or timer too aggressive.

Fix:

```bash
ps aux | grep entramoxreconciler.py
journalctl -u entramoxreconciler.service -n 80 --no-pager
```

---

### Environment file ignored

Cause: Unit not referencing the env file or file permissions are unsafe.

Fix:

```bash
systemctl cat entramoxreconciler.service | sed -n '1,160p'
# Ensure you see:
# EnvironmentFile=-/etc/entramoxreconciler.env

sudo chmod 600 /etc/entramoxreconciler.env
sudo chown root:root /etc/entramoxreconciler.env
sudo systemctl daemon-reload && sudo systemctl restart entramoxreconciler.service
```

---

### Integrity checker blocks execution (checksum mismatch)

Cause: The integrity checker detected script tampering or a stale expected hash after updates.

Fix:

* If you updated via installer/update, it should regenerate the checker automatically.
* If you modified the installed script manually, the checker will refuse to run it.

Correct path: pull latest from GitHub and run the installer update so hashes are recalculated.

```bash
cd /opt/entramox
sudo git pull
sudo ./installer.py update --restart
```

Do not disable integrity checks in production.

---

## Graph debugging tips

Verify token type (application vs delegated) by inspecting JWT claims.

Example (prints payload for ACCESS_TOKEN):

```bash
python3 - <<'PY'
import os, json, base64
tok=os.environ.get("ACCESS_TOKEN","").split(".")
if len(tok) < 2:
    raise SystemExit("ACCESS_TOKEN not set or not JWT")
p=tok[1] + "=="
print(json.dumps(json.loads(base64.urlsafe_b64decode(p)), indent=2))
PY
```

Look for:

* `roles` = application token
* `scp` = delegated token

Query Graph similarly to the service (strict UPN view):

```bash
curl -sS -H "Authorization: Bearer $ACCESS_TOKEN" -H "Accept: application/json" \
 "https://graph.microsoft.com/v1.0/groups/$ENTRA_ALLUSERS_GROUP_ID/members/microsoft.graph.user?\$select=id,displayName,userPrincipalName&\$top=999" \
 | jq -r '.value[] | select(.userPrincipalName!=null) | .userPrincipalName'
```

Hidden membership: add `Member.Read.Hidden` (Application) and grant admin consent.

---

## Still stuck?

Gather:

* OS and Proxmox version
* A redacted log snippet from journald:

```bash
journalctl -u entramoxreconciler.service -n 250 --no-pager
```

* Output of:

```bash
systemctl status entramoxreconciler.timer
systemctl cat entramoxreconciler.service
ls -l /etc/entramoxreconciler.env /usr/local/sbin/entramoxreconciler.py
```

Entramox Reconciler will fail-open rather than make risky changes. Once the root cause is fixed, the next run will reconcile normally.