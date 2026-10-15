# Network
 
- **Network:** `192.168.1.0/24` (netmask 255.255.255.0)
- **Gateway and DNS:** `192.168.1.1`, the hub
- **Hub's DHCP pool:** `.64`–`.251`, with 12-hour leases. The hub never hands out `.2`–`.63`, so static addresses go there.
## Ranges
 
| Range | Use |
|---|---|
| `.1` | The hub, fixed by the ISP |
| `.2`–`.7` | Infrastructure |
| `.8`–`.15` (`192.168.1.8/29`) | Production: the only addresses the Pi accepts NFS and PostgreSQL from |
| `.16`–`.31` | Lab |
| `.32`–`.63` | Spare |
 
## Machines
 
| Address | Name | What it is | Status |
|---|---|---|---|
| `.1` | hub | Utility Warehouse hub | Fixed by the ISP |
| `.2` | switch | Netgear GS305E | Planned; currently `.209` from the hub |
| `.3` | `hilbert` (`data`) | Raspberry Pi 5: data tier | Set in Phase 1 |
| `.8` | `abel` | Workbench: Proxmox host | Set in Phase 3 |
| `.9` | `apps` | VM: Nextcloud and Redis | Set in Phase 4 |
| `.10` | `sim` | VM: simulations | Set in Phase 6 |
| `.16` | `galois` | Lab: Proxmox host | Set in Phase 7 |
| `.17` | not named yet | The lab's OPNsense VM, home-network side | Set in Phase 7 |
 
The laptop and phone stay on DHCP. They reach the Pi over SSH, which the production block doesn't restrict.
 
Claude finished the response

