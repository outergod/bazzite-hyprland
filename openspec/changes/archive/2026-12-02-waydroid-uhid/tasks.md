## 1. Image files

- [x] 1.1 Add `system_files/usr/lib/modules-load.d/waydroid-uhid.conf` containing `uhid`, with a comment pointing to this change (design.md D1). Build the image and verify the file is present at `/usr/lib/modules-load.d/waydroid-uhid.conf` in it
- [x] 1.2 Add `system_files/usr/lib/udev/rules.d/70-waydroid-uhid.rules` with the rule from design.md D2 and a comment on GID 3011 and the ordering before `71-logi-ffb-uhid.rules`, and `system_files/usr/lib/sysusers.d/waydroid-uhid.conf` creating the `android-uhid` group with GID 3011. Verify inside the built image that, after `systemd-sysusers` has run, `getent group 3011` shows `android-uhid` and `udevadm verify` passes on the rule, and that `bootc container lint` passes

## 2. Host verification

- [x] 2.1 Deploy the image and reboot with the hand-made `/etc/modules-load.d/uhid.conf` still present. Verify `lsmod | grep -w uhid` lists the module and `stat -c '%A %u:%g' /dev/uhid` shows group 3011 and mode `crw-rw-rw-` (the Logitech rule's mode). Also verify `getent group 3011` shows `android-uhid`. If the node's group is still 0, check `journalctl -b -u systemd-sysusers -u systemd-udevd` for why the group or the rule wasn't applied before going on
  - Result (2026-12-02, `latest.20261202-6c7a144`, Bazzite 45.20261125): `uhid` loaded by systemd-modules-load, sysusers created `android-uhid` (3011), `/dev/uhid` is `crw-rw---- 0:3011`. The mode is our rule's `0660`, not `0666`: this Bazzite release dropped `logitech-trueforce` and with it `71-logi-ffb-uhid.rules`. udev logs the expected non-system-group warning.
- [x] 2.2 Remove `/etc/modules-load.d/uhid.conf` and reboot. Verify the same `lsmod` and `stat` output as in 2.1, now with no file under `/etc/modules-load.d` mentioning uhid
  - Result (2026-12-02, same image): `/etc/modules-load.d/uhid.conf` removed, only `vhba.conf` left. After reboot systemd-modules-load inserted `uhid` from the image's file, `/dev/uhid` is `crw-rw---- 0:3011`, `getent group 3011` is `android-uhid`.
- [x] 2.3 Start Waydroid and run `scrcpy -s <IP>:5555 --gamepad=uhid --no-audio --start-app=com.kakaogames.gdts`. Verify no `EACCES` from `UhidManager` and that the game responds to the controller
  - Result (2026-12-02): the game responds to the controller. The kernel registered scrcpy's virtual gamepad (`Microsoft X-Box 360 Pad` under `/devices/virtual/misc/uhid/`), no `EACCES` in the logs. With Waydroid running, `/dev/uhid` stayed `crw-rw---- 0:3011`; Android's ueventd didn't chown it, and didn't need to, since group 3011 grants the access.
