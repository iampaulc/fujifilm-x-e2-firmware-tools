# Fujifilm X-E2 — Full Firmware Reverse Engineering & Decompilation

Reverse engineering, unpacking, and **Ghidra 12.2 C decompilation (2 functions)** for the **Fujifilm X-E2** (Unknown, Type 4) — powered by **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** (`open-camera-firmware.mjs`).

> **No proprietary firmware binaries are hosted in this repository.** Bring your own official `.DAT` update file.

## Highlights

- **Support Status**: **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)**
- **Firmware Tested**: `FWUP0004.DAT` (v4.17, 41.55 MB)
- **SHA-256**: `d324e1475dd99d5ebace3bf689262df671829adb32262ba13cd9b0743ca99bb7`
- **Ghidra 12.2 Decompilation**: **2 functions** exported across 2 executable code stream(s).

---

## Repository Structure

| Path | Description |
| :--- | :--- |
| `decompiled/` | Ghidra 12.2 C decompilation (2 compressed `.c.gz` stream(s)) |
| `README.md` | Firmware summary, stream map, and quick usage |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x8a0400` | `0x93dba0` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x32025c.bin` | `0x32025c` | 32-bit | `0xf6a9c0` | `0x10d9f10` | 1 | `decompiled/stream_01_0x32025c.c.gz` |
---

## Quick Usage

```bash
node open-camera-firmware.mjs info FWUP0004.DAT
node open-camera-firmware.mjs unpack FWUP0004.DAT unpacked/
```
