# Troubleshooting

<a id="en"></a>
## English

### STOP rules (brick protection — read first)

The tool enforces these, and so should you — no exceptions:

1. **Any FAIL in a safety check = DO NOT FLASH.** Fix the FAIL line first
   (usually missing backup, unverified profile, or firmware baseline).
2. **Never flash a file you did not verify**: size plausible, SHA-256 known,
   header checked (`extract`/`export` show all three).
3. **Never pass `--force`, `--disable-verity`, `--disable-verification`, or
   any unknown fastboot flag** — the tool contains none of them, and neither
   should your manual commands. A device that refuses (`FAILED (remote: ...)`)
   is telling you something; forcing it is how bricks happen.
4. **Unverified profile = analyze + export only.** Flashing needs a verified
   profile (or your submitted device data reviewed first).
5. **One slot, one content**: `recovery_ramdisk` holds Magisk XOR TWRP.
   Switching = restore first, never blind overwrite chains.
6. **Wipes only where they belong**: factory reset only via stock eRecovery
   and only after your backup; never TWRP userdata wipe on this device.
7. **When in doubt: diagnostic ZIP first, flash never.** Share redacted logs
   in a Discussion before retrying.

### FASTBOOT&RESCUE MODE screen

```
FASTBOOT&RESCUE MODE
Please Connect Usb Cable to Your Computer and Open Hisuite
Android reboot reason: bootloader ...
PHONE Unlocked
FRP Unlock
```

- **PHONE Unlocked** = bootloader fully unlocked (USER + BL lock). Perfect.
- **FRP Unlock** = factory-reset protection unlocked. Perfect.
- This screen **is** fastboot mode. It stays until you run `fastboot reboot`
  or `fastboot flash ...` + reboot. Nothing is broken.

If the PC does **not** see the phone here:

1. On the PC run `fastboot devices`. A serial must appear.
2. If empty (Windows): open Device Manager → look for `Android` / `Fastboot`
   with a yellow warning → install HiSuite drivers (or the Google USB driver),
   use another USB port (USB 2.0 preferred), another cable, close HiSuite
   afterwards (it can block fastboot).
3. Linux: check udev rules for Huawei `12d1` or run once with `sudo` to test;
   `lsusb` should show a Huawei device.
4. `adb` will **not** see the phone on this screen — that is normal
   (ADB = Android running, fastboot = this screen; never both).

### `fastboot flash recovery_ramdisk` fails — collect this first

Do **not** retry blindly. The tool logs the exact device answer. Collect:

1. The exact command + full output from `logs/toolkit-<stamp>.log`
   (lines starting with `>> fastboot flash recovery_ramdisk`).
2. Output of `fastboot getvar partition-size:recovery_ramdisk` and
   `fastboot getvar partition-type:recovery_ramdisk`.
3. Output of `fastboot devices` and your fastboot version
   (`fastboot --version`; Minimal ADB bundles are often ancient — prefer
   Google platform-tools or run `Setup-TrebleToolkit.bat`).
4. Typical causes in order:
   - **Drivers / no device** (`< waiting for any device >` forever) → see above.
   - **Wrong file**: not the Magisk-patched image, or a `boot.img`
     (P10 needs the patched `RECOVERY_RAMDISK`, never `boot`/`recovery`).
   - **Unverified profile / failed safety gate** → the tool correctly says
     `DO NOT FLASH`; fix the FAIL lines first (usually missing backup or
     firmware baseline).
   - **USB/power**: hub, USB 3.0 quirks, cable — try direct USB 2.0 port.
   - **HiSuite open** on Windows can grab the device; close it, retry.
5. Share the log lines (redact serials) in a Discussion — then we see whether
   the device refused (`FAILED (remote: ...)`) and why.

### `FAILED (remote: Command not allowed)` on getvar

Normal Huawei behavior, **not** proof of a locked bootloader. The tool
continues with `/dev/block/by-name` + `ro.boot.*` instead.

### `FLASH RESULT: FAILED` / `UNCLEAR` after flashing

Since v2.12.2 every flash/erase ends with one verdict line: `OK (N OKAY,
time)`, `FAILED` (with the failing lines + cause hints), or `UNCLEAR`
(no FAILED but no Finished — verify manually before rebooting). Progress
words like `Writing` alone are never reported as success; FAILED lines veto
everything. Full raw output stays in the session log (`logs/`).

### Online run fails (403 / `iex` errors)

- `403` from `api.github.com`: unauthenticated rate limit (60/hour per IP)
  or missing User-Agent. Since v2.13.2 bootstraps do not need the API in the
  normal path (own version / raw `VERSION`, API only as fallback).
- `Split-Path ... NULL` / `Unknown command: @` under `irm | iex`: fixed in
  v2.14.1 (iex-safe root resolution, correct splatting, hard exit instead
  of degraded continuation). Robust alternative always works: download the
  release ZIP, extract, run `Start-TrebleToolkit.bat` (or
  `powershell -File scripts/Treble-Toolkit.ps1 ...`).

