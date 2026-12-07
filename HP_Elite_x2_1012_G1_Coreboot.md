# Coreboot + Heads/LinuxBoot Port for the HP Elite x2 1012 G1

An open-source **Coreboot** firmware port (with both **Heads/LinuxBoot** and **SeaBIOS** payloads) for the **HP Elite x2 1012 G1** (motherboard `6050A2748801` / Meritage, Intel 6th Gen Skylake-Y + Sunrise Point-LP PCH).

This write-up documents the complete hardware bring-up—including **HP Sure Start coexistence**, **Intel Alpine Ridge (`DSL6340`) Thunderbolt 3 / USB 3.1 xHCI + Type-C HDMI initialization**, **Intel 8260 Wi-Fi/Bluetooth stabilization**, **passive-cooling boot thermal control**, and **clean ACPI S5 shutdown / warm reboot fixes**.

---

## Hardware Target Overview

| Component | Details |
|---|---|
| **Device / Board** | HP Elite x2 1012 G1 (`6050A2748801` / Meritage) |
| **CPU / SoC** | Intel Core m-series 6th Gen Skylake-Y (`CPUID 0x406E3`, HD Graphics 515 `8086:191e`) |
| **PCH** | Intel Sunrise Point-LP (`PMBASE 0x1800`, `TCOBASE 0x0400`, `MMCONFIG 0xE0000000`) |
| **Display** | 12.0" eDP `1920x1280` (Pipe A) + Type-C DisplayPort Alt-Mode (HDMI Out) |
| **Embedded Controller** | Nuvoton `NPCE586` (ACPI EC `0x62`/`0x66`, GPE `0x4E` on `GPP_E14`) |
| **Thunderbolt 3 / USB-C** | Intel `DSL6340` Alpine Ridge 2C (`00:1c.0` -> `01:00.0`..`15:00.0`) + TI `TPS65982` PD (`i2c-2 @ 0x48`) |
| **Wi-Fi / Bluetooth** | Intel Wireless-AC `8260` (`8086:24f3` at `16:00.0`) + Intel BT (`8087:0a2b` on USB `1-9`) |
| **SPI Flash Topology** | Dual-SPI: Primary 16 MB (`W25Q128.V`) + Security 8 MB (`W25Q64JV`, **untouched**) |

---

## What Works

- **Native Coreboot + Heads/LinuxBoot** multi-OS `kexec` engine (boots installed SSDs such as Kali/Lubuntu as well as Live USBs via `/live` and `casper`) and **SeaBIOS** build.
- **HP Sure Start Coexistence:** Boots cleanly while keeping the secondary 8 MB security SPI chip (`W25Q64JV`) completely unmodified.
- **Intel HD Graphics 515 (`1920x1280` eDP):** Native display init with `PLANE_CTL_A` rotation bits cleared and full `i915` acceleration.
- **Thunderbolt 3 & USB 3.1 xHCI (`DSL6340`):** Full PCIe hierarchy enumeration (`01:00.0` upstream bridge, `02:00.0`–`02:02.0` downstream bridges, `03:00.0` TB3 NHI, `15:00.0` USB 3.1 xHCI at 5 Gbps SuperSpeed `uas`) + Type-C HDMI Display Out + hotplug support.
- **Intel Wireless-AC 8260 & Bluetooth:** Fast ~9s initialization, continuous active mode stability, and fixed bus slot (`16:00.0`).
- **SATA SSD (`00:17.0`), PCH USB 3.0 (`00:14.0`), Audio (`CX20724`), Battery/AC (`BAT0`/`AC`), TPM 2.0 (`MSFT0101`), and Cool Boot Thermals (`< 1W` LFM during delays).**
- **Clean ACPI `S5` Soft Power-Off (`poweroff` stays off)** and **Warm Reboot (`reboot` via `CMOS 0x72` pre-arming)**.

---

## Key Engineering Breakthroughs & Hardware Quirks

### 1. Coexisting with HP Sure Start (Shrunk 16 MB Flash Layout)
The HP Elite x2 1012 G1 pairs its primary 16 MB SPI chip (`W25Q128.V`) with a secondary 8 MB Sure Start chip (`W25Q64JV`). Overwriting the top 3 MB of the 16 MB chip causes the Sure Start controller to hold the platform in reset.

By shrinking the IFD BIOS region (`FLREG1 = 0x0CFF0700`) and keeping the unit's own top 3 MB bit-for-bit untouched, Coreboot boots reliably without ever touching the 8 MB chip:

```text
16 MB Primary SPI Flash (W25Q128.V — 0x00000000 to 0x00FFFFFF)
├── 0x000000 – 0x000FFF  (4 KB)    Intel Flash Descriptor (IFD, FLREG1 = 0x0CFF0700)
├── 0x001000 – 0x6FFFFF  (~7 MB)   Intel CSME (preserved per unit)
├── 0x700000 – 0xCFFFFF  (6 MB)    Coreboot FMAP (RW_MRC_CACHE, SMMSTORE, COREBOOT CBFS)
└── 0xD00000 – 0xFFFFFF  (3 MB)    Stock HP Sure Start Slice (100% bit-for-bit preserved)
```

