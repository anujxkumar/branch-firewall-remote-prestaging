# Install-day cutover at the final site

## Before the visit
- [ ] Final WAN details from the ISP **confirmed in writing**: static IP, mask, gateway, DNS
- [ ] Physical access confirmed with the site contact (date, time, who lets you in)
- [ ] HQ, AWS and branch peers ready to update (change approved)
- [ ] Config backup of the staged unit

## On site
1. Rack and cable: WAN1 → ISP handoff, LAN → switch uplink, AP → switch.
2. Set the WAN:
   ~~~
   config system interface
       edit "wan1"
           set mode static
           set ip <WAN_IP> <WAN_MASK>
       next
   end
   config router static
       edit 0
           set gateway <ISP_GW>
           set device "wan1"
       next
   end
   ~~~
3. Internet check: `execute ping 1.1.1.1`, `execute ping fortiguard.com`.
4. Update the peers:
   - HQ firewall: IKE gateway peer address → new WAN IP
   - AWS: create a **new customer gateway** with the new IP and swap the VPN connection to it (customer gateway IPs can't be edited); update the tunnel config from the new download
   - Other branches: remote-gw → new WAN IP
5. Bring up the tunnels (`set status up` on the tunnel interfaces) and run the test matrix from [paloalto-fortigate-aws-s2s-vpn](https://github.com/anujxkumar/paloalto-fortigate-aws-s2s-vpn).
6. AP: confirm adoption, SSIDs broadcasting, clients on the right VLANs.
7. Users: one test from each VLAN/SSID.
8. Back up the final config and record it with the site documentation (IPs, VPN peers, port map, admin accounts).
