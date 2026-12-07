# New site build with remote pre-staging

> **Use this when:** a new branch firewall (and AP/switch) must be configured before it reaches site, using a non-technical person's location for power and internet.
> **Platforms:** FortiGate (any), Ruckus/Meraki AP  ·  **Effort:** 4–8 h remote + shipping  ·  **Risk:** Low–Medium

## Repository contents
| Path | What it is |
|---|---|
| [`configs/branch-site-template.conf`](configs/branch-site-template.conf) | FortiGate branch baseline with placeholders: admin hardening, LAN/DHCP, DNS/NTP, logging, tunnels pre-built but down |
| [`docs/helper-photo-guide.md`](docs/helper-photo-guide.md) | One-page guide for the non-technical person hosting the device (write it, add photos, send it) |
| [`docs/forticloud-remote-access.md`](docs/forticloud-remote-access.md) | Registering the unit to FortiGate Cloud so you can manage it with zero inbound ports |
| [`docs/install-day-cutover.md`](docs/install-day-cutover.md) | On-site steps: final WAN IP, peer updates on HQ/AWS/branches, tests |
| [`docs/status-email-templates.md`](docs/status-email-templates.md) | Short status updates for dependencies (site access, shipping, ISP) |
| [`templates/site-handover-template.md`](templates/site-handover-template.md) | Handover document |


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
1. Ship or hand the device to the staging contact with a **one-page photo guide**: which cable goes to which port.
2. Connect **WAN1 → staging router LAN**. The FortiGate gets DHCP on WAN1 (`set mode dhcp`).
3. Confirm outbound internet: `execute ping 8.8.8.8`, then register to FortiCloud.
4. Upgrade firmware to the target release **first**, before any configuration.
5. Build the configuration from the site template (LAN, DHCP scopes and reservations, policies, SSL VPN, tunnels disabled).
6. If an AP is staged too: connect it to the FortiGate LAN, reserve its IP and adopt it on its controller.
7. Take a config backup, label the device and ship it.

---

## 5. Validation & testing (at staging)
| Check | Command / method |
|---|---|
| WAN has a DHCP lease and internet | `get system interface physical`, `execute ping` |
| Firmware at target | `get system status` |
| AP online and adopted | Controller dashboard |
| Configuration backup stored | Backup file in the project folder |

On site, use the test matrix from [01-multi-site-s2s-vpn](https://github.com/kumarxanuj/paloalto-fortigate-aws-s2s-vpn#5-validation--testing).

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

## 9. Handover
See [`templates/site-handover-template.md`](templates/site-handover-template.md).
