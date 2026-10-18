 hilbert: drives

Four Samsung 870 EVO SSDs on the Radxa Penta SATA HAT, in one btrfs RAID1 array. Slot 1 is the slot nearest the Pi's USB-C port.

| Slot | Port | Label | Serial | Size | Firmware | SMART baseline | Notes |
|---|---|---|---|---|---|---|---|
| 1 | `ata-1` | 254X | S75CNX0Y120254X | 1TB | SVT03B6Q | [smart-254X.txt](smart-baseline/smart-254X.txt) | |
| 2 | `ata-2` | 802J | S6PYNL0Y402802J | 500GB | SVT02B6Q | [smart-500gb-802J.txt](smart-baseline/smart-802J.txt) | The slot's activity light is dead |
| 3 | `ata-3` | 803D | S6PYNL0Y402803D | 500GB | SVT02B6Q | [smart--500gb-803D.txt](smart-baseline/smart-803D.txt) | |
| 4 | `ata-4` | 232T | S74ZNX0XA02232T | 1TB | SVT03B6Q | [smart-232T.txt](smart-baseline/smart-232T.txt) | |

## Names

- `sda`–`sdd` are assigned at each boot and can change. Ports and serials don't.
- Configs refer to drives by their `/dev/disk/by-id/` names, which contain the serial.
- The label is the serial's last four characters, written on each drive.

## How the mapping was established

2026-10-18:

- 254X was seen in slot 1.
- Reading from 803D lit slot 3's activity light.
- 802J is in slot 2 by elimination, since its light is dead.

To re-check ports, run `ls -l /dev/disk/by-path/ /dev/disk/by-id/`. Each port and each serial points to an `sdX` name; match them on that name.

## What to watch

- The two 500GB drives have consecutive serials, so they're from the same batch, and drives from one batch tend to fail close together. They're on firmware SVT02B6Q, which has a history of failures in some batches.
- The 1TB drives are on SVT03B6Q, which uses different flash.
- On every drive, compare these SMART attributes with the baseline:
  - 5, 179, 183 and 187 are 0 at baseline. Any rise is an early warning.
  - 252 is undocumented. It reads 2 and 4 on the 500GB drives and 0 on the 1TB drives. Watch whether it moves.
- Temperature: the highest recorded so far is 61°C, on 803D. Samsung's limit is 70°C.
- Labels written on the drives: not yet.
