# rcraid-dkms-arch

## Before you consider using it...

**WARNING:** The vanilla CachyOS kernel comes with the AHCI driver **built-in**, and it conflicts with this one, and there is NO WAY, short of compiling a custom kernel, to make this driver work!

**WARNING:** As with other DKMS driven kernel modules, the EAC kernel will refuse to load this module, rendering your Linux installation on the RAID drive unbootable.

Fork of original repo: https://github.com/FritzOnFire/rcraid-dkms-arch , with changes from https://github.com/Linux123123/rcraid-dkms-cachyos

Changes in this fork:
- add Linux 7.0 patch support
- fix repeat `makepkg` builds by recreating patched source tree
- **builds only on CachyOS kernels**

# Prerequites
- DKMS
- **Current/matching** linux kernel headers available - likely `linux-cachyos-headers` or `linux-cachyos-lts-headers`
- The AMD RAID driver zip file itself, available from...
  - https://www.amd.com/en/support/downloads/previous-drivers.html/chipsets/am4/x370.html , or
  - https://archive.org/details/raid_linux_driver_8_01_00_039_public

