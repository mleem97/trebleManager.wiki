# Root-Guide (Huawei P10, Magisk via recovery_ramdisk)

<a id="en"></a>
## English — complete walkthrough

Goal: root an already installed TrebleDroid/LineageOS GSI (or stock EMUI) by
patching the **stock** `RECOVERY_RAMDISK.img` with Magisk and flashing it to
`recovery_ramdisk`. Your GSI (`system`/`vendor`) is never touched.

### 0. First run (once per PC)

- Windows: double-click `Setup-TrebleToolkit.bat` (auto-UAC, execution policy,
  installs ADB/fastboot + optional scrcpy into user PATH, saves `data/config.json`).
- Linux: `./scripts/treble-toolkit.sh` (needs `adb`, `fastboot`).
- Start: `Start-TrebleToolkit.bat` or
  `powershell -ExecutionPolicy Bypass -File .\scripts\Treble-Toolkit.ps1`.

### 1. Detect — is the phone visible?

Menu **Step 1** (or CLI `detect`). Two states exist, never both:

- Android running → `adb devices` shows `... device` (confirm the on-phone dialog).
- FASTBOOT&RESCUE MODE (white screen, PHONE Unlocked) → `fastboot devices`
  shows the serial. `adb` sees nothing here — normal.

### 2. Analyze — what is really there?

Menu **Step 2** (or CLI `analyze`). Read-only. It shows OS class
(TrebleDroid-GSI, Lineage version if present), partitions
(`recovery_ramdisk` must appear in `/dev/block/by-name`), boot state, and an
**Android 13 warning on P10/Plus** (SIM/signal may fail — Android 10 GSIs are
the stable daily drivers on Kirin 960). A running LineageOS is a valid start;
it only hides the Huawei base, which step 3 reconstructs.

### 2b. Which system is on the phone? (asked once, remembered)

After Analyze the tool asks in plain words: **Stock EMUI, a supported ROM
from the list, or other**. Researched-broken ROMs are shown but cannot be
selected. The answer is saved and decides everything:

- **Stock EMUI** → patch base = stock `UPDATE.APP` recovery (steps 3–4 as below).
- **Custom ROM** → patch base MUST come from **that ROM's package** via
  recovery export (`data/roms/` → `data/recovery/`). Steps 3–4 are skipped
  visibly (`[SKIP]`). **A stock-based patched image will NOT boot on a
  custom ROM.** Change the answer anytime: Analyze → `[C]`, or CLI
  `rom list` / `rom set <number>`.

The wizard then asks your goal in plain words (**root only / install ROM /
back to stock**) and runs only the steps that apply.

### 3. Firmware — which stock base?

Menu **Step 3** (or CLI `firmware`). Enter the original EMUI firmware, e.g.
`VTR-L29 9.1.0.297(C432E5R1P9)` (example, not exclusive — region/CUST must
match your device). The compatibility check is strict on model family
(VTR vs VKY) and warns on submodel/region/EMUI drift. Optional: **stock
firmware downloader** with progress (`[D]` in step 3, or CLI `download
--firmware-file <URL> --yes`) into `data/firmware/`.

### 4. Extract — get RECOVERY_RAMDISK.img

Menu **Step 4** (or CLI `extract`). Take `UPDATE.APP` from the full firmware,
extract `RECOVERY_RAMDISK.img` (sometimes named `RECOVERY_RAMDIS.img` — keep the
exact name) with huawei-update-extractor/splitupdate into `data/firmware/`.
The tool validates size, SHA-256/512, and header. **Never** use a `boot.img`
or a GSI image here — GSIs contain no Huawei recovery ramdisk.

### 5. Patch — real Magisk patch on the phone

Menu **Step 5** (or CLI `patch`). The tool stages the patch-base image —
stock recovery on Stock EMUI, **your ROM's exported image on a custom ROM
(red rule box, never stock)** — to `data/magisk/to-patch/` with instructions, you copy it to the phone
(`adb push ... /sdcard/Download/`), open the **Magisk app → Install →
Select and Patch a File**, then pull the result back
(`adb pull /sdcard/Download/magisk_patched-*.img data/magisk/`).
Register the file in the tool — it **rejects** anything whose hash equals
stock (no fake patching). Magisk APK: official GitHub releases only.

### 6. Backup — mandatory

