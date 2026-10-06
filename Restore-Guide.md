# Restore-Guide (recover original firmware + full reset to original)

<a id="en"></a>
## English

Two different goals — pick the right one. **Both need typed double
confirmation** in the tool (`RESTORE` + `YES`); nothing here runs silently.

### A. Recover original firmware (unroot, keep data and GSI)

Use when: Magisk/TWRP should go away, but the installed system stays.

1. Tool menu **Restore / Unroot** (or CLI `restore`).
2. The tool lists backups (`backups/<MODEL>/recovery_ramdisk/<stamp>/`),
   verifies the hash against `metadata.json`, rechecks the profile partition.
3. Confirm twice → `fastboot flash recovery_ramdisk original.img` →
   `fastboot reboot`.
4. Result: stock boot chain, GSI and data untouched, root gone. Verify shows
   `NOT_ROOTED` (honest, not an error).

No backup available? The firmware-extracted original (`data/firmware/`,
validated in step 4 of the [Root-Guide](Root-Guide)) serves as restore file —
the tool says so explicitly instead of faking a backup.

### B. Full reset and wipe to original (whole phone back to stock)

Use when: selling the phone, hard brick suspicion, or a clean stock base is
needed. **This erases everything** — back up internal storage to a PC first.

1. Obtain the full stock firmware for your exact model + region
   (tool: step 3 downloader or `data/firmware/` drop, region/CUST must match).
2. Flash via **HiSuite** (official, recommended) or `UPDATE.APP` service flow.
3. Boot to **stock eRecovery** (Vol-Up ~3s) → **Wipe data / factory reset** →
   confirm on the phone (second, physical confirmation) → reboot.
4. First setup runs on 100% stock. Re-locking the bootloader is **not**
   offered by the tool (irreversible, carrier-dependent) — do it only via
   official Huawei means if you fully understand the consequences.

### Which one do I need?

| Situation | Flow |
|---|---|
| Root gone, keep system + data | A |
| Bootloop after ramdisk flash | A (stay in fastboot, restore, reboot) |
| Sell / give away / clean stock base | B |
| Wrong GSI, want another one | neither — [ROM-Install](ROM-Install) again |

---

<a id="de"></a>
## Deutsch

Zwei verschiedene Ziele — das richtige wählen. **Beide brauchen getippte
Doppel-Bestätigung** im Tool (`RESTORE` + `JA`); nichts läuft still.

### A. Original-Firmware wiederherstellen (Unroot, Daten und GSI bleiben)

Wann: Magisk/TWRP soll weg, installiertes System bleibt.

1. Tool-Menü **Restore / Unroot** (oder CLI `restore`).
2. Tool listet Backups (`backups/<MODELL>/recovery_ramdisk/<Stempel>/`),
   prüft Hash gegen `metadata.json`, prüft Profil-Partition neu.
3. Zweimal bestätigen → `fastboot flash recovery_ramdisk original.img` →
   `fastboot reboot`.
4. Ergebnis: Stock-Bootchain, GSI und Daten unangetastet, Root weg. Verify
   zeigt `NOT_ROOTED` (ehrlich, kein Fehler).

Kein Backup da? Das firmware-extrahierte Original (`data/firmware/`, in
[Root-Guide](Root-Guide)-Step 4 validiert) dient als Restore-Datei — das Tool
sagt das explizit, statt ein Backup vorzutäuschen.

### B. Full Reset und Wipe auf original (ganzes Handy zurück zu Stock)

Wann: Verkauf, Brick-Verdacht, oder saubere Stock-Basis nötig.
**Das löscht alles** — internen Speicher erst auf PC sichern.

1. Full-Stock-Firmware exakt für Modell + Region besorgen
   (Tool: Step-3-Downloader oder `data/firmware/`-Ablage, Region/CUST muss passen).
2. Flashen via **HiSuite** (offiziell, empfohlen) oder `UPDATE.APP`-Service-Flow.
3. In **Stock-eRecovery** booten (Vol-Up ~3s) → **Wipe data / factory reset** →
   am Handy bestätigen (zweite, physische Bestätigung) → Reboot.
4. Erst-Setup läuft auf 100% Stock. Bootloader-Relock bietet das Tool **nicht**
   an (irreversibel, carrier-abhängig) — nur über offizielle Huawei-Wege und
   nur mit vollem Verständnis der Folgen.

### Welchen brauche ich?

| Lage | Flow |
|---|---|
| Root weg, System + Daten bleiben | A |
| Bootloop nach Ramdisk-Flash | A (in Fastboot bleiben, Restore, Reboot) |
| Verkauf / Weitergabe / saubere Basis | B |
| Falsches GSI, anderes gewünscht | keiner — nochmal [ROM-Install](ROM-Install) |
