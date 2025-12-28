# OS Support Matrix

> Run **Entramox Reconciler** **where `pvesh` exists**.  
> That is normally the **Proxmox VE host**, but if you are running a **nested lab**
> (Proxmox inside a VM or LXC), it will work there too.  
> *Yes, guests and containers are “supported”.. but only if they are themselves Proxmox hosts.*  
> (Labs, CI, demos - fair enough 🙂)

## Support table

| Platform | Base / Version | Support | Notes |
|--------|---------------|---------|-------|
| Proxmox VE 9.x | Debian 13 (Trixie) | ✅ | Primary target (newest); fully tested. |
| Proxmox VE 8.x | Debian 12 (Bookworm) | ✅ | Fully tested and recommended. |
| Proxmox VE 7.x | Debian 11 (Bullseye) | ❗ | Legacy / limited support. Works, but no new fixes guaranteed. |
| Proxmox VE 6.x | Debian 10 (Buster) | ❌ | EOL; not supported. |
| Debian 13 (Trixie) | Proxmox host OS | ✅* | Supported when it is the Proxmox host (i.e. `pvesh` present). |
| Debian 12 (Bookworm) | Proxmox host OS | ✅* | Supported when it is the Proxmox host (i.e. `pvesh` present). |
| Debian 11 (Bullseye) | Proxmox host OS | ❗* | Legacy / limited support; consider upgrading. |
| Ubuntu 22.04 / 24.04 | Bare metal | ❌ | No `pvesh`; run Entramox Reconciler on the Proxmox host instead. |
| RHEL / Rocky / Alma 8–9 | Bare metal | ❌ | Not a Proxmox platform. |
| Proxmox VM / LXC guest | - | ✅** | Only supported if the guest itself is running Proxmox (nested). |

**Legend**

* ✅ Supported  
* ❗ Legacy / limited support  
* ❌ Not supported  

\* Debian 12/13 (and Debian 11 with ❗) are supported **only when used as the Proxmox host OS**
(where `pvesh` exists).  

\** Guests and containers are supported **only in nested-Proxmox scenarios**.  
If your guest is not a Proxmox host, Entramox Reconciler cannot do anything useful.

---

## Why this nuance?

Entramox Reconciler discovers realm users via Proxmox’s API helper **`pvesh`**.  
No `pvesh`, no sync.

That is why the **Proxmox host**, or a **nested Proxmox host** in lab environments,
is the correct and supported place to run it.
