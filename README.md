# homelab
 
A personal cloud and a lab, built from second-hand hardware. A Raspberry Pi 5 holds all the data. Two ThinkPads run Proxmox: one for services that have to keep working, one for experiments that are allowed to break. An old ThinkPad in another building keeps an encrypted offsite copy. Nothing is exposed to the internet; everything is reached over Tailscale.
 
The aim is a personal cloud that's reliable and boring, and an understanding of how the machines work all the way down. It's built in phases, and each phase ends with a failure drill that has to pass before the next one starts.
 
## Machines
 
| Machine | Hostname | Role | Runs |
|---|---|---|---|
| Raspberry Pi 5 with a Radxa Penta SATA HAT | `hilbert` | Data tier: holds all durable state | btrfs RAID1 over four SSDs, NFS, PostgreSQL, bare Git repos |
| ThinkPad T14 Gen 2 | `abel` | Workbench: production compute | Proxmox: an `apps` VM running Nextcloud and Redis in Docker, and a `sim` VM for simulations |
| ThinkPad T14 Gen 2 | `galois` | Lab: compute to break | Proxmox, on an isolated network behind an OPNsense VM |
| ThinkPad X250 | `cauchy` | Offsite backup, in another building | Minimal Debian, Borg in append-only mode, an outage alarm |
| Laptop and phone | | Clients | Tailscale, Nextcloud clients, DAVx5, Git, SSH |
 
## How it fits together
 
```
 laptop, phone
      │  Tailscale: no ports open on the router
      ▼
 abel: workbench (Proxmox, prod pool)   galois: lab (Proxmox)
   apps VM: Nextcloud, Redis              isolated network behind OPNsense:
   sim VM: simulations, JupyterLab        reaches the internet, no route home
      │  NFS and PostgreSQL, wired, production addresses only
      ▼
 hilbert: btrfs RAID1 over four SSDs
   NFS, PostgreSQL, bare Git repos
      ├── btrbk ──▶ USB drive (local copy)
      └── Borg ───▶ cauchy, in another building (encrypted, append-only)
```
 
- **Access.** Clients reach every service over Tailscale. Web interfaces are published with `tailscale serve`, which gives them real HTTPS certificates.
- **State.** The ThinkPads keep nothing that can't be rebuilt from this repo. Nextcloud's files and `config.php` live on the Pi over NFS, and its database lives in PostgreSQL on the Pi. If the workbench died, the loss would be time, not data.
- **Isolation.** The Pi accepts NFS and PostgreSQL connections only from production addresses. The lab can reach the internet but has no route to the Pi or anything else at home.
## Backups
 
Data is protected in four layers, and only the last two are backups.
 
| Layer | Where | Protects against | Doesn't protect against |
|---|---|---|---|
| RAID1 mirror | The Pi's SSDs | One drive dying | Anything else |
| Snapshots | The Pi's SSDs | Deleting or overwriting something by mistake | Losing the Pi |
| Local backup | A USB drive on the Pi | Losing the array: a dead HAT, corruption, a bad command | Fire, theft, flood |
| Offsite backup | The X250, in another building | Losing the house | Losing both buildings at once |
 
Each night the database is dumped and the Pi's data is snapshotted. btrbk copies the snapshots to the USB drive, and Borg sends them to the X250 over Tailscale, encrypted before they leave the Pi. The X250 is treated as untrusted: it never holds the keys, and append-only mode means even a compromised Pi can't erase its history. Proxmox also backs up the production VMs to the Pi each night; those copies are kept briefly and stay home, because the VMs can be rebuilt from Git.
 
## Rules
 
These rules are the architecture. Wherever possible the system enforces them, so they don't depend on remembering.
 
| Rule | How it's enforced |
|---|---|
| All durable state lives on the Pi; compute holds nothing that isn't in Git | The destroy-and-rebuild drill: a VM that can't be rebuilt from Git fails it |
| The lab can't touch production | The lab's isolated network behind an OPNsense VM, and the Pi only accepting NFS and PostgreSQL connections from production addresses |
| Production gets backed up automatically | Production VMs live in a Proxmox pool called `prod`, and the nightly backup job covers that pool |
| No experiments on the workbench host | Discipline: the one rule nothing enforces |
| New ideas are proved in the lab first | The same code from Git runs in the lab, then on the workbench |
| Nothing is exposed to the internet | Everything goes through Tailscale; no ports are opened on the router |
| RAID is not a backup | Separate copies on separate hardware, one of them in another building |
| Nothing is trusted until it's tested | Every phase ends with a drill, and the next phase waits until it passes |
| Everything is written down | This repo: configs, decision records and drill write-ups |
 
## This repo
 
The configuration for every machine, a record of each decision and a write-up of every drill. Secrets are encrypted in place with SOPS and age, and gitleaks checks every commit, so the repo is safe to publish. So far:
 
| Path | What's in it |
|---|---|
| [decisions.md](decisions.md) | The decisions behind the design, and why |
| [network.md](network.md) | Address ranges, and which machine has which address |
| [secrets.md](secrets.md) | How secrets are kept, and how to set up a new clone |
| `secrets/` | Secrets, encrypted with SOPS |
| `.sops.yaml` | Which age keys SOPS encrypts to |
| `.githooks/` | The pre-commit hook that runs gitleaks |
 

