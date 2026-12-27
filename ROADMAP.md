# Roadmap: Plugin Manager

The list for the next revision. Add fixes and changes here as they come up; `HANDOFF.md` has the state they start from.

## Next version (3.0.2)

### Fixes
- [x] **The Manager stays on screen after something else restarts MPC** (seen on a Live III, 2026-12-26). Fixed on `feature/3.0.2`: the swap
  loop ends when its MPC is gone, unless the Manager's own APPLY or patch script is at work. Checked by the user on a Live III, 2026-12-27:
  closed after an outside restart, came back after APPLY.
- [ ] **Unchecked: the old Manager's add-in upgrade on a Gen1 MPC.** `pm-shim-start.sh` and `internal_root()` do not look in
  `/media/az01-internal`, where Gen1 MPCs keep internal storage. From reading the code only.

### Changes
- [x] **Filters: pick more than one** in a row (asked for after trying 3.0.1 on the Live III, 2026-12-26).
  - Done for Style, Tag and Developer on `feature/3.0.2` (suite run); Type, Sort, Source and A-Z stay single. Tried by the user on a Live III (3.11.0.12), 2026-12-27: updated from inside a test copy of 3.0.1 (update list and zip read from the device), multi-select works.
- [x] **Downloads, likes and Works for me on Apps and Controllers cards** (asked 2026-12-27). The signals service and website changes were
  published 2026-12-27. Manager side checked by the user on a Live III the same day.
- [x] **Controller scripts with a helper** (mpc-vst-plugins#1996, `catalog-devices.json`): host tests only; try one on a device before a release.

### Seen, no fix planned
- Force on 3.11: screen blanks about 10 s, then back to MPC: dropped by the maintainer, 2026-12-27.
- SynthyBoy offers an update that never clears: dropped by the maintainer, 2026-12-27.
- Launcher tile would not start on the Live III with a large project loaded: MPC's forked child was killed ("inadequate hugepage pool") before the tile's script ran. Restarting MPC cleared it. Cause of the memory use not found; affects any launcher tile.

## Shipped in 3.0.1
USB stick and SD card installs (confirmed by the reporter), more than 256 installed plugins, every filter on one screen, the new closed-source
warning.

## Not tested
- The Manager on a Force on MPC OS 3.11. Gen1 hardware: only the USB install, by a user report.
- Writing a real USB stick from the website's install guide.

## Later
- [ ] Rebuild the 3.9.1 USB stick if it should carry 2.6.1 (check which version it has).
