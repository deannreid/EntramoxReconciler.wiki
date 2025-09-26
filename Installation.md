# Installation

This page gets **Sudomatic 5000** running as a systemd service + timer.
The **installer creates `/etc/sudomatic.env` for you**

---

## 1) Get the code

```bash
# choose a home
sudo mkdir -p /opt/sudomatic
cd /opt/sudomatic

# clone or copy your repo here
sudo git clone https://github.com/deannreid/Sudomatic5000.git .
```

> Not using git? Just copy `sudomatic5000.py` and `installer.py` into `/tmp/sudomatic`.

---

## 2) Install with the helper (creates env file)

```bash
cd /opt/sudomatic
sudo ./installer.py install
```

What this does:

* Installs `sudomatic5000.py` with strict root-only perms.
* **Creates `/etc/sudomatic.env`** and populates it (you’ll be prompted or it will read your inputs).
* Creates `sudomatic.service` and `sudomatic.timer`, pointing the service at `/etc/sudomatic.env`.
* Sets up log dir + logrotate.

> To change credentials or the target group later, **re-run the installer** (`install` or `update`) or edit `/etc/sudomatic.env` and restart the service.

---

## 3) Start & enable

```bash
# start the service once now
sudo systemctl start sudomatic.service

# enable the timer (runs every ~30 minutes)
sudo systemctl enable --now sudomatic.timer
```

Check status/logs:

```bash
systemctl status sudomatic.service
journalctl -u sudomatic.service -n 100 --no-pager
journalctl -u sudomatic.service -f
```

Log file (rotated): `/var/log/sudomatic5000/thelog.log`

---

## 4) Update later

```bash
# drop in a new sudomatic5000.py or pull changes, then:
sudo ./installer.py update

# optionally restart right after:
sudo ./installer.py update --restart
```

---

## 5) Manual test (optional)

Run once in the foreground to sanity-check:

```bash
# preserves env if you ad-hoc export GRAPH_ACCESS_TOKEN, etc.
sudo -E python3 /opt/sudomatic/sudomatic5000.py
```

Expected:

* Realm users detected from Proxmox
* Created/unlocked users, group/sudo changes
* If Graph configured: UPN summary
  *(If Graph errors or permissions are missing, Sudomatic **fails-open** — no user add/remove/lock that run.)*

---

## 6) Uninstall (if needed)

If your installer supports it:

```bash
sudo ./installer.py uninstall
```

Manual cleanup:

```bash
sudo systemctl disable --now sudomatic.timer sudomatic.service
sudo rm -f /etc/systemd/system/sudomatic.service /etc/systemd/system/sudomatic.timer
sudo systemctl daemon-reload

sudo rm -f /etc/logrotate.d/sudomatic5000
sudo rm -f /etc/sudomatic.env
sudo rm -rf /var/lib/sudomatic5000 /var/log/sudomatic5000
sudo rm -rf /opt/sudomatic
```

---

### Notes

* Re-run the **installer** any time to (re)write the service, timer, and `/etc/sudomatic.env`.
* For Entra permissions, see the **Entra Setup** page.
