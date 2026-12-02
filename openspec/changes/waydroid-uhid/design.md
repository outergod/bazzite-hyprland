## Context

See proposal.md for why. Facts found on the host (Bazzite 45, Waydroid 1.6.3, LineageOS 20 / Android 13 image) that shape the approach:

- Waydroid's LXC config bind-mounts `/dev/uhid` from the host (`tools/helpers/lxc.py`, "Necessary device nodes for adb"). The container has no ID mapping: inside Android the node shows the host's owner and group numbers unchanged.
- Without the module loaded, `/dev/uhid` is the static placeholder from `modules.devname`, `crw------- root:root`. Opening it would load the module on demand, but the permission check fails first for a non-root opener.
- Android's `shell` user is `uid=2000` with supplementary groups including `3011(uhid)`. Android's `ueventd.rc` wants `/dev/uhid 0660 uhid uhid`, but `ueventd` only manages nodes it creates, not the bind-mounted one.
- Bazzite ships `/usr/lib/udev/rules.d/71-logi-ffb-uhid.rules` (package `logitech-trueforce`) with `KERNEL=="uhid", MODE="0666"`. It only applies when the module loads, which it normally never does. Bazzite 45.20261125 dropped `logitech-trueforce`, so from then on our rule alone decides the node's mode (`0660`).
- Host SELinux is enforcing. Android's processes run as `container_runtime_t`, and that domain didn't stop the access once the file permissions allowed it. Android's own SELinux is disabled.
- A manual `modprobe uhid` while Waydroid ran gave `crw-rw-rw- 3011:3011`: the Logitech rule set the mode, and Android's `ueventd` saw the add event and changed the owner. scrcpy's UHID gamepad then worked.

## Goals / Non-Goals

**Goals:**
- `/dev/uhid` works for Android from boot, with nothing in `/etc`.
- The image says explicitly who needs the node, instead of relying on an unrelated package's rule.

**Non-Goals:**
- Changing the mode Bazzite's Logitech rule chooses.
- Loading the module only when Waydroid starts.

## Decisions

### D1: Load `uhid` at boot through `/usr/lib/modules-load.d`

`system_files/usr/lib/modules-load.d/waydroid-uhid.conf` containing `uhid`.

- Loading the module creates the real misc device, so udev applies the rules to it during boot, before Waydroid starts. That's the state verified by hand.
- **Alternatives rejected:**
  - Only a udev `static_node=uhid` rule that fixes the placeholder's permissions and lets the first open load the module: it depends on on-demand loading triggered from inside the container, which hasn't been tested, and leaves the node's permissions to two separate udev paths.
  - Loading it from a Waydroid unit drop-in: it couples the image to Waydroid's unit names, and the module is cheap enough to load always.

### D2: A rule of the image's own sets group 3011 and mode `0660`

`system_files/usr/lib/udev/rules.d/70-waydroid-uhid.rules`:

```
KERNEL=="uhid", SUBSYSTEM=="misc", GROUP="3011", MODE="0660"
```

- GID 3011 is Android's `uhid` group. Waydroid shares IDs with the host, so the number is what Android checks.
- udev drops a `GROUP` it can't resolve, even a numeric one (`udevadm verify`: "Failed to resolve group '3011', ignoring: Unknown group"). So the image also creates a host group with that number, `system_files/usr/lib/sysusers.d/waydroid-uhid.conf`: `g android-uhid 3011`. GID 3011 is free on Bazzite 45. `systemd-udevd.service` is ordered after `systemd-sysusers.service`, so the group exists when udev loads the rules. No host user is a member.
- Ordered before `71-logi-ffb-uhid.rules`: where that rule exists, its later `MODE="0666"` overrides ours and the group stays 3011 (Spec: Existing uhid users keep their access). Without it, only root and Android's `uhid` group can open the node. No host user is in GID 3011.
- **Alternatives rejected:**
  - Relying on the Logitech rule alone: it works today, but Waydroid would break silently if Bazzite drops or changes `logitech-trueforce`.
  - `MODE="0666"` in our rule: grants every host process virtual-keyboard injection for a need that only Android has.
  - `TAG+="uaccess"`: gives the logged-in host user access, which is the wrong user. Android's `shell` is UID 2000.
  - Setting the group with `RUN+="chgrp 3011 $devnode"` instead of a host group: works around udev's check rather than satisfying it.

## Risks / Trade-offs

- **udev doesn't accept a numeric `GROUP` without a host group of that number.** Confirmed in the built image (systemd 262). → The `android-uhid` sysusers group (D2). If the group went missing, the node would keep `root` as its group with mode `0660`, and scrcpy would get `EACCES` again. Since Bazzite 45.20261125 no Logitech `0666` rule masks that. Task 1.2 runs `udevadm verify` and task 2.1 checks the group after a reboot.
- **udev deprecates device ownership by non-system groups.** systemd 262's `udevadm verify` warns that GID 3011 "is not a system group" (Fedora's system range ends at 999) and that support "will be removed in the future". Android fixes the number, so the group can't move into that range. → Today it works. If a later systemd stops applying the group, scrcpy's UHID gamepad fails with `EACCES` again; `udevadm verify` on the rule, and the group in `stat -c '%g' /dev/uhid`, show it first. Check after systemd upgrades. Fallback then: `RUN+="chgrp 3011 $devnode"` (rejected in D2 while udev still accepts the group).
- **A future host user or group takes GID 3011.** → sysusers won't create `android-uhid` and logs a conflict, and the node's group belongs to that other group. Unlikely on a personal desktop; check `getent group 3011` if `/dev/uhid` shows an unexpected group name.
- **Android's `ueventd` changes the owner when it sees uhid events while running.** It chowns the shared node to `3011:3011`. Harmless, since mode and group stay usable, and it logs `Cannot set 'u:object_r:uhid_device:s0' SELinux label` on the host. That noise is expected.
- **A later Bazzite release loads uhid or ships its own rule.** → Our files become redundant but don't conflict. Check on base image bumps and remove them if Bazzite covers both.

## Migration Plan

1. Build and deploy the image, then reboot into it while `/etc/modules-load.d/uhid.conf` still exists.
2. Check `lsmod | grep -w uhid` and `stat -c '%A %g' /dev/uhid` (group 3011).
3. Remove `/etc/modules-load.d/uhid.conf`, reboot, and check again. Run scrcpy with `--gamepad=uhid` against Waydroid; the game responds to the controller.

Rollback: boot the previous deployment and put `/etc/modules-load.d/uhid.conf` back.