Menu **Step 6** (or CLI `backup`). Stores the original under
`backups/<MODEL>/recovery_ramdisk/<stamp>/` with `original.img`,
`metadata.json`, `sha256.txt`. Without a backup there is no flash — by design.

### 7. Flash — only through the safety gate

Menu **Step 7** (or CLI `flash --image <patched> --yes`). The 9-point check
(model, verified profile, partition, image, hash, size, firmware compat,
backup, live fastboot, patched ≠ stock) must be all green, otherwise
**DO NOT FLASH**. Then typed double confirmation (`FLASH` + `YES`) and:

```
fastboot flash recovery_ramdisk magisk_patched.img
```

If this step fails for you, do not guess — see
[Troubleshooting](Troubleshooting) (collect the exact log lines first).

### 8+9. Reboot + verify — the Huawei way

- Power off. Hold **Vol-Up + Power until the Huawei logo**, then release
  (Magisk boot cheat, not persistent — normal power-on boots unrooted).
- Grant root in the Magisk app when asked (first boot takes a while).
- Menu **Step 8+9** (or CLI `verify`) checks `which su`, `su -c id`,
  `magisk -v`. Only `uid=0` counts as `ROOTED` — a booting Android alone
  never does. Fix touchscreen edges afterwards if needed:
  `adb shell su -c "stop aptouch"`.

### Restore — back to unrooted any time

Menu **Restore / Unroot** (or CLI `restore`): hash-verified original
`recovery_ramdisk` is flashed back (same confirmations). Safe Restore Mode =
one partition only.

---

<a id="de"></a>
## Deutsch — komplette Anleitung

Ziel: bereits installiertes TrebleDroid/LineageOS-GSI (oder Stock-EMUI) rooten,
indem das **Stock**-`RECOVERY_RAMDISK.img` mit Magisk gepatcht und nach
`recovery_ramdisk` geflasht wird. Das GSI (`system`/`vendor`) wird nie angefasst.

### 0. Erster Start (einmal pro PC)

- Windows: `Setup-TrebleToolkit.bat` doppelklicken (Auto-UAC, ExecutionPolicy,
  installiert ADB/fastboot + optional scrcpy in User-PATH, speichert
  `data/config.json`).
- Linux: `./scripts/treble-toolkit.sh` (braucht `adb`, `fastboot`).
- Start: `Start-TrebleToolkit.bat` oder
  `powershell -ExecutionPolicy Bypass -File .\scripts\Treble-Toolkit.ps1`.

### 1. Detect — ist das Handy sichtbar?

Menü **Step 1** (oder CLI `detect`). Zwei Zustände, nie beide:

- Android läuft → `adb devices` zeigt `... device` (Dialog am Handy bestätigen).
- FASTBOOT&RESCUE MODE (weißer Bildschirm, PHONE Unlocked) → `fastboot devices`
  zeigt die Seriennummer. `adb` sieht hier nichts — normal.

### 2. Analyse — was ist wirklich da?

Menü **Step 2** (oder CLI `analyze`). Nur lesend. Zeigt OS-Klasse
(TrebleDroid-GSI, Lineage-Version falls vorhanden), Partitionen
(`recovery_ramdisk` muss in `/dev/block/by-name` stehen), Boot-Status und eine
**Android-13-Warnung auf P10/Plus** (SIM/Signal kann fehlen — Android-10-GSIs
sind die stabilen Daily Driver auf Kirin 960). Laufendes LineageOS ist ein
gültiger Start; es versteckt nur die Huawei-Basis, die Step 3 rekonstruiert.

### 2b. Welches System ist auf dem Handy? (einmal gefragt, gemerkt)

Nach Analyse fragt das Tool in klaren Worten: **Stock-EMUI, supported ROM
aus der Liste, oder andere**. Nachweislich kaputte ROMs stehen dabei, sind
aber nicht wählbar. Die Antwort wird gespeichert und entscheidet alles:

- **Stock-EMUI** → Patch-Basis = Stock-`UPDATE.APP`-Recovery (Steps 3–4 unten).
- **Custom-ROM** → Patch-Basis MUSS aus **diesem ROM-Paket** kommen, via
  Recovery-Export (`data/roms/` → `data/recovery/`). Steps 3–4 werden
  sichtbar übersprungen (`[SKIP]`). **Ein Stock-basiertes Image bootet auf
  einem Custom-ROM NICHT.** Antwort ändern jederzeit: Analyse → `[C]`, oder
  CLI `rom list` / `rom set <Nummer>`.

