# Troubleshooting

Quick fixes for the most common Sudomatic 5000 issues. If you get stuck, run the script once in the foreground to see live messages:

```bash
sudo -E python3 /opt/sudomatic/sudomatic5000.py
```

Tail service logs:

```bash
journalctl -u sudomatic.service -f
```

---

## Fast checklist

* ✅ On a **Proxmox host** (or nested host) and `/usr/bin/pvesh` exists
* ✅ Python **3.10+**
* ✅ Script owned by **root:root** and `chmod 700`
* ✅ `/etc/sudomatic.env` present, `chmod 600`, **EnvironmentFile** is set in the unit
* ✅ Outbound HTTPS to `login.microsoftonline.com` and `graph.microsoft.com` (if using Graph)
* ✅ Log: `/var/log/sudomatic5000/thelog.log` (rotated)

---

## Common symptoms & fixes

### “Graph: creds missing” / token unavailable

**Cause:** Env vars not loaded by systemd or not set.
**Fix:**

```bash
systemctl show sudomatic.service -p EnvironmentFiles -p Environment
# Should list /etc/sudomatic.env
sudo systemctl daemon-reload && sudo systemctl restart sudomatic.service
```

Ensure `/etc/sudomatic.env` contains:

```
ENTR_TENANT_ID=...
ENTR_CLNT_ID=...
ENTR_CLNT_SEC=...
ENTR_SUPERUSR_ID=...
```

*Tip:* Use `sudo -E` when testing a user token: `export GRAPH_ACCESS_TOKEN=...; sudo -E python3 ...`

---

### Graph 403 / `Authorization_RequestDenied`

**Cause:** Missing **Application** permission or admin consent.
**Fix:** In Entra **App registration → API permissions** (Application):

* Add `GroupMember.Read.All` and `User.Read.All` (and `Member.Read.Hidden` if needed)
* Click **Grant admin consent**.
  Re-run. Script will **fail-open** (no user changes) until fixed.

---

### UPNs are `null` (members skipped)

**Cause:** App token lacks **User.Read.All (Application)**, or the group returns members without UPN.
**Fix:** Add **User.Read.All (Application)** + consent.
Also confirm your **domain allow-list**:

```python
ALLOWED_UPN_DOMAINS = {"yourdomain.com"}  # not {"",""}
```

If the domain set is wrong, all UPNs will be filtered out.

---

### “Graph failed; no user changes this run (fail-open)”

**Cause:** Any Graph network/HTTP error, or permission issue.
**Behavior:** Sudomatic **does not** add/remove/lock in that run; it relies on Proxmox-only.
**Fix:** Resolve Graph issue (permissions/connectivity). The next run will enforce.

---

### “visudo validation failed” when granting sudo

**Cause:** Generated sudoers snippet not valid or file permissions wrong.
**Fix:**

```bash
sudo visudo -cf /etc/sudoers.d/pve_realm-<user>.tmp   # validate
sudo ls -l /etc/sudoers.d/ | grep pve_realm-
# Files must be mode 0440 and owned root:root
```

Script writes atomically and won’t install a broken file—fix and re-run.

---

### Sudo never granted (standard user only)

**Cause:** Security gate: `fncScriptSecurityCheck()` missing/failed or script perms unsafe.
**Fix:** Ensure the script exists with strict perms:

```bash
sudo chown root:root /opt/sudomatic/sudomatic5000.py
sudo chmod 700 /opt/sudomatic/sudomatic5000.py
```

Do **not** remove the security check; otherwise sudo is refused by design.

---

### “Insecure permissions … chmod 700” / “Script must be owned by root”

**Cause:** Script not owned by root or has group/other access.
**Fix:**

```bash
sudo chown root:root /opt/sudomatic/sudomatic5000.py
sudo chmod 700 /opt/sudomatic/sudomatic5000.py
```

---

### “binary not found: <key> -> None”

