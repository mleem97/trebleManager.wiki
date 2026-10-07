# trebleManager Wiki

<a id="en"></a>
> This wiki guides every user from 0 to 100 — no prior screenshots, logs, or
> device state needed. Pick your goal below.

## 🇬🇧 Choose your flow (start at zero)

| # | Goal | Path |
|---|---|---|
| 1 | **Analyze + prepare device** (know what you have, change nothing) | [Root-Guide](Root-Guide#en) steps 0–2, or tool: `detect` → `analyze` |
| 2 | **Rooting** (Magisk on current system) | [Root-Guide](Root-Guide#en) steps 0–9 |
| 3 | **Rooting + custom ROM** (install GSI, then root) | [ROM-Install](ROM-Install#en), then [Root-Guide](Root-Guide#en) steps 2–9 |
| 4 | **Root + custom ROM + recovery** (TWRP in the mix) | [ROM-Install](ROM-Install#en) → [TWRP-Guide](TWRP-Guide#en) → [Root-Guide](Root-Guide#en) (read the shared-slot warning first) |
| 5 | **Recover original firmware** (unroot, keep system + data) | [Restore-Guide](Restore-Guide#en) flow A |
| 6 | **Full reset + wipe to original** (whole phone back to stock) | [Restore-Guide](Restore-Guide#en) flow B |

Every destructive step in the tool needs a **typed double confirmation**
(`FLASH` + `YES` / `RESTORE` + `YES`); wipes additionally ask on the phone.
Nothing here runs silently — see [Troubleshooting](Troubleshooting#en) if a step fails.

Before anything else the tool runs a **preflight**: missing tools block the
menu with a fix path (never a silent failure later). Pick a **goal** and the
planner shows the ordered steps with live checks first; progress persists and
can be **resumed**; failures stop controlled (diagnostic → restore → abort).
`status --json` exposes the full machine state. Unauthorized/offline devices
and multiple devices are explicit states — the latter needs a target choice.

<a id="de"></a>
> Dieses Wiki führt jeden User von 0 auf 100 — keine Screenshots, Logs oder
> Gerätezustände nötig. Ziel unten wählen.

## 🇩🇪 Flow wählen (bei null starten)

| # | Ziel | Weg |
|---|---|---|
| 1 | **Analysieren + vorbereiten** (wissen was da ist, nichts ändern) | [Root-Guide](Root-Guide#de) Steps 0–2, oder Tool: `detect` → `analyze` |
| 2 | **Rooting** (Magisk aufs laufende System) | [Root-Guide](Root-Guide#de) Steps 0–9 |
| 3 | **Rooting + Custom ROM** (GSI installieren, dann rooten) | [ROM-Install](ROM-Install#de), dann [Root-Guide](Root-Guide#de) Steps 2–9 |
| 4 | **Root + Custom ROM + Recovery** (TWRP dazu) | [ROM-Install](ROM-Install#de) → [TWRP-Guide](TWRP-Guide#de) → [Root-Guide](Root-Guide#de) (Shared-Slot-Warnung zuerst lesen) |
| 5 | **Original-Firmware wiederherstellen** (Unroot, System + Daten bleiben) | [Restore-Guide](Restore-Guide#de) Flow A |
| 6 | **Full Reset + Wipe auf original** (ganzes Handy zurück zu Stock) | [Restore-Guide](Restore-Guide#de) Flow B |

Jeder destruktive Schritt im Tool braucht **getippte Doppel-Bestätigung**
(`FLASHEN` + `JA` / `RESTORE` + `JA`); Wipes fragen zusätzlich am Handy.
Nichts läuft still — bei Fehlern siehe [Troubleshooting](Troubleshooting#de).

Vor allem anderen läuft ein **Preflight**: Fehlende Tools blockieren das Menü
mit Fix-Anleitung (nie stilles Scheitern später). Ziel wählen, der Planner
zeigt erst die geordneten Steps mit Live-Checks; Fortschritt wird gespeichert
und kann **fortgesetzt** werden; Fehler stoppen kontrolliert (Diagnose →
Restore → Abbruch). `status --json` zeigt den kompletten Maschinenzustand.
Unauthorized/Offline/Multi-Geräte sind eigene Zustände — mehrere Geräte
brauchen eine Ziel-Auswahl.

## Know your fastboot screen / Fastboot-Bildschirm erkennen

Huawei phones show a white **FASTBOOT&RESCUE MODE** screen with
`PHONE Unlocked` / `FRP Unlock` when the bootloader is fully unlocked.
That is the ideal starting state for every flow: on the PC,
`fastboot devices` must list your serial. If it does not, see
[Troubleshooting](Troubleshooting#en) (drivers).

Huawei-Handys zeigen einen weißen **FASTBOOT&RESCUE MODE**-Bildschirm mit
`PHONE Unlocked` / `FRP Unlock`, wenn der Bootloader voll entsperrt ist.
Idealer Ausgang für alle Flows: `fastboot devices` muss die Seriennummer
zeigen. Wenn nicht, siehe [Troubleshooting](Troubleshooting#de) (Treiber).

## Tool

- Repo: [mleem97/trebleManager](https://github.com/mleem97/trebleManager)
- Central entry: double-click **`Start-TrebleToolkit.bat`** (admin, setup, TUI)
- Zero files: CMD one-liner from README Instant Execute, or
  `Run-FromGitHub.bat`; Linux: `run-from-github.sh`
- The tool first asks **which system is on your phone** (Stock/supported
  ROM/other) and then your goal in plain words — inapplicable steps show as
  `[SKIP]`; on a custom ROM the patch base always comes from that ROM
- Offline release ZIP + `.sha256` on the [Releases](https://github.com/mleem97/trebleManager/releases) page