Danach fragt der Wizard das Ziel in Alltagssprache (**nur Root / ROM
installieren / zurück zu Stock**) und läuft nur passende Steps.

### 3. Firmware — welche Stock-Basis?

Menü **Step 3** (oder CLI `firmware`). Originale EMUI-Firmware eingeben, z. B.
`VTR-L29 9.1.0.297(C432E5R1P9)` (Beispiel, nicht exklusiv — Region/CUST muss
zum Gerät passen). Modellfamilie (VTR vs VKY) strikt, Rest mit WARN. Optional:
**Stock-Downloader** mit Fortschritt (`[D]` in Step 3, oder CLI `download
--firmware-file <URL> --yes`) nach `data/firmware/`.

### 4. Extrahieren — RECOVERY_RAMDISK.img beschaffen

Menü **Step 4** (oder CLI `extract`). Aus der Full-Firmware `UPDATE.APP`
nehmen, `RECOVERY_RAMDISK.img` (heißt teils `RECOVERY_RAMDIS.img` — exakten
Namen behalten) per Huawei-Update-Extractor nach `data/firmware/` extrahieren.
Das Tool prüft Größe, SHA-256/512, Header. **Nie** `boot.img` oder GSI-Image
hier verwenden — GSIs enthalten keine Huawei-Recovery-Ramdisk.

### 5. Patchen — echter Magisk-Patch am Handy

Menü **Step 5** (oder CLI `patch`). Das Tool legt die Patch-Basis bereit —
Stock-Recovery bei Stock-EMUI, **bei Custom-ROM das exportierte Image DEINES
ROMs (rote Regel-Box, niemals Stock)** — nach `data/magisk/to-patch/` mit
Anleitung. Du kopierst es aufs Handy
(`adb push ... /sdcard/Download/`), öffnest **Magisk-App → Installieren →
Datei auswählen und patchen**, holst das Ergebnis zurück
(`adb pull /sdcard/Download/magisk_patched-*.img data/magisk/`).
Im Tool registrieren — Hash-gleich-Basis wird **abgelehnt** (kein Fake-Patch).
Magisk-APK nur von offiziellen GitHub-Releases.

### 6. Backup — Pflicht

Menü **Step 6** (oder CLI `backup`). Original unter
`backups/<MODELL>/recovery_ramdisk/<Stempel>/` mit `original.img`,
`metadata.json`, `sha256.txt`. Ohne Backup kein Flash — so gewollt.

### 7. Flashen — nur durchs Safety-Gate

Menü **Step 7** (oder CLI `flash --image <patched> --yes`). 9-Punkte-Check
(Modell, verifiziertes Profil, Partition, Image, Hash, Größe, Firmware,
Backup, live Fastboot, gepatcht ≠ Stock) muss grün sein, sonst
**DO NOT FLASH**. Dann doppelte Bestätigung (`FLASHEN`+`JA`) und:

```
fastboot flash recovery_ramdisk magisk_patched.img
```

Wenn genau dieser Schritt bei dir scheitert, nicht raten — siehe
[Troubleshooting](Troubleshooting) (erst exakte Log-Zeilen sammeln).

### 8+9. Reboot + Verify — auf Huawei-Art

- Ausschalten. **Vol-Up + Power bis Huawei-Logo** halten, dann loslassen
  (Magisk-Boot-Cheat, nicht persistent — normaler Start = ungerootet).
- Root in Magisk-App freigeben (Erstboot dauert).
- Menü **Step 8+9** (oder CLI `verify`) prüft `which su`, `su -c id`,
  `magisk -v`. Nur `uid=0` zählt als `ROOTED` — bootendes Android allein nie.
  Danach ggf. Touchscreen-Ränder fixen:
  `adb shell su -c "stop aptouch"`.

### Restore — jederzeit zurück zu ungerootet

Menü **Restore / Unroot** (oder CLI `restore`): hash-geprüftes Original-
`recovery_ramdisk` zurückflashen (gleiche Bestätigungen). Safe Restore =
eine Partition, sonst nichts.