### Bootloop after flashing

Stay in fastboot → tool menu **Restore / Unroot** (or CLI `restore`): writes the
hash-verified original `recovery_ramdisk` back → `fastboot reboot`. One
partition only — the GSI is untouched.

### Touchscreen edges dead after booting GSI

Needs root first, then as root: `adb shell su -c "stop aptouch"`
(persistent via boot script or the GSI_Generic_Fix Magisk module).

### No sound after Magisk modules (e.g. Viper4Android)

Audio mods patch the audio chain and can leave a GSI **completely silent** —
even after uninstalling the app, because the Magisk module stays active.
Recovery without reflashing:

1. Boot rooted (Vol-Up + Power), grant Magisk, then remove **all** modules
   at once (reinstall working ones later, one by one):
   `adb shell su -c "magisk --remove-modules"` → reboot.
2. Still silent? Check the chain (needs root):
   `adb shell su -c "dumpsys media.audio_flinger | grep -i -m5 output"`,
   `adb shell su -c "ls /dev/snd/; ls -l /dev/nxp_smartpa_dev"`,
   `adb shell su -c "dmesg 2>&1 | grep -i -m10 -E 'audio|sound|smartpa'"`,
   `adb shell getprop | grep -i audio`.
3. Prevention: back up `/data/adb/modules` before enabling audio mods
   (`adb pull /data/adb/modules`), enable one at a time with reboot + sound
   check between each, keep the tool ramdisk backup current.
4. Bootloop after a module: hold Vol-Down during the Magisk boot to start
   **once without modules**, remove the culprit, reboot normally.
   Last resort: tool Restore (original ramdisk back).

---

<a id="de"></a>
## Deutsch

### STOPP-Regeln (Brick-Schutz — zuerst lesen)

Das Tool setzt das durch, und du solltest es auch — keine Ausnahmen:

1. **Jedes FAIL im Safety-Check = DO NOT FLASH.** Erst FAIL-Zeile beheben
   (meist Backup, unverifiziertes Profil oder Firmware-Baseline).
2. **Nie eine Datei flashen, die du nicht verifiziert hast**: Größe plausibel,
   SHA-256 bekannt, Header geprüft (`extract`/`export` zeigt alle drei).
3. **Nie `--force`, `--disable-verity`, `--disable-verification` oder
   unbekannte Fastboot-Flags** — das Tool enthält keine, und deine manuellen
   Befehle sollten das auch nicht. Ein Gerät, das ablehnt
   (`FAILED (remote: ...)`), sagt dir etwas; Erzwingen erzeugt Bricks.
4. **Unverifiziertes Profil = nur Analyse + Export.** Flash braucht ein
   verifiziertes Profil (oder vorher eingereichte, geprüfte Gerätedaten).
5. **Ein Slot, ein Inhalt**: `recovery_ramdisk` hält Magisk ODER TWRP.
   Wechsel = erst Restore, nie blinde Überschreib-Ketten.
6. **Wipes nur wo sie hingehören**: Factory-Reset nur via Stock-eRecovery
   und nur nach Backup; nie TWRP-userdata-Wipe auf diesem Gerät.
7. **Im Zweifel: erst Diagnose-ZIP, nie flashen.** Geschwärzte Logs in
   Discussion teilen, dann erneut versuchen.

### FASTBOOT&RESCUE MODE

- **PHONE Unlocked** = Bootloader voll entsperrt. Perfekt.
- **FRP Unlock** = Werksreset-Schutz entsperrt. Perfekt.
- Dieser Bildschirm **ist** der Fastboot-Modus. Er bleibt, bis du
  `fastboot reboot` oder `fastboot flash ...` + Reboot ausführst.

Wenn der PC das Handy hier **nicht** sieht:

1. `fastboot devices` — eine Seriennummer muss erscheinen.
2. Wenn leer (Windows): Geräte-Manager → `Android`/`Fastboot` mit gelbem
   Ausrufezeichen → HiSuite-Treiber (oder Google-USB-Treiber) installieren,
   anderen USB-Port (lieber USB 2.0), anderes Kabel; HiSuite danach schließen
   (kann Fastboot blockieren).
3. Linux: udev-Regeln für Huawei `12d1` oder einmal mit `sudo` testen;
   `lsusb` muss ein Huawei-Gerät zeigen.
4. `adb` sieht das Handy auf diesem Bildschirm **nicht** — normal
   (ADB = Android läuft, Fastboot = dieser Bildschirm; nie beides).

### `fastboot flash recovery_ramdisk` schlägt fehl — erst das sammeln

Nicht blind wiederholen. Das Tool loggt die exakte Geräte-Antwort. Sammle:

1. Exakten Befehl + komplette Ausgabe aus `logs/toolkit-<stamp>.log`
   (Zeilen ab `>> fastboot flash recovery_ramdisk`).