> **Warning:** Never flash the 8 MB SPI chip (`W25Q64JV`). Always dump and preserve the target motherboard's own IFD/ME and top 3 MB Sure Start region.

---

### 2. Fanless Skylake-Y Thermal Control During Boot
Because the Elite x2 1012 G1 is passively cooled, firmware spin delays at full turbo frequency quickly heat the chassis. Locking the CPU to **800 MHz LFM (`< 1W`)** as the very first step in `bootblock_mainboard_init()` and `mainboard_silicon_init_params()` eliminates boot heating completely:

```c
/* Hold CPU at 800 MHz LFM (< 1W) during firmware delays */
wrmsr(0x199, (msr_t){ .lo = 0x0800, .hi = 0 });

/* Restore 2.2 GHz nominal in BS_POST_DEVICE right before OS handoff */
wrmsr(0x199, (msr_t){ .lo = 0x1600, .hi = 0 });
```

---

### 3. Intel Alpine Ridge (`DSL6340`) Thunderbolt 3 & USB 3.1 Bring-Up
Getting `01:00.0` through `15:00.0` (`8086:15b5` USB 3.1 xHCI) to enumerate reliably required solving four interacting hardware quirks:

1. **Power & Clock Synchronization (`GPP_E12` + ICC Clock Mask + `0xCF9 = 0x06`):**
   - Assert `GPP_E12` (`TBT_FORCE_PWR`, `0xFDAE05E0`, `PAD_CFG_GPO_GPIO_DRIVER(GPP_E12, 1, DEEP, UP_20K)`).
   - Unmask PCH ICC PCIe reference clocks (`PCR 0xDC 0x1000 = 0x80999981`).
   - Perform a one-time cold-boot `PLTRST#` clock sync guarded by battery-backed `CMOS 0x72 != 0xA5` using **`outb(0x06, 0xcf9)`**.
   - **Critical Trap:** Never write `0x04` to `0xCF9` (`RST_CPU` without `SYS_RST`)—it issues a CPU-only `INIT#` without `PLTRST#`, leaving Cache-As-RAM (`NEM`) active and hanging Intel `FSP-T` (`TempRamInit`) at 100% CPU with no display.
2. **Gen 3 Wake -> Conditional 50 ms Gen 2 Downshift (`0x7843` -> `0x7042`):**
   - Alpine Ridge starts in Gen 3 mode, but Gen 3 equalization loops indefinitely without stock EQ presets (`LnkSta = 0x7843`, Bit 11 `Link Training` stuck).
   - Keep `PcieRpPcieSpeed[0] = 0` (Auto/Gen 3) in FSP-S and wake `00:1c.0` with `LCTL2 = 0x0003`, `LCTL = 0x0c60`.
   - **Only after `DLActive == 1`**, execute a 50 ms `Link Disable` Gen 2 downshift (`0x70 = 0x0002`, `0x50 = 0x0050` -> `mdelay(50)` -> `0x50 = 0x0040`), which cleanly trains the link to `0x7042` (5.0 GT/s x4).
3. **Dual-Register Polling (`VDID` + `TB2P`) & Mailbox Ordering:**
   - After downshift, `01:00.0`'s Vendor/Device ID (`0xE0100000`) often stays `0xffffffff` while its mailbox status register **`TB2P` (`0xE0100548`) is already `0x00000000`** waiting for commands.
   - Polling both `0xE0100000` and `0xE0100548` and immediately dispatching **`0x31` (`BOOT_ON`) -> `0x0D` (`OS_UP`) -> `0x33` (`USB_ON` strictly last)** to `P2TB` (`0xE010054C`) flips `VDID` to `0x15768086` in ~20 ms and powers up the downstream USB 3.1 controller (`15:00.0`):

```text
-[0000:00]-+-1c.0-[01-15]----00.0-[02-15]--+-00.0-[03]----00.0  Intel DSL6340 TB3 NHI [8086:1575]
           |                               +-01.0-[04-14]--
           |                               \-02.0-[15]----00.0  Intel DSL6340 USB 3.1 xHCI [8086:15b5]
           +-1d.0-[16]----00.0  Intel Wireless-AC 8260 [8086:24f3]
```

4. **Static Bus Reservation (`[bus 01-15]`):**
   - Reserving fallback hotplug resources (`[bus 01-15]`) on `00:1c.0` keeps the Intel 8260 Wi-Fi card pinned permanently at `16:00.0` whether or not a Type-C device is attached at boot.

---

