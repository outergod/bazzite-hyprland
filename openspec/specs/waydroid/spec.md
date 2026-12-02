# waydroid Specification

## Purpose

Host-side support the image provides for Waydroid's Android container, so Android tools can use kernel facilities that Waydroid passes through from the host.

## Requirements

### Requirement: Android in Waydroid can create virtual HID devices
The image SHALL load the `uhid` kernel module at boot and SHALL make `/dev/uhid` readable and writable for GID 3011, the `uhid` group Android's `shell` user belongs to, without any local configuration on the host.

#### Scenario: After a reboot
- **WHEN** the host boots the image and no one has run `modprobe` or added files under `/etc`
- **THEN** the `uhid` module is loaded, and `/dev/uhid` is readable and writable for GID 3011

#### Scenario: Gamepad through scrcpy
- **WHEN** Waydroid is running and scrcpy connects to it with `--gamepad=uhid` while a controller is connected
- **THEN** scrcpy's server opens `/dev/uhid` inside Android without a permission error, and Android lists the virtual gamepad as an input device

### Requirement: Existing uhid users keep their access
The image's `/dev/uhid` configuration SHALL NOT narrow the access other image packages grant on the node.

#### Scenario: Bazzite's Logitech rule present
- **WHEN** the base image ships a udev rule that sets `/dev/uhid` to mode `0666`
- **THEN** the node ends up with mode `0666` and group 3011, so both the host user and Android can open it