2. Ausgabe von `fastboot getvar partition-size:recovery_ramdisk` und
   `fastboot getvar partition-type:recovery_ramdisk`.
3. Ausgabe von `fastboot devices` und deine Fastboot-Version
   (`fastboot --version`; Minimal-ADB-Bundles sind oft uralt — lieber Google
   platform-tools oder `Setup-TrebleToolkit.bat`).
4. Typische Ursachen der Reihe nach:
   - **Treiber / kein Gerät** (`< waiting for any device >` endlos) → siehe oben.
   - **Falsche Datei**: nicht das Magisk-gepatchte Image, oder ein `boot.img`
     (P10 braucht gepatchte `RECOVERY_RAMDISK`, nie `boot`/`recovery`).
   - **Unverifiziertes Profil / Safety-Gate** → `DO NOT FLASH` ist korrekt;
     erst die FAIL-Zeilen beheben (meist Backup oder Firmware-Baseline).
   - **USB/Strom**: Hub, USB-3.0-Eigenheiten, Kabel — direkter USB-2.0-Port.
   - **HiSuite offen** unter Windows kann das Gerät belegen; schließen, erneut.
5. Log-Zeilen (Seriennummern schwärzen) in einer Discussion teilen — dann sieht
   man, ob das Gerät mit `FAILED (remote: ...)` abgelehnt hat und warum.

### `FAILED (remote: Command not allowed)` bei getvar

Normales Huawei-Verhalten, **kein** Lock-Beweis. Das Tool arbeitet mit
`/dev/block/by-name` + `ro.boot.*` weiter.

### `FLASH RESULT: FAILED` / `UNCLEAR` nach Flash

Seit v2.12.2 endet jeder Flash/Erase mit einer Urteil-Zeile: `OK (N OKAY,
Zeit)`, `FAILED` (mit Fehlerzeilen + Ursachen-Hinweisen) oder `UNCLEAR`
(kein FAILED, aber auch kein Finished — vor Reboot manuell verifizieren).
Fortschritts-Wörter wie `Writing` allein gelten nie als Erfolg; FAILED
sticht alles. Voller Raw-Output bleibt im Session-Log (`logs/`).

### Online-Start scheitert (403 / `iex`-Fehler)

- `403` von `api.github.com`: unauthentifiziertes Rate-Limit (60/h pro IP)
  oder fehlender User-Agent. Seit v2.13.2 brauchen Bootstraps die API im
  Normalweg gar nicht (eigene Version / raw `VERSION`, API nur Fallback).
- `Split-Path ... NULL` / `Unknown command: @` unter `irm | iex`: gefixt in
  v2.14.1 (iex-sichere Pfadauflösung, korrektes Splatting, harter Exit statt
  degradiertem Weiterlauf). Robust geht immer: Release-ZIP laden, entpacken,
  `Start-TrebleToolkit.bat` (oder
  `powershell -File scripts/Treble-Toolkit.ps1 ...`).

### Bootloop nach Flash

In Fastboot bleiben → Menü **Restore / Unroot** (oder CLI `restore`):
Original-`recovery_ramdisk` (hash-geprüft) zurück → `fastboot reboot`.
Nur eine Partition — das GSI bleibt unangetastet.

### Touchscreen-Ränder tot nach GSI-Boot

Braucht erst Root, dann als Root: `adb shell su -c "stop aptouch"`
(persistent per Boot-Skript oder GSI_Generic_Fix-Magisk-Modul).

### Kein Ton nach Magisk-Modulen (z. B. Viper4Android)

Audio-Mods patchen die Audio-Kette und können ein GSI **komplett stumm**
zurücklassen — auch nach Deinstallation der App, weil das Magisk-Modul aktiv
bleibt. Recovery ohne Neuflash:

1. Gerootet booten (Vol-Up + Power), Magisk freigeben, dann **alle** Module
   auf einmal entfernen (funktionierende später einzeln neu):
   `adb shell su -c "magisk --remove-modules"` → Reboot.
2. Immer noch stumm? Kette prüfen (braucht Root):
   `adb shell su -c "dumpsys media.audio_flinger | grep -i -m5 output"`,
   `adb shell su -c "ls /dev/snd/; ls -l /dev/nxp_smartpa_dev"`,
   `adb shell su -c "dmesg 2>&1 | grep -i -m10 -E 'audio|sound|smartpa'"`,
   `adb shell getprop | grep -i audio`.
3. Vorbeugung: `/data/adb/modules` sichern vor Audio-Mods
   (`adb pull /data/adb/modules`), Module einzeln mit Reboot + Toncheck
   aktivieren, Tool-Ramdisk-Backup aktuell halten.
4. Bootloop nach Modul: Beim Magisk-Boot Vol-Down halten für **einen
   modulfreien Start**, Übeltäter entfernen, normal rebooten.
   Letzter Ausweg: Tool-Restore (Original-Ramdisk zurück).
