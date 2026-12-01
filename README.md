# fujifilm-x-e2-firmware-tools

Reverse-engineering & Ghidra 12.2 decompilation artifacts for **Fujifilm X-E2** (`FWUP0004.DAT`, v4.17).

> Part of the **[open-camera-firmware](https://github.com/iampaulc/open-camera-firmware)** project.
> **No proprietary firmware binaries are hosted in this repository.**

## Firmware Summary

| Field | Value |
| :--- | :--- |
| **Camera Model** | Fujifilm **X-E2** |
| **Processor** | Unknown |
| **Firmware File** | `FWUP0004.DAT` (v4.17, 41.55 MB) |
| **Container Type** | Type 4 |
| **Support Status** | **CFW-FULL (`XOR 0xFF` + Method-4 LZSS)** |
| **SHA-256** | `d324e1475dd99d5ebace3bf689262df671829adb32262ba13cd9b0743ca99bb7` |
| **Decompiled Functions** | **2** (Ghidra 12.2 Headless) |

## Executable Code Streams

| Stream | DAT Offset | Arch | Base Address | Entry Point | Functions | Decompiled C |
| :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| `stream_00_0x16025c.bin` | `0x16025c` | 32-bit | `0x8a0400` | `0x93dba0` | 1 | `decompiled/stream_00_0x16025c.c.gz` |
| `stream_01_0x32025c.bin` | `0x32025c` | 32-bit | `0xf6a9c0` | `0x10d9f10` | 1 | `decompiled/stream_01_0x32025c.c.gz` |

## Usage

Inspect or unpack your own official `FWUP0004.DAT` with [open-camera-firmware](https://github.com/iampaulc/open-camera-firmware):

```bash
node open-camera-firmware.mjs info FWUP0004.DAT
node open-camera-firmware.mjs unpack FWUP0004.DAT unpacked/
```
