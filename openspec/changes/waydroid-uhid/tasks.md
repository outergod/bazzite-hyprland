## 1. Image files

- [x] 1.1 Add `system_files/usr/lib/modules-load.d/waydroid-uhid.conf` containing `uhid`, with a comment pointing to this change (design.md D1). Build the image and verify the file is present at `/usr/lib/modules-load.d/waydroid-uhid.conf` in it
- [x] 1.2 Add `system_files/usr/lib/udev/rules.d/70-waydroid-uhid.rules` with the rule from design.md D2 and a comment on GID 3011 and the ordering before `71-logi-ffb-uhid.rules`, and `system_files/usr/lib/sysusers.d/waydroid-uhid.conf` creating the `android-uhid` group with GID 3011. Verify inside the built image that, after `systemd-sysusers` has run, `getent group 3011` shows `android-uhid` and `udevadm verify` passes on the rule, and that `bootc container lint` passes

## 2. Host verification

- [ ] 2.1 Deploy the image and reboot with the hand-made `/etc/modules-load.d/uhid.conf` still present. Verify `lsmod | grep -w uhid` lists the module and `stat -c '%A %u:%g' /dev/uhid` shows group 3011 and mode `crw-rw-rw-` (the Logitech rule's mode). Also verify `getent group 3011` shows `android-uhid`. If the node's group is still 0, check `journalctl -b -u systemd-sysusers -u systemd-udevd` for why the group or the rule wasn't applied before going on
- [ ] 2.2 Remove `/etc/modules-load.d/uhid.conf` and reboot. Verify the same `lsmod` and `stat` output as in 2.1, now with no file under `/etc/modules-load.d` mentioning uhid
- [ ] 2.3 Start Waydroid and run `scrcpy -s <IP>:5555 --gamepad=uhid --no-audio --start-app=com.kakaogames.gdts`. Verify no `EACCES` from `UhidManager` and that the game responds to the controller
