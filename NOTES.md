From the README: qboot is a simple, minimal x86 firmware that can boot Linux under QEMU.
It cuts QEMU startup time by replacing the BIOS and using fw_cfg's fast DMA interface.
Build it with `meson build && ninja -C build` to get a 64K build/bios.bin, used via `qemu-kvm -bios bios.bin`.
200
