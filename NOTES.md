qboot is a minimal x86 firmware (BIOS replacement) for QEMU that can boot Linux directly (summarized from README).
It cuts VM startup time by skipping legacy BIOS work and loading via fw_cfg's DMA interface.
Build it with `meson build && ninja -C build` to get a 64K `build/bios.bin`, then pass it to QEMU with `-bios`.
000
