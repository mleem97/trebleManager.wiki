# TWRP-Guide

<a id="en"></a>
## English

TWRP and Magisk-recovery **share one slot** (`recovery_ramdisk`): flashing one
overwrites the other. Always back up first (the tool does it automatically) —
restore switches back.

### 1. Image

- Only a TWRP built for **your exact model** (VTR vs VKY differ), e.g. the
  XDA P10 Plus TWRP 3.2.1-0 (oreo) thread.
- Tool menu **TWRP path** (or CLI `twrp --image <twrp.img> --yes`): validates
  size + ANDROID! magic, backs up the current slot, warns about the shared
  slot, needs double confirmation, then
  `fastboot flash recovery_ramdisk twrp.img`.

### 2. Boot and use

- Hold **Vol-Up** until TWRP loads. Leave system unmodified when asked.
- Flash Magisk zip from TWRP for root, then boot rooted via Vol-Up + Power.
- **NEVER** factory-reset userdata from TWRP on this device (breaks internal
  storage) — resets only via stock eRecovery.

---

<a id="de"></a>
## Deutsch

TWRP und Magisk-Recovery **teilen sich einen Slot** (`recovery_ramdisk`):
Flashen überschreibt jeweils das andere. Immer erst Backup (Tool macht es
automatisch) — Restore wechselt zurück.

### 1. Image

- Nur TWRP **genau für dein Modell** (VTR vs VKY!), z. B. XDA P10 Plus
  TWRP-3.2.1-0-(Oreo)-Thread.
- Tool-Menü **TWRP-Pfad** (oder CLI `twrp --image <twrp.img> --yes`):
  prüft Größe + ANDROID!-Magic, sichert Slot, warnt vor Shared-Slot, braucht
  Doppel-Bestätigung, dann `fastboot flash recovery_ramdisk twrp.img`.

### 2. Boot und Nutzung

- **Vol-Up** halten bis TWRP lädt. System unverändert lassen wenn gefragt.
- Magisk-ZIP aus TWRP flashen für Root, dann gerootet booten via Vol-Up + Power.
- **NIEMALS** userdata-Reset aus TWRP auf diesem Gerät (zerstört Speicher) —
  Resets nur via Stock-eRecovery.
