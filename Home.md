# trebleManager Wiki

> Huawei P10 root + ROM guide. Every page is bilingual: **English first, Deutsch danach**.
> Jedes Kapitel ist zweisprachig: **zuerst Englisch, dann Deutsch**.

## Start here / Hier starten

1. **[Root-Guide](Root-Guide)** — full Magisk root walkthrough / komplette Root-Anleitung
2. **[ROM-Install](ROM-Install)** — install a GSI / custom ROM system image
3. **[TWRP-Guide](TWRP-Guide)** — TWRP path (shares the slot with Magisk)
4. **[Troubleshooting](Troubleshooting)** — rescue screen, flash failures, drivers, bootloop
5. **[FAQ](FAQ)** — short answers + link to full [FAQ](../blob/main/FAQ.md)

## Your device state (from your photo) / Dein Gerätestatus (von deinem Foto)

```
FASTBOOT&RESCUE MODE
PHONE Unlocked
FRP Unlock
```

This is the **ideal state**: bootloader fully unlocked, FRP unlocked, device in
fastboot. On the PC, `fastboot devices` must now list your serial. If it does not,
see [Troubleshooting](Troubleshooting) (drivers) — the phone side is already perfect.

Das ist der **Idealzustand**: Bootloader voll entsperrt, FRP entsperrt, Gerät in
Fastboot. Auf dem PC muss `fastboot devices` jetzt deine Seriennummer zeigen.
Wenn nicht, siehe [Troubleshooting](Troubleshooting) (Treiber) — die
Handyseite ist bereits perfekt.

## Tool

- Repo: [mleem97/trebleManager](https://github.com/mleem97/trebleManager)
- Direct run (no files): see [README](../blob/main/README.md#run-directly-from-the-internet)
- Offline release ZIP + `.sha256` on the [Releases](https://github.com/mleem97/trebleManager/releases) page
