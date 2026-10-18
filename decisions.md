# Decisions
 
The decisions behind the design, with the reasons for each. When a decision changes, add a new entry rather than editing the old one, so the history stays readable.
 
## Hostnames
 
2026-10-14
 
- Physical machines get box names from a maths and physics theme, so a machine keeps its name when its job changes.
- The data tier also gets a role name, `data`. Every config refers to `data`, so replacing the Pi means changing one line.
- VMs get role names, because a VM is rebuilt rather than moved, so its name always matches its job.
| Machine | Hostname | Role |
|---|---|---|
| ThinkPad T14 Gen 2 (a) | `abel` | Workbench: production compute |
| ThinkPad T14 Gen 2 (b) | `galois` | Lab |
| Raspberry Pi 5 | `hilbert`, role name `data` | Data tier |
| ThinkPad X250 | `cauchy` | Offsite backup |
| VM on abel | `apps` | Nextcloud and Redis |
| VM on abel | `sim` | Simulations |
 
## Subvolumes
 
2026-10-14
 
| Subvolume | What's in it | Can it be recreated? | Offsite? |
|---|---|---|---|
| `nextcloud` | Files, photos and Nextcloud's `config.php` | No | Yes |
| `postgres` | The live database: Nextcloud's file index, shares, calendar and contacts | Yes, from the dump | No: the dump covers it |
| `dumps` | A nightly export of the database, which restores on any PostgreSQL version | No | Yes |
| `git` | Bare repos: homelab, code, notes | Partly, from the laptop's copies | Yes |
| `vm-backups` | Proxmox's nightly copies of the VMs | Yes, from Git | No |
| `laptop-backups` | The laptop's Borg backups | No | Yes |
 
No subvolume for simulation output yet. Results can be recomputed, and runs take seconds. Add one when a run produces something worth keeping; creating a subvolume is one command.
 
## Addresses
 
2026-10-14
 
- Servers get static addresses set on the machine itself, not reservations on the hub. The addresses then live in config files in this repo, survive a VM being rebuilt with a new MAC address, and don't depend on the ISP's hub.
- Production machines share the block `192.168.1.8/29` (`.8`–`.15`). The Pi accepts NFS and PostgreSQL connections only from that block, in one rule.
- The lab sits in `.16`–`.31`, outside the block, so it can never match the Pi's rule. The lab is meant to be breakable, so it never touches the Pi.
- Infrastructure is `.2`–`.7`. Everything from `.2` to `.63` is outside the hub's DHCP pool, so the hub never hands those addresses out.
Each machine's address is in [network.md](network.md).
 
## Offsite
 
2026-10-14
 
The X250 lives at a trusted person's home in another building, a few kilometres away, so no monthly drive swap is needed.
 
## Secrets
 
2026-10-15
 
- Secrets are encrypted in place with SOPS, to an age key on the laptop, so configs and their secrets can both live in Git.
- gitleaks runs as a pre-commit hook. The hook lives in `.githooks/`, not `.git/hooks/`, so it's versioned and travels with the repo; each clone turns it on with `git config core.hooksPath .githooks`.
- The age secret key is backed up outside the homelab, because nothing in `secrets/` can be read without it.
How it all works is in [secrets.md](secrets.md).

2026-10-18

## Array

- Mount the whole array at /srv/array. One line in fstab and /mnt is for temporary mounts
- Every subvolvume is a direct child of the top level /srv/array/nextcloud and /srv/array/postgress, for example
- snapshots subvolume next to the others
- RAID1 for both data and metadata and mounted with noatime otherwise a time is recorded every time a filed is read, i.e. a write on every read.
- Compression off. Most things going here are already compressed

