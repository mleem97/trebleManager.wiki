# FAQ (short — full version: [FAQ](../blob/main/FAQ.md))

<a id="en"></a>
## English

- **Stock or custom recovery for Magisk?** Always stock `RECOVERY_RAMDISK.img`
  from EMUI 9.1 `UPDATE.APP`. GSIs contain none.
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

- **Stock- oder Custom-Recovery für Magisk?** Immer Stock-`RECOVERY_RAMDISK.img`
  aus EMUI-9.1-`UPDATE.APP`. GSIs enthalten keine.
- **Macht das Tool alles?** Ja, geführt (Wizard/CLI), mit drei manuellen
  Punkten: Magisk-Patch am Handy, Vol-Up + Power-Boot, getippte Bestätigungen.
- **Komplettes ROM?** Ja, geführt (`flash-system`, nur verifizierte Profile,
  nie Auto-Wipe).
- **Zurück zu Stock?** Unroot jederzeit via Restore (geprüfter Original-Slot);
  Voll-Stock via HiSuite/Full-Firmware.
- **Touchscreen-Ränder tot?** Nach Root: `adb shell su -c "stop aptouch"`.
- **Flash scheitert?** Siehe [Troubleshooting](Troubleshooting) — erst exakte Log-Zeilen sammeln.
- **Bevorzugter Root?** Magisk-Recovery; Alternativen: via-TWRP, phh-su, KernelSU (nur v0.9.2).
