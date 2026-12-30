# Map Btrfs files to devices

Find files whose extents overlap chunks mapped to selected devices in a mounted Btrfs filesystem. Use the list to plan a storage inspection or prioritize a backup.

[Python source](btrfs_map_devices.py) · [Run a sample](#run-a-sample) · [Read the results](#read-the-results) · [Security scanning](#security-scanning)

## Run a sample

Use Linux with Python 3 and Btrfs userspace tools. Confirm the mount and device IDs with `btrfs filesystem show`. The scanner needs permission to read the layout and file extents. Choose fresh report paths outside the scan tree.

```sh
python3 btrfs_map_devices.py --mount /mnt/pool --start-dir /mnt/pool/photos \
  --target-devid 4 --output matches.txt --errors errors.txt
```

Replace the example paths and ID. Repeat `--target-devid` to include more devices or use `--target-device` for a block device path. Omit `--start-dir` to walk from the mount point.

## Read the results

- Check the device IDs and range count printed at startup. A hit means a file overlaps a matching chunk. Replication and striping can place data on multiple devices.
- Compare matches with the error log and the count of inline or unmappable files. An empty list cannot rule out data on a device.
- The scanner samples extents with `logical-resolve` every 50,000 files by default. Adjust `--validate-every` for shorter runs. Keep the reports private because they contain filenames.

[Licence](LICENSE)

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. Public GitHub Actions workflows run these scans on changes and weekly, alongside any existing CodeQL workflow. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
