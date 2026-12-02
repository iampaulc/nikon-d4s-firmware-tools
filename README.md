# Nikon D4S — Full Firmware Reverse Engineering, Decompilation & Modding Toolkit

Complete reverse engineering, 3-table XOR decryption, CRC-16 (`0x1021`) re-signing, and **Ghidra 12.2 C decompilation (12555 functions)** for the **Nikon D4S** (`D4S_0133.bin`) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

## Highlights

- **Support Status**: **CFW-FULL (100% Bit-for-Bit Roundtrip Verified)**
- **Firmware Tested**: `D4S_0133.bin` (34.47 MB)
- **SHA-256**: `8d63f1654f8f9c36f7cdf27ef23a971f0610bf9bfb81043a77011b7005efb54d`
- **Modules**: `a1140_013201.bin`, `_wt5103_.bin`, `b1140_133f.bin`
- **Ghidra 12.2 Decompilation**: **12555 functions** exported.

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 `.c.gz` file(s)) |
| `README.md` | Firmware summary, module map, and quick usage |

---

## Quick Usage

```bash
node open-camera-firmware.mjs info D4S_0133.bin
node open-camera-firmware.mjs unpack D4S_0133.bin unpacked/
node open-camera-firmware.mjs repack unpacked/ D4S_0133_mod.bin --brand nikon
```
