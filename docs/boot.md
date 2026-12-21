# qboot boot path

How qboot gets from CPU reset to a running Linux kernel. The image is a 64 KiB
flat binary because `flat.lds` spans `1024K - 64K` to `1024K`; `meson.build` just
`objcopy`s that into `bios.bin`. QEMU maps it at `0xf0000` and at `0xffff0000`.

## 1. Reset vector — `cstart.S`

The CPU starts in real mode at `0xfffffff0`. `flat.lds` puts the `.resetvector`
section there, and it is a single `jmp pm_entry`. `pm_entry` (in `.init`, the last
128 bytes of the image) zeroes the segment registers, sets `sp = 0x7c00`, clears CR0.CD/NW and sets
CR0.PE. It loads a GDT with flat code (`0x08`), flat data (`0x10`), 16-bit code at
`0xf0000` (`0x18`) and 16-bit data (`0x20`), then `ljmp $8, $0xffff0000` to the
image start, which is `main` (`.text.startup` is linked first).

## 2. BIOS stubs — `entry.S`

`entry.S` doesn't run at boot; it holds the `.code16gcc` handlers `main` installs:

- `bios_intfake`: the default for every vector. It sets CF and returns
- `bios_irq`: sends EOI to the PIC for IRQ vectors `0x08–0x0f` and `0x70–0x77`
- `bios_int10` / `bios_int15`: push a `struct biosregs` and call the C handlers
- `bios32_entry` / `pcibios_entry`: the 32-bit BIOS32 and PCI BIOS services

## 3. `main()` — `main.c`

1. `setup_hw()` (`hwsetup.c`) detects i440FX or Q35, programs the PAM registers
   so `0xc0000–0xfffff` is writable RAM, and copies ("shadows") the BIOS from
   `0xffff0000` down to `0xf0000`. It also sets up the PIC.
2. `ljmp $0x8, $1f` moves execution to the shadow copy in the F-segment.
   Globals become writable from here on.
3. `setup_mmconfig()` and `setup_pci()` set up PCIe ECAM and the PCI BARs.
4. `setup_idt()` fills the real-mode IVT at address 0 with the `entry.S` stubs.
5. `fw_cfg_setup()`, `extract_acpi()`, `extract_e820()`, `setup_mptable()` and
   `extract_smbios()` read tables from QEMU's fw_cfg and build the memory map.
6. `boot_from_fwcfg()`. If it returns, `panic()`.

## 4. Choosing a kernel format — `fw_cfg.c`

`boot_from_fwcfg()` reads the kernel, setup and initrd sizes from fw_cfg, then
loads the first 8 KiB of the setup header into `setup_addr` and calls
`parse_bzimage()`. A bzImage (`HdrS` at `0x202`) continues below. An ELF goes to
`boot_pvh_from_fw_cfg()`, which jumps to the PVH entry with `ebx = &start_info`.
Anything else goes to `boot_multiboot_from_fw_cfg()`.

## 5. Linux boot protocol — `linuxboot.c`

`parse_bzimage()` uses the protocol version to choose where the real-mode code,
command line and protected-mode kernel go: low (`0x90000`/`0x10000`) or high
(`0x10000`/`0x100000`). It caps `initrd_max` below `lowmem` and patches the
header with the cmdline pointer, loader type `0xB0`, `CAN_USE_HEAP` and the
initrd address and size. `boot_from_fwcfg()` then loads the rest of setup, the
kernel, the cmdline and the initrd.

`boot_bzimage()` far-jumps to selector `0x18` at `pm16_boot_linux`, with
`bx = setup_addr >> 4` and `dx = cmdline - setup - 16`. That trampoline loads
16-bit data segments, clears CR0 to return to real mode, sets every segment to
`bx` and `sp = dx`, then `lret`s to `(bx + 0x20):0`. That is the kernel's
real-mode entry, and Linux takes over from there.
