# AGENTS.md — pinevoice-chrome-flash

Flash a Pine64 PineVoice (Bouffalo Lab BL606P) from desktop Chrome/Edge with
Web Serial, no toolchain. Thin fork of Bouffalo Lab's `bflb_flash_web` with
BL606P support and preset images (0.9.2 okay-nabu + 0.9.1 stock rollback).

**Repo class: Public.** Static HTML/JS (no build step), no npm dependencies;
`targets/` holds the BL606P flash plan, `images/` holds preset firmware.
Branch `main`.

## Commands

```bash
# Serve locally for Web Serial (localhost or HTTPS is required)
python3 -m http.server 8000      # then open http://localhost:8000/

# Protocol-level test (no dependencies): drives the real BflbFlasher + pvflash
# segment loop against a mock BL606P BootROM; asserts writes/erase ranges/SHA
node test/run.js
```

## Project structure

- `index.html`, `app.js` — UI and Web Serial flasher logic
- `protocol.js`, `pvflash.js`, `loader.js` — BootROM protocol, segment writer, flow
- `targets/` — chip/flash descriptors (BL606P plan and offsets)
- `images/` — preset firmware images + `images/manifest.json` (versions) + `SHA256SUMS`
- `test/run.js` — mock-BootROM end-to-end verification

## Testing

- `node test/run.js` — asserts every segment lands at its manifest address
  byte-identically (XIP SHA), boot2/kv regions untouched, erase ranges inside
  `0xE000–0xF9FFFF`, `CLOCK_SET`/`FLASH_SET_PARA` values, and corrupted
  manifest SHA rejection.
- Real hardware: retail PineVoice V0.4.2 flash mechanism is proven with the
  desktop `bflb_iot_tool`; the Chrome page's first real-hardware run is still
  pending — state that plainly in README/PRs until it happens.

## Conventions

- No build step, no bundler, no npm dependencies; keep plain ES modules.
- Attribution: upstream `bflb_flash_web` (Bouffalo Lab) — keep provenance and
  licence notes in README when changing files; don't claim upstream work as new.
- Images must come from a documented SDK build (provenance + sha256 in
  `images/manifest.json` and `images/SHA256SUMS`); never add unverified images.
- Preserve the BootROM safety rules (never touch regions outside the BL606P
  write map; validate manifest SHA before any flash command).
- Release: tag matching the preset image version (currently `0.9.2`) +
  GitHub release (source; images are already in-repo).

## Git workflow

- `main` is the source of truth; check `git status --short` and
  `git log @{u}..HEAD`; no force-push. Release identity:
  `jakepi-bot <jakepi-bot@users.noreply.github.com>`.

## Boundaries

- ✅ Always: run `node test/run.js` after JS/protocol changes; keep
  `manifest.json`/`SHA256SUMS` consistent with image bytes; document hardware
  status honestly.
- ⚠️ Ask first: changing the BL606P write map/erase ranges, BootROM handshake,
  preset image set, or supported chips.
- 🚫 Never: commit Wi-Fi credentials, HA pairing codes/keys, personal
  hostnames/IPs, or unreviewed firmware binaries; never weaken the mock test
  assertions to make a failure pass.

## Gotchas

- Web Serial only works on `localhost`/`127.0.0.1` or HTTPS — opening the page
  by `file://` or plain LAN HTTP will not work in Chrome.
- BL606P needs the BootROM USB listener armed by a normal cable insertion
  (see README's hardware note); a charge-only cable or hub can hide the device.
- Tool output claims can be verified against the mock BootROM's XIP SHA; a
  visually "successful" flash is not proof.
