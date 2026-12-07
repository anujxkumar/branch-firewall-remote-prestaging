# Manage the staged FortiGate remotely with FortiGate Cloud

Why: no inbound ports, no access to the helper's router, works behind any NAT.

## Before shipping to the staging location
1. Register the unit's serial number in **FortiCare** (support.fortinet.com) under the MSP account.
2. Add the device to **FortiGate Cloud** with the same account (Inventory → import by serial / key).
3. Optionally do zero-touch provisioning: assign a FortiManager or a FortiGate Cloud template to the serial.

## Once the helper plugs it in
4. The FortiGate gets DHCP on WAN1 and calls home. It shows as **Online** in FortiGate Cloud within a few minutes.
5. Open **Management → remote access** (Cloud management), or use FortiGate Cloud's GUI proxy to reach the device.
6. Upgrade the firmware first, then apply [`../configs/branch-site-template.conf`](../configs/branch-site-template.conf).

## If it doesn't come online
| Symptom | Check (ask the helper for a photo) |
|---|---|
| No lights | Power adapter seated, wall socket works |
| WAN1 link light off | Blue cable in WAN1 and in a **LAN** port of the router (not the router's WAN) |
| Link on, still offline | Router has DHCP? Some ISP routers need the device allowed; captive portals block it |

## Alternatives
- Temporary IPsec from the staging FortiGate back to HQ (needs a known HQ IP; FortiGate initiates).
- Temporary port-forward on the helper's router (avoid: needs their router password and opens a port).
