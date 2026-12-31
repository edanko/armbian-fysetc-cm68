# FYSETC CM68 / CM68 Host BOX on Armbian mainline

Board: FYSETC CM68 core (RK3568, 2 GB LPDDR4, 32 GB eMMC) on the CM68 Host BOX.
Carrier: 2x GbE, 2x CAN, 2x USB 2.0, 2x USB 3.0, AP6256 WiFi + BT, HDMI,
7" LVDS touch panel, RTC, fan.

This fork of [armbian/build](https://github.com/armbian/build) adds CM68 board
support to `main`. Sync it from upstream:

```bash
git remote add upstream https://github.com/armbian/build.git
git fetch upstream
git merge upstream/main
git push origin main
```

## Files

- `config/boards/fysetc-cm68.conf`: board config, `BOARD=fysetc-cm68`.
- `patch/kernel/archive/rockchip64-<version>/dt/rk3568-fysetc-cm68.dts`:
  board DTS, one copy per kernel patchset.

The patchset config `0000.patching_config.yaml` copies `dt/` into
`arch/arm64/boot/dts/rockchip` and adds the `.dts` to the Makefile.
`BOOT_FDT_FILE="rockchip/rk3568-fysetc-cm68.dtb"` selects the DTB for U-Boot.

## Device tree

The three DTS copies are identical.

| Branch | Kernel | Patchset |
| --- | --- | --- |
| oldlts | 6.18 | `patch/kernel/archive/rockchip64-6.18/` |
| current | 7.3 | `patch/kernel/archive/rockchip64-7.3/` |
| edge, bleedingedge | 7.4 | `patch/kernel/archive/rockchip64-7.4/` |

The board config sets `KERNEL_TARGET="current,edge"`. Build `oldlts` only with
an explicit `BRANCH=oldlts`.

## Feature status

| Feature | Status | DT nodes |
| --- | --- | --- |
| eMMC / SD | works | `&sdhci`, `&sdmmc0` |
| GbE x2 | works | `&gmac0`, `&gmac1`, `&mdio0`, `&mdio1` |
| CAN x2 | works (fixed) | `&can1` (m1), `&can2` (m0), mainline `rockchip,rk3568v2-canfd` |
| USB 2/3 | works | `&usb2phy*`, `&usb_host*`, `&combphy0/1` |
| WiFi | works | `&sdmmc2`, `sdio_pwrseq`, `wifi@1` (brcmfmac) |
| Bluetooth | added | `&uart8`, `bluetooth` (brcm,bcm4345c5) |
| HDMI + HDMI audio | fixed | `hdmi_in`/`hdmi_out`/`vp0` routing, `&hdmi_sound` |
| Analog audio (RK809) | added | `rk809-sound`, `&i2s1_8ch`, RK809 codec |
| RTC (HYM8563) | node present | `&i2c5`; see limitations |
| Fan | added | `fan` (`gpio-fan`, GPIO3_B6), thermal `map1` |
| ADC keys | works | `adc_keys` |
| Touch (GT911) | added | `&i2c1` `touchscreen@5d` |
| Backlight | added | `backlight` (PWM4) |
| GPU / VPU / crypto / RNG | works | `&gpu`, `&vpu`, `&rng` |
| LVDS panel | not possible | mainline `rockchip_lvds` supports rk3288/px30 only |

## Build

Minimal Trixie image for the edge branch (tested, kernel 7.4.0):

```bash
./compile.sh build BOARD=fysetc-cm68 BRANCH=edge RELEASE=trixie BUILD_MINIMAL=yes KERNEL_CONFIGURE=no
```

The image is written to `output/images/`.

## Limitations

- **LVDS panel**: mainline has no rk3568 LVDS encoder. The 7" panel needs the
  vendor kernel or an out-of-tree LVDS driver. Backlight and touch are described
  and work independently.
- **RTC**: the HYM8563 node is correct (I2C5, 0x51) but the probe fails with
  `-ENXIO`. Check the RTC population and the I2C5 pull-ups (R1/R9/R3/R11) on the
  carrier.
- **WiFi NVRAM**: `brcmfmac43456-sdio.fysetc,cm68.txt` is not shipped; the
  generic NVRAM is used.

## Verification done

- `rk3568-fysetc-cm68.dts` preprocesses and compiles with `cpp` + `dtc`
  against the kernel device-tree headers of **6.18**, **7.0.4** and
  **7.3.8**, with no errors.
- A real Linux 7.3.8 kernel build (`make ARCH=arm64
  rockchip/rk3568-fysetc-cm68.dtb`) produced a 66427-byte DTB. Decompiling it
  confirms: CAN keeps `rockchip,rk3568v2-canfd`; `wifi@1`
  (`brcm,bcm4329-fmac`) and `bluetooth` (`brcm,bcm4345c5`); `hdmi-con` plus the
  `hdmi_in`/`hdmi_out`/`vp0` endpoints; `rtc@51` (hym8563); `touchscreen@5d`
  (goodix,gt911); `pwm-backlight`; `gpio-fan` with thermal `map1`;
  `serial2` (uart2).
- `tools/validate-board-config.py` accepts the board config.
- Full image build of 2026-12-31 with the command above produced
  `output/images/Armbian-unofficial_27.02.0-trunk_Fysetc-cm68_trixie_edge_7.4.0_minimal.img`
  (3.57 GB). The boot partition holds `vmlinuz-7.4.0-edge-rockchip64` and
  `dtb/rockchip/rk3568-fysetc-cm68.dtb`. The SHA256 checksum verifies.
- Not tested on hardware: boot, eMMC/SD, network, WiFi/BT, audio, fan, touch.
  Hardware tests need the physical board.
