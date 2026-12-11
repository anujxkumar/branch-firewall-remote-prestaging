# New site build with remote pre-staging

> **Use this when:** a new branch firewall (and AP/switch) must be configured before it reaches site, using a non-technical person's location for power and internet.
> **Platforms:** FortiGate (any), Ruckus/Meraki AP  ·  **Effort:** 4–8 h remote + shipping  ·  **Risk:** Low–Medium

> [!NOTE]
> **In plain words:** Setting up a firewall for a new branch office is easier before it gets there. This guide gets the box online at a temporary spot (any office, even someone's home), configures everything remotely, then ships it. On install day someone just plugs it in and you check that it works.
>
> **Who it helps:** IT teams opening branch sites without sending an engineer.  
> **What you end up with:** A fully configured firewall (and Wi-Fi) that works the moment it's plugged in on site.  
> **Real-world size:** 4–8 hours of remote work, plus shipping.

**At a glance**

```mermaid
flowchart LR
  A["Engineer at<br/>office or home"] --> B["New firewall<br/>staged on bench"]
  B --> C["Config: WAN, LAN,<br/>VPN, policies"]
  C --> D["Ship to branch"]
  D --> E["Local plugs in<br/>WAN + LAN"]
  E --> F["Tunnel up,<br/>remote checks"]
```

## Contents
- [Repository contents](#repository-contents)
- [1. Overview & scope](#1-overview--scope)
- [2. Review / discovery](#2-review--discovery)
- [3. Planning](#3-planning)
- [4. Deployment / configuration](#4-deployment--configuration)
- [5. Validation & testing (at staging)](#5-validation--testing-at-staging)
- [6. Rollback](#6-rollback)
- [7. Findings & exceptions](#7-findings--exceptions)
- [8. Lessons learned](#8-lessons-learned)
- [References](#references)

## Repository contents
| Path | What it is |
|---|---|
| [`configs/branch-site-template.conf`](configs/branch-site-template.conf) | FortiGate branch baseline with placeholders: admin hardening, LAN/DHCP, DNS/NTP, logging, tunnels pre-built but down |
| [`docs/helper-photo-guide.md`](docs/helper-photo-guide.md) | One-page guide for the non-technical person hosting the device (write it, add photos, send it) |
| [`docs/forticloud-remote-access.md`](docs/forticloud-remote-access.md) | Registering the unit to FortiGate Cloud so you can manage it with zero inbound ports |
| [`docs/install-day-cutover.md`](docs/install-day-cutover.md) | On-site steps: final WAN IP, peer updates on HQ/AWS/branches, tests |
| [`docs/status-email-templates.md`](docs/status-email-templates.md) | Short status updates for dependencies (site access, shipping, ISP) |

---

## 1. Overview & scope
Get the device online at a **staging location** (someone's office or home), reach it remotely, build the full configuration, then ship it to site so install day is "plug in and verify".

---

## 2. Review / discovery
| Question | Why it matters |
|---|---|
| Will the final site's WAN be **static or dynamic**? | AWS and HQ tunnels need a known peer IP. With a dynamic WAN you need DDNS + FQDN peers, or a dial-up design |
| Who controls physical access to the final site, and when? | Drives the install date; avoid shipping before access is confirmed |
| What's at the staging location: router with DHCP, free LAN port, laptop? | Decides how the device gets internet |
| Is the staging contact technical? | Instructions must be photo-level simple |
| Does the AP need to be pre-staged too? | Ship both to the same place and adopt the AP behind the firewall |

---

## 3. Planning

### Staging topology
```
[Staging router/ISP] ──(LAN port)── WAN1 [New FortiGate] LAN ── laptop (optional)
                                        │
                                  remote mgmt via
                              FortiCloud / temporary
                              port-forward / VPN
```

### Remote management options (pick one)
1. **FortiCloud / FortiGate Cloud** registration: zero inbound ports needed. *(Preferred.)*
2. A temporary IPsec tunnel from the staging FortiGate back to HQ.
3. A temporary port-forward on the staging router (avoid; needs the router password).

### Final cutover plan
- Build everything that does **not** depend on the final WAN IP (LANs, DHCP, policies, SSL VPN, AP SSIDs).
- Build the tunnels with **placeholder** peer IPs, and set the status to down.
- On site: set the WAN IP, update the peer IPs on HQ, AWS (customer gateway) and the other branches, then bring the tunnels up.

---

## 4. Deployment / configuration
### Step 1 – Prepare the helper
Send the device to the staging contact with a **one-page photo guide** (which cable goes to which port, what the lights should look like). Template: [`docs/helper-photo-guide.md`](docs/helper-photo-guide.md). Keep everyone updated with [`docs/status-email-templates.md`](docs/status-email-templates.md).

### Step 2 – WAN on DHCP at the staging location
The helper connects **WAN1 → staging router LAN** (and power). If you can reach the console or the helper can plug in a laptop, make sure WAN1 is on DHCP:
```
config system interface
    edit "wan1"
        set mode dhcp
        set allowaccess ping
    next
end
execute ping 8.8.8.8
```

### Step 3 – Remote management with zero inbound ports
Activate FortiGate Cloud (**Dashboard → Status → FortiGate Cloud widget → Activate**, with the FortiCare account the unit is registered to) and manage the unit from the cloud portal. Details and alternatives (temporary IPsec to HQ, port-forward) are in [`docs/forticloud-remote-access.md`](docs/forticloud-remote-access.md).

### Step 4 – Firmware first
Check the supported upgrade path (support.fortinet.com → Download → Firmware Images → Upgrade Path), then upgrade step by step **before** any configuration. Verify with `get system status` after each reboot.

### Step 5 – Build the site configuration
Fill in the placeholders in [`configs/branch-site-template.conf`](configs/branch-site-template.conf) (admin hardening, LAN/DHCP scopes and reservations, DNS/NTP, logging, policies, SSL VPN, tunnels pre-built with **placeholder peer IPs and `set status down`**). Paste it in the CLI, section by section, and check each section with `show`.

### Step 6 – Stage the AP (if any)
Connect the AP to the FortiGate LAN, reserve its IP in DHCP, adopt it on its controller (Ruckus/Meraki), apply the SSIDs and check it comes online.

### Step 7 – Back up, label, ship
```
execute backup config tftp <file> <tftp-server>      # or GUI: Admin → Configuration → Backup
```
Label the device with the site name and port map, then ship it.

### Step 8 – Install day
Follow [`docs/install-day-cutover.md`](docs/install-day-cutover.md): set the final WAN IP, update the peer IPs on HQ, AWS (customer gateway) and the other branches, bring the tunnels up, and run the tests.

---

## 5. Validation & testing (at staging)
| Check | Command / method |
|---|---|
| WAN has a DHCP lease and internet | `get system interface physical`, `execute ping` |
| Firmware at target | `get system status` |
| AP online and adopted | Controller dashboard |
| Configuration backup stored | Backup file in the project folder |

On site, use the test matrix from [paloalto-fortigate-aws-s2s-vpn](https://github.com/anujxkumar/paloalto-fortigate-aws-s2s-vpn#5-validation--testing).

---

## 6. Rollback
Factory reset (`execute factoryreset`) and restore the pre-staging backup. Nothing is live during staging.

---

## 7. Findings & exceptions
| # | Symptom | Root cause | Fix |
|---|---|---|---|
| F1 | The staging contact's laptop **lost Wi-Fi internet** when plugged into the firewall LAN | Windows preferred the wired NIC (lower metric), but the firewall had no internet yet because WAN1 wasn't connected | Connect WAN1 to the staging router as well, so the wired path has internet |
| F2 | Install date unknown; device ready | Physical access to the final site is controlled by a third party | Kept the device at staging; documented the dependency in the status email |
| F3 | AWS tunnel can't be pre-built properly | The final WAN IP was unknown (static or dynamic not confirmed) | Build with placeholders; confirm a static IP with the ISP before install |

---

## 8. Lessons learned
1. Ask "**static or dynamic WAN?**" on day one. It decides the VPN design.
2. Always give a non-technical helper **photos, not port names**.
3. Upgrade firmware before configuring, never after.
4. Ship firewall and AP **together** to the staging location to cut one shipping leg and one site visit.

---

## Symptoms and error messages this guide helps with

If you searched for one of these, you're in the right place:

- **How to configure a FortiGate before shipping it to a branch office**: Pre-staging at a helper's location.
- **Zero-touch FortiGate deployment with FortiGate Cloud**: Cloud key and template approach.
- **Non-technical person needs to plug in a firewall at a remote site**: Photo guide for helpers.
- **Cut over a branch firewall with minimal downtime**: Cutover checklist.

## References
**Fortinet**
- [FortiCare and FortiGate Cloud login (activating FortiGate Cloud)](https://docs.fortinet.com/document/fortigate/7.6.7/administration-guide/424878)
- [FortiGate Cloud administration guide](https://docs.fortinet.com/document/fortigate-cloud/26.2.0/administration-guide/925021)
- [Registering a FortiGate with FortiCare](https://docs.fortinet.com/document/fortigate/7.2.1/administration-guide/893081)
- [FortiOS 7.6 release notes: upgrade information and upgrade path](https://docs.fortinet.com/document/fortigate/7.6.3/fortios-release-notes/832438)
- [IKEv2 IPsec site-to-site VPN to an AWS VPN gateway](https://docs.fortinet.com/document/fortigate/7.6.6/administration-guide/31670)

**AWS**
- [Customer gateway options (changing the peer IP)](https://docs.aws.amazon.com/vpn/latest/s2svpn/cgw-options.html)