**Cause:** Pinned binary map `BIN{}` missing an entry.
**Fix:** Add the missing tool and correct path. For example, if groups are created:

```python
BIN = {
  "groupadd": "/usr/sbin/groupadd",
  # …existing entries…
}
```

Then call via `fncRun("groupadd", [name])`.

---

### Realm users not detected / list empty

**Cause:** Wrong `REALM` name or Proxmox has no enabled users for that realm.
**Fix:**

```bash
sudo /usr/bin/pvesh get /access/users --output-format json | jq '.[].userid' | grep '@SSOREALM'
```

Update `REALM` to match exactly (case-sensitive), or enable users in Proxmox.

---

### User constantly “re-added” or “re-sudoed”

**Cause:** Old state or group mapping changed; or earlier versions re-logged idempotent actions.
**Fix:** Current code is idempotent. Check logs for “already correct; no change”.
To reset state (carefully):

```bash
sudo systemctl stop sudomatic.service
sudo jq . /var/lib/sudomatic5000/pve_oidc_sync/state.json
# Optionally move state file aside and re-run once
```

---

### Users never delete after 24h

**Cause:** Service not running periodically; system clock skew; state timestamp not advancing.
**Fix:**

```bash
systemctl status sudomatic.timer
journalctl -u sudomatic.timer --since "2 hours ago"
timedatectl            # ensure NTP is synced
```

Check `disabled` timestamps in `state.json`. The run interval must continue during the grace window.

---

### “Refusing to manage reserved username”

**Cause:** UPN mapping collides with **RESERVED_USERS** (e.g., `useronly` mode → “daemon”).
**Fix:** Switch mapping:

```python
USERNAME_MODE = "upn_concat"      # e.g., user_domain_com
USERNAME_SEPARATOR = "_"
```

Or adjust your realm naming to avoid collisions.

---

### Lockfile busy / script runs overlapping

**Cause:** Previous run still active or timer too aggressive.
**Fix:** Ensure only one run at a time:

```bash
ps aux | grep sudomatic5000.py
journalctl -u sudomatic.service -n 50 --no-pager
```

Timer default (~30 min) is safe; don’t reduce too far.

---

### Environment file ignored

**Cause:** Unit not referencing `/etc/sudomatic.env` or bad file perms.
**Fix:**

```bash
sudo systemctl edit sudomatic.service
# Ensure:
[Service]
EnvironmentFile=/etc/sudomatic.env

sudo chmod 600 /etc/sudomatic.env
sudo chown root:root /etc/sudomatic.env
sudo systemctl daemon-reload && sudo systemctl restart sudomatic.service
```

---

## Graph debugging tips

* Verify **token type** (delegated vs application):

```bash
python3 - <<'PY'
import os, json, base64
t=os.environ.get('ACCESS_TOKEN','').split('.')[1]+'=='
print(json.dumps(json.loads(base64.urlsafe_b64decode(t)), indent=2))
PY
```

Look for `roles` (Application) or `scp` (Delegated).

* cURL like the script (strict UPN view):

```bash
curl -sS -H "Authorization: Bearer $ACCESS_TOKEN" -H "Accept: application/json" \
 "https://graph.microsoft.com/v1.0/groups/$ENTR_SUPERUSR_ID/members/microsoft.graph.user?\$select=id,displayName,userPrincipalName&\$top=999" \
 | jq -r '.value[] | select(.userPrincipalName!=null) | .userPrincipalName'
```

* Hidden membership? Add `Member.Read.Hidden (Application)` and consent.

---

## Still stuck?

* Check Proxmox users: `pvesh get /access/users --output-format json | jq '.[].userid'`
* Confirm pinned binary paths exist (see `BIN` in your script).
* Open an issue with:

  * OS / Proxmox version
  * A redacted snippet from `/var/log/sudomatic5000/thelog.log`
  * Output of the quick checks above

Sudomatic will **fail-open** rather than make risky changes—once the root cause is fixed, the next run will reconcile normally.
