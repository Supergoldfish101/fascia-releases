<img src="fascia.png" alt="" width="84">

# Fascia

Station control for the **Yaesu FT-710** on Windows, by VE6KIX: the radio, digital modes, a station log and band conditions in one program. Use it on the desktop, or from a browser or phone.

**[Download Fascia 0.1.79](https://github.com/Supergoldfish101/fascia-releases/releases/download/v0.1.79/Fascia_0.1.79_x64-setup.exe)** · [Releases and checksums](https://github.com/Supergoldfish101/fascia-releases/releases)

![The radio screen in Fascia, on its demo radio](radio.png)

## Install or update

You need 64-bit Windows 10 or 11 and administrator rights. Run the setup file; it installs to `C:\Program Files\Fascia`. To update, run the newer one. Your settings and log are kept.

The installer is unsigned, so Windows shows "Windows protected your PC". Choose **More info**, then **Run anyway**. To check the file first, run this in PowerShell in your download folder and compare the result with the `.sha256` file of the same release:

```powershell
Get-FileHash .\Fascia_0.1.79_x64-setup.exe -Algorithm SHA256
```

## First start

1. Open **Radio › Radio link** and choose USB or the SCU-LAN10. **Demo** there is a pretend radio, to look around without one.
2. For USB you need the radio's USB driver (Silicon Labs CP210x). For the scope over USB, also set **SCU-LAN10** to ON in the radio's menu: OPERATION SETTING, GENERAL.
3. Open **PropDeck › Setup** and enter your call sign and grid square. Forecasts, headings and distances need them.

**Ctrl+K** finds any control or setting by name.

## What is in it

- **Radio:** scope and waterfall, all the controls and settings, memories, a recorder, an SWR sweep, and a CW decoder with a second engine for weak signals.
- **Digital:** RTTY, PSK and SSTV built in, and **What's this signal?** names what you hear. WSJT-X, JTDX, MSHV and Decodium work beside it through its Hamlib server, with a roster, alerts and a globe.
- **Log:** ADIF, QRZ and LoTW, activations for POTA, SOTA and WWFF, contests, and a map of what you worked.
- **PropDeck:** band conditions, reliability maps and path forecasts by VOACAP, DXpeditions, activators, satellites, PSK Reporter, beacons, nets, the sun and moon, and lightning near you.
- **Antenna:** turns a beam through a Meridian rotator controller.

![PropDeck in Fascia, with a reliability map](propdeck.png)

## What it asks the internet for

The radio, the log and the decoders work offline. PropDeck fetches its numbers and lists from the services below. Two of them learn your call sign, and only after you turn them on: PSK Reporter, which also gets your grid square, and WWFF, for the list of activators. QRZ and LoTW are used only once you set them up. Lightning is on from the start when your grid square is set; **PropDeck › Setup** turns the warning off, and the map has its own switch.

Lightning is a heads-up, not a safety warning: strikes can arrive late or be missing.

## Thanks to

NOAA's Space Weather Prediction Center · [KC2G](https://prop.kc2g.com/) and the Global Ionosphere Radio Observatory for the MUF maps · courtesy of NASA/SDO and the AIA, EVE, and HMI science teams for the sun · NASA's Scientific Visualization Studio for the moon · [PSK Reporter](https://pskreporter.info/) and M0LTE's live feed · [NG3K](https://www.ng3k.com/Misc/adxo.html) for the DXpeditions · [POTA](https://pota.app/), [SOTA](https://www.sota.org.uk) and [WWFF](https://wwff.co/) · [CelesTrak](https://celestrak.org) and AMSAT · [Blitzortung.org](https://www.blitzortung.org) and its contributors for lightning (CC BY-SA 4.0) · VOACAP by NTIA/ITS, in James Watson's port.

The licenses of everything inside Fascia are in the folder `licences` where it is installed.

## Uninstall

**Settings → Apps → Installed apps → Fascia → Uninstall.** Your settings and log stay on your PC unless you choose to delete them.

---

Fascia is independent software compatible with the Yaesu FT-710. It is not made, endorsed or supported by the radio's manufacturer. Yaesu and FT-710 are trademarks of Yaesu Musen Co., Ltd.

This repository holds the installers only.