### 4. Intel Wireless-AC 8260 (`16:00.0`) Stabilization
- **Removed `chip drivers/wifi/generic` (`WF00`) from `devicetree.cb`:** Coreboot's generic Wi-Fi driver generated dummy zeroed ACPI SAR/regulatory methods (`WRDD`/`WRDS`/`WGDS`) that stalled `iwlmvm` and broke Wi-Fi in Ubuntu/Lubuntu. Using clean `device ref pcie_rp9 on end` allows `iwlwifi` to read authentic factory OTP EEPROM calibration.
- **Kernel Parameters:** Passing `iwlwifi.power_save=0 iwlmvm.power_scheme=1 modprobe.blacklist=hp_wmi` prevents D0i3/L1 command stalls and stops `hp_wmi` from asserting false `hp-wifi` rfkill blocks.

---

### 5. Clean ACPI `S5` Shutdown & Warm Reboot Fix
Two subtle PCH/EC interactions caused `poweroff` to restart and `reboot` to power off:

- **Shutdown Reboot Fix (Pure I/O-Port SMM `ACPI_S5` Intercept):**
  1. In flat 32-bit SMM, any MMIO read/write at `>= 0xE0000000` causes an unhandled `#PF` triple-fault reset.
  2. In Sunrise Point-LP `PM1_EN` (`0x1802`), Bit 14 (`0x4000`, `PCIEXPWAK_DIS`) is **inverted**—writing `0x0000` *enables* PCIe wake from S5, whereas writing **`0x4000`** disables it.
  3. Placing a 100% pure CPU I/O-port `ACPI_S5` handler (`0x72/0x73`, `0xCF8/0xCFC`, `0x1800`–`0x189C`) on line 1 of `smihandler_southbridge_sleep()`—clearing `CMOS 0x72`, disabling `PME_EN`/`GPE0_EN`, setting `AFTERG3_EN = 1` strictly on S5, writing `PM1_EN = 0x4000`, and asserting `SLP_TYP=5 | SLP_EN`—achieves 100% clean power-off.
- **Warm Reboot Power-Off Fix:**
  - When Linux runs `reboot`, Reset #1 drops `PLTRST#`. If `bootblock.c` sees `CMOS 0x72 == 0x00` and fires a second `0xcf9` 400 ms later, the Nuvoton `NPCE586` EC trips its anti-bootloop protection and cuts power.
  - Pre-arming `CMOS 0x72 = 0xA5` at the end of `ramstage` (and via a lightweight systemd reboot hook on installed Linux) lets warm reboots bypass the second `0xcf9` reset while keeping the cold-boot clock sync active after `S5`.

---

## Multi-Unit Notes (Different LPDDR3 RAM ICs & Per-Board Sure Start)

If porting across multiple HP Elite x2 1012 G1 units:
1. **Per-Unit Backup Required:** Always read the target board's 16 MB SPI chip (`W25Q128.V`) twice, verify matching SHA-256 checksums, and splice Coreboot (`0x700000`–`0xCFFFFF`) into **that unit's own** stock IFD/ME + top 3 MB Sure Start slice.
2. **Soldered LPDDR3 RAM Variants:** Elite x2 1012 G1 boards ship with different soldered LPDDR3 ICs (Samsung, SK Hynix, Micron/Elpida; 4 GB / 8 GB). Ensure `romstage` selects the matching 256-byte factory SPD table for the board's `RAM_ID` GPIO straps and always erase `RW_MRC_CACHE` to `0xFF` before flashing a new unit.
3. **Flashing Method:** Because hardware `BLE=1` and `FLOCKDN=1` lock internal SPI writes from Linux (`flashrom -p internal` is read-only), flash the primary 16 MB SPI chip externally with a SOIC-8 clip:

```bash
# 1. Back up target unit's 16 MB SPI twice and verify hashes match
sudo flashrom -p ch341a_spi -c "W25Q128.V" -r stock_16mb_1.bin
sudo flashrom -p ch341a_spi -c "W25Q128.V" -r stock_16mb_2.bin
sha256sum stock_16mb_1.bin stock_16mb_2.bin

# 2. Flash ONLY the primary 16 MB SPI chip (NEVER touch the 8 MB W25Q64JV chip)
sudo flashrom -p ch341a_spi -c "W25Q128.V" -w coreboot_16mb_heads_linuxboot.bin
```

---

## Companion Linux Services (Optional for Installed OS)
- **`hp-tbt-wake.service`:** Background Python daemon monitoring `00:1c.0` (`0xE00E0000`) to handle Gen 2 downshift, Alpine Ridge mailbox dispatch (`0x31 -> 0x0D -> 0x33`), and PCIe rescan on cold-plug or hotplug events.
- **`hp-cmos-reboot.service`:** Writes `0xA5` to `CMOS 0x72` on `reboot` and `0x00` on `poweroff` to guarantee clean warm reboots across all builds.

---
MD MONJUR MORHSED
## Credits & References
- Coreboot Project (`review.coreboot.org`)
- Heads / LinuxBoot Project
- Intel Skylake-Y / Sunrise Point-LP & Alpine Ridge (`DSL6340`) public documentation
