## Why

Android games in Waydroid get the Steam Controller through scrcpy's `--gamepad=uhid`: scrcpy's server inside Android creates a virtual HID gamepad through `/dev/uhid`. Waydroid bind-mounts the host's `/dev/uhid` into the container, but on this image the node is only the boot-time placeholder (`crw------- root:root`), because the `uhid` module isn't loaded. Android's `shell` user (in the `uhid` group, GID 3011) gets `EACCES`. That failure happens before the kernel would load the module on demand, so the module never loads. After a manual `modprobe uhid` the node became usable and the gamepad worked. The module load is currently a hand-made `/etc/modules-load.d/uhid.conf`, which is state outside the image.

## What Changes

- The image loads the `uhid` module at boot.
- The image's own udev rule gives `/dev/uhid` to GID 3011 (Android's `uhid` group) with mode `0660`, so Waydroid's Android can use it whether or not another package's rule grants more. The image creates a host group with GID 3011 (`android-uhid`) so udev accepts that GID.
- Bazzite's existing `71-logi-ffb-uhid.rules` (mode `0666`, from `logitech-trueforce`) keeps working and still decides the mode when it's present. (Bazzite 45.20261125 dropped that package, so the node is now `0660`.)
- Once a host runs the new image, the hand-made `/etc/modules-load.d/uhid.conf` is removed.

Non-goals:
- Anything inside Waydroid or Android, and the launcher itself. Those are user-level and live in home-manager (`guardian-tales-launcher` change there).
- Tightening Bazzite's `0666` for the Logitech wheel proxy.
- `/dev/uinput` for Android. scrcpy doesn't need it.

## Capabilities

### New Capabilities
- `waydroid`: host-side support the image provides for Waydroid's Android container, starting with virtual HID devices through `/dev/uhid`.

### Modified Capabilities

## Impact

- `system_files/usr/lib/modules-load.d/waydroid-uhid.conf`, `system_files/usr/lib/udev/rules.d/70-waydroid-uhid.rules` and `system_files/usr/lib/sysusers.d/waydroid-uhid.conf` (all new), copied by `build.sh` like the other system files.
- A new host group, `android-uhid` (GID 3011), with no members. udev needs it to accept the GID.
- No new packages, no build step changes.
- The module is loaded on every boot, Waydroid or not. It's small and creates no devices until something opens `/dev/uhid`.
- This is kernel and udev configuration, not desktop userland, so it doesn't conflict with `desktop-session`'s "Desktop userland is not part of the image".
