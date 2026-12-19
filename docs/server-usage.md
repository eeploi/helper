# Server usage

```bash
sudo eeploi-helper server-usage
```

```json
{"disks":{"state":"ok","disks":[
  {"mount":"/","total":40000000000,"used":10000000000,"free":28000000000,"inodes_used":120000,"inodes_free":2500000},
  {"mount":"/boot/efi","total":109422592,"used":6291456,"free":103131136,"inodes_used":null,"inodes_free":null}]},
 "memory":{"state":"ok","total":4000526336,"used":1030926336,"available":2969600000},
 "swap":{"state":"ok","total":2147479552,"used":1048576,"available":2146430976}}
```

How full the server is, in bytes. It reads only: no `du`, no lock, nothing written, so it answers within a second.

- **Disks:** each local filesystem of a disk type (`df -l -t`: ext2, ext3, ext4, xfs, btrfs, zfs, vfat; never a loop device, so no tmpfs, overlay, snap or FUSE mount), with its mount, `total`, `used`, `free` (what `df` calls available: the reserved blocks are left out) and inodes used and free (`null` on a filesystem without inodes, such as the EFI partition or ZFS). A mount with a byte that isn't printable ASCII is left out; `df` itself shows a control character as `?`. When `df` fails or takes more than 5 seconds, the state is `unknown` and the list empty.
- **Memory and swap:** from `/proc/meminfo`. Memory: `MemTotal`, `MemAvailable`, and used is the total less what is available. Swap: `SwapTotal`, `SwapFree`; a server without swap shows zeros. A value it can't read: `unknown` and `null`.

Exit `0`: the usage, whatever it could read. `64`: refused (an argument).
