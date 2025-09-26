<html><body>
<!--StartFragment--><html><head></head><body><h1>OS Support Matrix</h1>
<blockquote>
<p>Run Sudomatic <strong>where <code>pvesh</code> exists</strong>. That’s normally the <strong>Proxmox VE host</strong> — but if you’re doing a <strong>nested lab</strong> (Proxmox inside a VM/LXC), it’ll work there too.<br>
<em>Yes, guests/containers are “supported”… but why are you running Proxmox inside a VM?</em> (Labs, CI, demos — fair enough. 🙂)</p>
</blockquote>
<h2>Support table</h2>

Platform | Base / Version | Support | Notes
-- | -- | -- | --
Proxmox VE 9.x | Debian 13 (Trixie) | ✅ | Primary target (newest); fully tested.
Proxmox VE 8.x | Debian 12 (Bookworm) | ✅ | Fully tested and recommended.
Proxmox VE 7.x | Debian 11 (Bullseye) | ❗ | Legacy/limited support. Works, but no new fixes are guaranteed.
Proxmox VE 6.x | Debian 10 (Buster) | ❌ | EOL; not supported.
Debian 13 (Trixie) | Proxmox host OS | ✅* | Supported when it’s the Proxmox host (i.e., pvesh present).
Debian 12 (Bookworm) | Proxmox host OS | ✅* | Supported when it’s the Proxmox host (i.e., pvesh present).
Debian 11 (Bullseye) | Proxmox host OS | ❗* | Legacy/limited support; consider upgrading.
Ubuntu 22.04 / 24.04 | Bare metal | ❌ | No pvesh; run on the Proxmox host instead.
RHEL / Rocky / Alma 8–9 | Bare metal | ❌ | Not a Proxmox platform.
Proxmox VM/LXC guest | — | ✅** | Works only if that guest is itself running Proxmox (nested). Otherwise pointless (no pvesh).


<p><strong>Legend:</strong> ✅ Supported ❗ Legacy/limited support ❌ Not supported<br>
* Debian 12/13 (and 11 with ❗) are supported <strong>when used as the Proxmox host OS</strong> (where <code>pvesh</code> exists).<br>
** Guests/containers are “supported” <strong>only in nested-Proxmox scenarios</strong>. If your guest isn’t a Proxmox host, Sudomatic can’t do anything useful.</p>
<hr>
<h2>Why this nuance?</h2>
<p>Sudomatic discovers realm users via Proxmox’s API helper <strong><code>pvesh</code></strong>. No <code>pvesh</code>, no sync. That’s why the <strong>host</strong> (or a <strong>nested host</strong>) is the right place to run it.</p>

</html>