# ROM-Install (GSI / custom ROM system image)

<a id="en"></a>
## English — guided system flash

Goal: install a Treble GSI (e.g. Lineage/TrebleDroid `*-arm64_*.img`) via
`fastboot flash system` — fully guided, verified profiles only, never
auto-wiping userdata.

### 1. Base and backup

- Stock base EMUI 8.0/9.0/9.1 (GSI needs a matching vendor).
- Back up internal storage to a PC first.
- Pick an **arm64 A-only** image (`*-arm64_bgN.img` etc.). A/B (`ab`) images
  are refused. System partitions can be small — then use **slim** builds
  (or expert-only TWRP+Parted resize).

### 2. Flash (tool menu Install ROM / CLI `flash-system --image <gsi.img> --yes`)

- Image checks: exists, ≥ 500 MB, arm64 + A-only filename, sparse/ext4 header.
- Double confirmation (`FLASH` + `YES`), live fastboot required.
- Then: `fastboot flash system <gsi.img>` (only `system` — nothing else).

### 3. First boot

- `fastboot reboot` → hold **Vol-Up ~3s** into **stock eRecovery** →
  **Wipe data / factory reset** → reboot → first Lineage setup.
- Reset **only** via stock recovery — never TWRP wipe (breaks userdata).
- GApps: MindTheGapps (OpenGApps fails on Oreo GSIs; Pie+ OpenGApps works).
- Root afterwards is optional: continue with the [Root-Guide](Root-Guide).

### 4. If it bootloops

Back to fastboot → reinstall a known-good GSI the same way, or restore stock
via HiSuite/full firmware. Share logs (redacted) in a Discussion.

---

<a id="de"></a>
## Deutsch — geführte System-Installation

Ziel: Treble-GSI (z. B. Lineage/TrebleDroid `*-arm64_*.img`) per
`fastboot flash system` installieren — voll geführt, nur verifizierte Profile,
nie Auto-Wipe.

### 1. Basis und Backup

- Stock-Basis EMUI 8.0/9.0/9.1 (GSI braucht passenden Vendor).
- Internen Speicher erst auf PC sichern.
- **arm64-A-only**-Image wählen (`*-arm64_bgN.img` usw.). A/B-Images werden
  abgelehnt. Kleine System-Partition → **Slim**-Builds (oder nur für Experten
  TWRP+Parted-Resize).

### 2. Flash (Menü ROM installieren / CLI `flash-system --image <gsi.img> --yes`)

- Image-Checks: vorhanden, ≥ 500 MB, arm64 + A-only, Sparse/ext4-Header.
- Doppelte Bestätigung, live Fastboot nötig.
- Dann: `fastboot flash system <gsi.img>` (nur `system` — sonst nichts).

### 3. Erstboot

- `fastboot reboot` → **Vol-Up ~3s** ins **Stock-eRecovery** →
  **Wipe data / factory reset** → Reboot → Lineage-Setup.
- Reset **nur** via Stock-Recovery — nie TWRP-Wipe (zerstört userdata).
- GApps: MindTheGapps (OpenGApps scheitert auf Oreo-GSIs; Pie+ geht).
- Root danach optional: weiter mit [Root-Guide](Root-Guide).

### 4. Bei Bootloop

Zurück nach Fastboot → bekanntes GSI gleich nochmal flashen, oder Stock via
HiSuite/Full-Firmware. Logs (geschwärzt) in Discussion teilen.
