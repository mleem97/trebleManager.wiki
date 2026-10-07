# FAQ (short — full version: [FAQ](../blob/main/FAQ.md))

<a id="en"></a>
## English

- **Stock or custom recovery for Magisk?** It depends on what is ON your
  phone (the tool asks once and remembers): **Stock EMUI** → stock
  `RECOVERY_RAMDISK.img` from EMUI 9.1 `UPDATE.APP`. **Custom ROM** → the
  image exported from **that ROM's package** (recovery export) — never
  stock, a stock-based image will NOT boot there. GSIs contain no recovery.
- **What does the wizard ask?** First your system (Stock/supported ROM/other),
  then your goal in plain words (root only / install ROM / back to stock).
  Inapplicable steps are shown as `[SKIP]` with reasons, never run silently.
- **How do I start with zero files?** CMD one-liner (see README Instant
  Execute) or `Run-FromGitHub.bat`; Linux: `run-from-github.sh`. Tests too:
  `irm .../tests/Test-Parsers.ps1 | iex`, `curl .../tests/test-parsers.sh | bash`.
- **Does the tool do everything?** Yes, guided (wizard/CLI), with three manual
  points: on-device Magisk patch, Vol-Up + Power boot, typed confirmations.
- **Full ROM install?** Yes, guided (`flash-system`, verified profiles only,
  never auto-wipe).
- **Back to stock?** Unroot any time via Restore (verified original slot);
  full stock return via HiSuite/full firmware.
- **Touchscreen edges dead?** After root: `adb shell su -c "stop aptouch"`.
- **Flash fails?** See [Troubleshooting](Troubleshooting) — collect exact log lines first.
- **Preferred root?** Magisk recovery_ramdisk; alternatives: via-TWRP, phh-su, KernelSU (v0.9.2 only).

<a id="de"></a>
## Deutsch

- **Stock- oder Custom-Recovery für Magisk?** Kommt drauf an, was AUF dem
  Handy ist (Tool fragt einmal, merkt es sich): **Stock-EMUI** →
  Stock-`RECOVERY_RAMDISK.img` aus EMUI-9.1-`UPDATE.APP`. **Custom-ROM** →
  Image aus **diesem ROM-Paket** (Recovery-Export) — niemals Stock, bootet
  dort NICHT. GSIs enthalten keine Recovery.
- **Was fragt der Wizard?** Erst dein System (Stock/supported ROM/andere),
  dann dein Ziel in Alltagssprache (nur Root / ROM installieren / zurück zu
  Stock). Unzutreffendes steht als `[SKIP]` mit Grund dabei, läuft nie still.
- **Start ohne Dateien?** CMD-Einzeiler (README Instant Execute) oder
  `Run-FromGitHub.bat`; Linux: `run-from-github.sh`. Auch Tests:
  `irm .../tests/Test-Parsers.ps1 | iex`, `curl .../tests/test-parsers.sh | bash`.
- **Macht das Tool alles?** Ja, geführt (Wizard/CLI), mit drei manuellen
  Punkten: Magisk-Patch am Handy, Vol-Up + Power-Boot, getippte Bestätigungen.
- **Komplettes ROM?** Ja, geführt (`flash-system`, nur verifizierte Profile,
  nie Auto-Wipe).
- **Zurück zu Stock?** Unroot jederzeit via Restore (geprüfter Original-Slot);
  Voll-Stock via HiSuite/Full-Firmware.
- **Touchscreen-Ränder tot?** Nach Root: `adb shell su -c "stop aptouch"`.
- **Flash scheitert?** Siehe [Troubleshooting](Troubleshooting) — erst exakte Log-Zeilen sammeln.
- **Bevorzugter Root?** Magisk-Recovery; Alternativen: via-TWRP, phh-su, KernelSU (nur v0.9.2).
