# Sudomatic 5000

*Turning realms into real users, one sudo at a time.*

Sudomatic keeps your Proxmox VE node’s local users in sync with an OpenID/Entra realm. It creates/updates Unix accounts, (optionally) grants sudo, and retires leavers safely.

## What it does

* Reads **PVE realm users** (e.g. `user@domain.com@SSOREALM`).
* Maps **UPN → Unix username** (configurable).
* Creates users (home + shell), sets a **random password**, and forces reset on first login.
* Idempotently adds groups and writes **sudoers** (validated with `visudo`).
* Leavers: **lock** immediately → **delete after 24h**.
* Optional **Microsoft Graph enforcement** (strict **UPN** membership). If Graph fails: **fail-open** (no user changes this run).
* Logs to `/var/log/sudomatic5000/thelog.log`; lockfile + pinned binaries for safety.

## Quick start

```bash
# First-time installation (deploys script, checker, service, timer)
sudo ./installer.py install

# View service logs
journalctl -u sudomatic.service

# Update later (optionally restart)
sudo ./installer.py update
sudo ./installer.py update --restart
```

## Entra / Graph (summary)

* **Application permissions (required):** `GroupMember.Read.All`, `User.Read.All`
* **Optional (if group is hidden):** `Member.Read.Hidden`
* **Delegated (optional for interactive sign-in/testing):** `email`, `openid`, `profile`
* Provide creds via **`/etc/sudomatic.env`** *or* re-run the installer to (re)write the service env.

## Where next?

* **[Installation](https://github.com/deannreid/SUDOmatic5000/wiki/3.-Installation)** – service, timer, logrotate, env file
* **[Configuration](https://github.com/deannreid/SUDOmatic5000/wiki/4-Configuration)** – tweakables (realm, mapping, sudo, Graph)
* **[Entra Setup](https://github.com/deannreid/SUDOmatic5000/wiki/2.-Entra-Setup)** – app registration & permissions
* **[Troubleshooting](https://github.com/deannreid/SUDOmatic5000/wiki/4-Troubleshooting)** – Graph fail-open, UPN nulls, env not loaded
* **[Requirements](https://github.com/deannreid/SUDOmatic5000/wiki/1-Requirements)** – platform & dependencies
