# nas-photo-backup 🏠

Automated photo backup from a home NAS to Google Drive, running in Docker.

## Why

Phone photos land on the NAS first; I wanted an off-site copy without paying for another cloud photo service or remembering to upload by hand.

## How it works

```
NAS photo folder (read-only mount)
        │
        ▼
   rclone sync  ──►  Google Drive (5 TB)
        ▲
   cron inside container, every 12 h
```

- **rclone** does the sync; the source folder is mounted **read-only** so the backup job can never delete originals
- Runs on a 12-hour schedule inside a Docker container on the NAS
- A proxy sidecar (mihomo) keeps the connection stable, pinned to a usable node: speed-test every 10 minutes, switch only if another node is >200 ms faster or the current one dies
- Manual pause during the day / resume at night to avoid competing with home bandwidth

## Notes

- First import of ~130 GB was verified file-by-file against the source before trusting the schedule
- Future additions are imported manually with count verification — automation is for the steady state, not for blind trust
- Keep local originals even after cloud backup: the cloud copy is a copy, not the archive
