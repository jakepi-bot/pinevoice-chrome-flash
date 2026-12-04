# PineVoice Chrome Flash

Flash a Pine64 PineVoice (Bouffalo Lab BL606P) from desktop Chrome/Edge with no
toolchain, using the Web Serial API. This repo is a thin fork of Bouffalo Lab's
official [`bflb_flash_web`](https://github.com/bouffalolab/bflb_flash_web) with
**BL606P support added** and **preset images for this device** (0.9.2 okay-nabu
plus a 0.9.1 stock rollback image). The original whole.bin flow for
BL602/BL616/BL616CL/BL618DG is unchanged.

> **Status:** the BL606P target and the write plan are verified two ways (see
> [Verification](#verification)) — protocol parity against the `bflb_iot_tool`
> 1.10.0 source, and an end-to-end test against a mock BootROM. **The hardware
> path is now proven:** on 2026-12-04 a retail PineVoice V0.4.2 (no rework) was
> flashed to 0.9.2 okay-nabu with the desktop `bflb_iot_tool` — the BootROM's USB
> listener armed on a normal cable insertion, the handshake succeeded, all five
> segments burned and SHA-256 verified, and the app booted 0.9.2 and rejoined
> Wi-Fi and Home Assistant. The Chrome page's first run against real hardware is
> still pending — the mechanism it relies on is now known to work.

## Flash in Chrome

1. **Serve this directory** over localhost or HTTPS (Web Serial requires a
   secure context; `file://` does not work):

   ```bash
   git clone https://github.com/jakepi-bot/pinevoice-chrome-flash.git
   cd pinevoice-chrome-flash
   python3 -m http.server 8000
   ```

   (Or use the GitHub Pages build: <https://jakepi-bot.github.io/pinevoice-chrome-flash/>.)

2. Open `http://localhost:8000` in **desktop Chrome or Edge**.

3. **Get the device into its ROM bootloader.** The retail board has no working
   button for this: the centre ring is disconnected from the BOOT net
   (`R47` unpopulated), and the BootROM arms on a power-up *race* — roughly **1
   in 3** cable insertions. Disconnect and reconnect the **USB-C data cable at
   the board end** and watch the port list: when the race lands in download
   mode, a **different** serial device appears (`CherryUSB_CDC_DEMO`, VID/PID
   `ffff:ffff`) instead of the app console (`PineVoice Console`). That window is
   only about 10 seconds — pick it in the chooser as fast as you can. If the
   window closes (the device turns into `PineVoice Console`), replug and try
   again. Expect a few attempts.

4. Click **Connect serial port** and pick the `CherryUSB_CDC_DEMO` device (a CDC/ACM port, usually `/dev/ttyACM0`).

5. In **Firmware**, pick the image in **PineVoice preset image**:
   - `0.9.2-okay-nabu` — the new firmware (okay nabu wake word),
   - `0.9.1-stock` — the stock rollback image.

6. Click **Flash preset …** and wait. The page fetches each segment, checks its
   SHA-256 against `images/manifest.json`, erases/writes/verifies it, and
   reports success per segment. Use **Save log** to save the log as evidence.

7. When it finishes (and **Run via RTS when done** is checked) the device resets
   into the new firmware. If that checkbox was off, power-cycle it manually.

### If the flash fails

The device stays in the ROM bootloader — nothing is lost. Fix the cause
(cable/port), reconnect and retry. If the new firmware is on the device but
does not boot, run steps 3–6 again with the `0.9.1-stock` preset: that is the
documented rollback, and it writes the same layout back.

## What gets written (and what is never touched)

Each preset is five segments, byte-identical to what
`bflb_iot_tool --firmware … --pt … --media … --mfg …` writes (the write plan
comes from the tool's own generated `eflash_loader_cfg.ini`):

| Address   | File                | Contents                         |
| --------- | ------------------- | -------------------------------- |
| `0xE000`  | `partition.bin`     | partition table (copy A)         |
| `0xF000`  | `partition.bin`     | partition table (copy B)         |
| `0x10000` | `whole_img.bin`     | firmware image (BFNP header)     |
| `0x77C000`| `whole_img_mfg.bin` | manufacturing/calibration image  |
| `0xEE8000`| `media.bin`         | littlefs media (wake-word model) |

Never written: **boot2** (`0x0–0xDFFF`), **kv** (`0xFA0000+`, Wi-Fi
credentials — DHCP reservation and HA pairing survive), factory/user
(`0xFA2000+`). The test asserts all of this per byte.

## Verify after flashing

Serial console (no terminal emulator needed — raw `stty` + `cat`):

```bash
stty -F /dev/ttyACM0 115200 raw -echo   # if garbage, retry 2000000
cat /dev/ttyACM0 | tee ~/pinevoice-boot-0.9.2.log
```

The boot log must show:

- `DEFAULT_SOFTWARE_VER: 0.9.2` (was 0.9.1),
- the C906 wake-word engine loading `okay_nabu.json` / `okay_nabu.tflite` with
  tensor arena **26080** bytes (baseline hey_jarvis was 22860 — an alloc
  failure here means the wake word is dead → roll back),
- no reboot loop (3+ consecutive boots → stop and roll back).

Then network + Home Assistant:

```bash
ping -c3 192.168.4.176                                   # same IP (DHCP by MAC)
timeout 3 bash -c 'exec 3<>/dev/tcp/192.168.4.176/10700 && echo WYOMING_UP'
```

HA's **PineVoice** Wyoming entry reconnects on its own. Wake-word check at the
speaker: say **"okay nabu"** (should trigger, 5 tries), then **"hey jarvis"**
(must not trigger).

## Images and provenance

Built 2026-11-15 with the SDK's own flash tool (`bflb_iot_tool --build`, same
arguments as `flash.sh full`), so the segments are what a CLI flash would
write. Checksums: `images/SHA256SUMS`.

- `0.9.2-okay-nabu` — `pinevoice_smartspeaker_sdk` branch `okay-nabu`,
  root `38f7498`; `yoc_rfpa.bin` sha256 `5e682f50…`.
- `0.9.1-stock` — upstream `master` root `9619710` (stock rebuild);
  `yoc_rfpa.bin` sha256 `16643ff2…`.

## Verification

`node test/run.js` (no dependencies) drives the **real** `BflbFlasher` +
`pvflash` segment loop against a mock BL606P BootROM that implements the
`bflb_iot_tool` UART protocol and computes XIP SHA-256 over the bytes it
actually received. It asserts, for both images:

- every segment lands at its manifest address, byte-identical (XIP SHA match),
- boot2 and kv regions untouched (per-byte sentinel check),
- erase ranges stay inside `0xE000–0xF9FFFF`,
- `CLOCK_SET` = irq + 2000000 baud + the SDK `clock_para.bin` (28 B),
- `FLASH_SET_PARA` = `0x014180` (pin 0x80, clock 0x41, io mode 1, delay 0),
  with `flash_para.bin` appended only when JEDEC byte 3 ≠ 0x80,
- a corrupted manifest SHA-256 is rejected before any flash command.

Protocol parity was additionally checked line-by-line against the
`bflb-iot-tool` 1.10.0 source (PyPI): handshake, `GET_BOOT_INFO`,
`CLOCK_SET`, `FLASH_SET_PARA`, JEDEC, erase `(start, end-1)`, write chunks,
`FLASH_WRITE_CHECK`, XIP SHA `0x60/0x3e/0x61`, and the exact
file/address write list.

**Hardware status:** the flash *mechanism* is proven on a retail board
(2026-12-04, desktop tool, full 5-segment verified burn — see the hardware
note). The Chrome page's real-hardware run is the remaining validation: watch
it end to end (page log + serial capture) before pointing anyone else at it.

## Hardware note: how the retail board enters the BootROM

The BL606P enters download mode when `GPIO39` (BOOT) is high at reset
(datasheet table 2.3). On the shipping PineVoice main board (V0.4.2) that net is
`BOOT/D3` — shared with the QSPI flash data line — and carries only:

- `R5 = 33K` to GND (fitted) — a default to "boot from flash"
- `R48 = 4.7K` in series to test point `TP6`
- test point `TP1` directly on the net

There is no pull-up and no switch on it. The one switch that could drive it,
`SW5` (centre/user button), reaches VIO4 through `R2 = 1K` and only joins the BOOT
net when **R47** is populated; the board ships with `R45 = 0R` (GPIO24) and
`R47 = NM`, exactly as the schematic's own truth box states: `R45:0R + R47:NM ->
GPIO`. **Holding the centre ring at power-on therefore does nothing on a retail
board** — Pine64's procedure assumes the development stuffing option.

But the BootROM is *not* unreachable: because `BOOT/D3` is the flash's own
IO3/HOLD# line, the level the chip samples at reset is a **race** against the
flash die's power-up state. On roughly **1 in 3** real cable insertions the
BootROM arms its USB listener and enumerates as `CherryUSB_CDC_DEMO`
(VID/PID `ffff:ffff`, serial `2022123456`) for about 10 seconds before handing
off to the app console (`PineVoice Console`, serial `b40ecf2a890d`). The race
only gets that chance on a true insertion edge (VBUS rising before the data
lines make): a hub-level VBUS toggle with the cable seated boots straight to the
app, every time, and `boot2_isp_mode = 1` (`--isp`) never answers on this
endpoint. Replug at the board end until the listener appears.

**Proven 2026-12-04:** with the listener armed and `bflb_iot_tool` v1.9.0
(`--interface=uart --baudrate=2000000`), the handshake succeeded on the first
caught window and all five segments burned in 29 s, each SHA-256-verified
(`Sha caled by host` == `Sha caled by dev`), ending `[All Success]`. The chip
reset into 0.9.2, rejoined Wi-Fi (credentials in `kv` untouched) and
reconnected to Home Assistant. No rework, no soldering, no R47 link.

Two practical flash-tool notes from that run: the tool resolves its support
trees relative to the binary, so `utils/` (including
`utils/flash/bl808/W25Q128FW_ef6018.conf` for this unit's Winbond flash) must
sit next to `bflb_iot_tool`, and the tool prints `[All Success]` — not
`[All Successful]` — on success.

## Troubleshooting

- **Device reboots and vanishes right after you pick it in the port chooser** — the
  BL606P ROM bootloader only listens for its sync burst for about ten seconds
  after the listener arms. A human running the chooser and then clicking Flash is
  slower than that window, so the chip falls through, boots its app, and the CDC
  port changes into `PineVoice Console`. The page now latches the BootROM itself:
  grant the port once with **Connect serial port**, then replug the USB-C cable
  at the board end; Chrome fires a `connect` event the moment the port
  reappears, the page opens it, sends the 0x55 sync immediately and (with
  **Flash as soon as BootROM answers** on) starts flashing with no extra clicks.
  Remember the relink needs the boot race to land in download mode — replug
  until it does.
- **The port dies within a second of opening (log: "The device has been lost")** —
  the chip reset the moment the host opened the port. Drop **Open baud rate** to
  115200 and retry; if it still dies at 115200 and 921600, re-enter the
  bootloader and retry — the window has to be a fresh one. The log prints how
  many milliseconds after the open the port died, which separates "reset on
  open" from "bootloader window expired".
- **Port missing after a power-cycle** — the CDC device re-enumerates. A granted
  port is reopened automatically; otherwise click connect and re-pick it.
- **SHA-256 mismatch on fetch** — the served files do not match
  `images/manifest.json`; re-clone, do not edit image files by hand.
- **Erase/write error codes** (`0x0003`, `0x0006`, …) — retry once; if it
  repeats, re-enter the bootloader and retry. Do not power-cycle mid-write
  unless the port is stuck.
- The log panel records every protocol step; keep it (**Save log**) for any
  failure report.

## Upstream and changes

Files `protocol.js`, `loader.js`, `targets/{bl602,bl616,bl616cl,bl618dg}*` and
the page skeleton are Bouffalo Lab's (`bouffalolab/bflb_flash_web`, no license
file upstream; used here to flash Bouffalo hardware). Changes on top:

- `targets/bl606p.js` + `targets/bl606p/{clock,flash}_para.bin` — BL606P
  target from the SDK's `eflash_loader_cfg.ini` (`load_function = 2`).
- `targets/index.js` — register bl606p; bl606p is excluded from auto-detect
  (`autoDetect: false`) and must be selected explicitly (the CLI tool does not
  validate the BL606P boot-info id either, so detection is permissive).
- `loader.js` — skip `autoDetect: false` targets during auto-probe.
- `pvflash.js` — preset segment loop (fetch → SHA-256 → flash per address).
- `app.js` / `index.html` — preset selector, BL606P option, save-log button,
  BootROM latching on connect (0x55 sync the instant the port opens), automatic
  reconnect when a granted device re-enumerates, optional auto-flash once the
  BootROM answers, a selectable open baud rate (115200 default, 2 Mbaud optional),
  the drop-timing diagnostic in the log, and DTR/RTS auto-reset/run defaults turned
  off because the PineVoice USB-C port does not expose modem control lines.
- `images/` — the two presets + manifest + checksums.
- `test/run.js` — mock-BootROM end-to-end test.
