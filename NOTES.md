Per the README, qboot is a minimal x86 firmware for QEMU that can boot a Linux kernel directly.
It cuts VM startup time by skipping most BIOS work (about 150 ms saved) and loading through fw_cfg's DMA interface.
Build it with `meson build && ninja -C build` to get a 64K `build/bios.bin`, then pass it to QEMU with `-bios`.
200
