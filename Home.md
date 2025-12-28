# Entramox Reconciler

*Turning realms into real users, one sudo at a time.*

**Entramox Reconciler** keeps **Proxmox VE local users** in sync with an **OIDC / Entra ID realm**.
It creates and maintains Unix accounts, manages group and sudo access idempotently, and safely retires leavers without breaking production hosts.

Built to be boring, predictable, and safe to run on a schedule.

Repository:
👉 [https://github.com/deannreid/EntramoxReconciler](https://github.com/deannreid/EntramoxReconciler)

---

## What it does

* Reads **PVE realm users** such as `user@domain.com@SSOREALM`
* Maps **UPN to Unix usernames** in a deterministic, configurable way
* Creates local users with home directories and shells
* Sets a **random password** and forces expiry on first login
* Idempotently manages Unix groups
* Writes per-user **sudoers files**, validated with `visudo`
* Handles leavers safely

  * Immediately locks accounts
  * Deletes users and home directories after a grace period
* Optional **Microsoft Graph enforcement**

  * Enforces strict **UPN membership** in Entra groups
  * If Graph is unavailable, Entramox Reconciler **fails open** and makes no changes for that run
* Uses pinned binaries, lockfiles, and integrity checks to avoid foot-guns
* Logs everything to `/var/log/entramoxreconciler/` for SIEM ingestion

---

## Quick start

```bash
# First-time installation
sudo ./installer.py install

# View service logs
journalctl -u entramoxreconciler.service

# Update later
sudo ./installer.py update

# Update and restart service
sudo ./installer.py update --restart
```

Entramox Reconciler installs as a **systemd oneshot service** with a **timer**.
It is designed to run periodically, not as a long-running daemon.

---

## Entra ID and Microsoft Graph (summary)

Entramox Reconciler can optionally enforce user membership using Microsoft Graph.

### Required application permissions

* `GroupMember.Read.All`
* `User.Read.All`

### Optional

* `Member.Read.Hidden`
  Required only if your Entra group hides membership

### Delegated permissions (optional)

Useful for interactive testing or Graph Explorer. Not required for the service itself.

* `email`
* `openid`
* `profile`

Credentials are stored in `/etc/entramoxreconciler.env`, or you can re-run the installer to regenerate them safely.

---

## Safety model (high level)

Entramox Reconciler is intentionally defensive:

* Must run as `root`
* Script ownership and permissions are enforced
* Uses a checksum-verified runner before execution
* Refuses to write sudoers if integrity checks fail
* Never touches reserved system accounts
* Graph enforcement is **fail-open**, not fail-closed

This makes it safe to schedule without locking yourself out of hosts.

---

## Where next?

* **[Entra Setup](https://github.com/deannreid/EntramoxReconciler/wiki/2.-Entra-Setup)**
  App registration, permissions, and consent

* **[Installation](https://github.com/deannreid/EntramoxReconciler/wiki/3.-Installation)**
  Service, timer, logrotate, filesystem layout
  
* **[Configuration](https://github.com/deannreid/EntramoxReconciler/wiki/4-Configuration)**
  Realm mapping, sudo behaviour, Graph enforcement, filters
  
* **[Troubleshooting](https://github.com/deannreid/EntramoxReconciler/wiki/4-Troubleshooting)**
  Graph fail-open behaviour, UPN issues, env loading problems
  
* **[Requirements](https://github.com/deannreid/EntramoxReconciler/wiki/1-Requirements)**
  Supported platforms and dependencies
