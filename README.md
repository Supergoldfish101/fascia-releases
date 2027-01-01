<div align="center">

<img src="fascia.png" alt="" width="96">

# Fascia

**Station control for the Yaesu FT-710: the radio, digital modes, a station log and band conditions in one program.**

<a href="https://github.com/Supergoldfish101/fascia-releases/releases/download/v0.1.84/Fascia_0.1.84_x64-setup.exe"><img src="download.svg" alt="Download Fascia for Windows" width="280"></a>

Version 0.1.84 · Windows 10 and 11, 64-bit · 25 MB installer · [Release notes](https://github.com/Supergoldfish101/fascia-releases/releases/latest)

<img src="radio.png" alt="Fascia's radio screen: the FT-710's scope, waterfall and controls, with the station log below" width="860">

<br><br>

</div>

> [!NOTE]
> **Windows will warn you about the installer** because it isn't signed with a paid certificate. When you see "Windows protected your PC", choose **More info → Run anyway**. You can [check the download](#check-the-download) first.

## What it does

- **Radio.** Scope and waterfall, all the controls and settings, memories, a recorder, an SWR sweep, and a CW decoder with a second engine for weak signals.
- **Digital modes.** RTTY, PSK and SSTV are built in, and **What's this signal?** names what you hear. WSJT-X, JTDX, MSHV and Decodium work beside it, with a roster, alerts and a globe.
- **Station log.** ADIF, QRZ and LoTW, contests, and activations for POTA, SOTA and WWFF, with a map of what you've worked.
- **PropDeck.** Band conditions, reliability maps and path forecasts by VOACAP. The DX cluster, DXpeditions, activators, satellites and PSK Reporter on one map. Beacons, nets, the sun and moon, and lightning near you.
- **Antennas.** Place your wires and fixed beams on a globe for the forecasts, and turn a beam with Meridian, `rotctld`, PstRotator and most popular rotator controllers.

Use it on the desktop, or from a browser or phone.

<img src="propdeck.png" alt="PropDeck in Fascia, with a world map showing the chance of a contact on 20 metres, the stations heard and those of the DX cluster" width="860">

## What you need

- 64-bit Windows 10 or 11, and administrator rights to install.
- A Yaesu FT-710, connected by USB or through the SCU-LAN10. Fascia supports no other radio yet.
- For USB, the radio's driver (Silicon Labs CP210x).
- For the scope over USB, **SCU-LAN10** set to ON in the radio's menu, under OPERATION SETTING, GENERAL. FTDI's USB driver is needed too; Windows Update usually installs it.

## First start

1. Close any other program that uses the radio's COM port. WSJT-X and loggers connect [through Fascia](#with-wsjt-x) instead.
2. Open **Radio › Radio link** and choose USB or the SCU-LAN10. No radio handy? Choose **Demo** to look around.
3. Open **PropDeck › Setup** and enter your call sign and grid square. Forecasts, headings and distances need them.

Press <kbd>Ctrl</kbd> <kbd>K</kbd> to find any control or setting by name.

## With WSJT-X

1. In Fascia, open **Radio › Hamlib server** and turn it on.
2. In WSJT-X, open **Settings › Radio**: rig **Hamlib NET rigctl**, network server `127.0.0.1:4532`, PTT method **CAT**, mode **Data/Pkt**, split **Fake It**.
3. Under **Settings › Audio**, choose the radio's own sound card for input and output.
4. Under **Settings › Reporting**, set the UDP server to `127.0.0.1` and its port to `2237`, and tick **Accept UDP requests**.
5. On Fascia's **WSJT-X** screen, press **Listen to it**.

JTDX, MSHV and Decodium work the same way. Fascia's screen ticks off each setting as it starts working.

## On a phone or another computer

1. Open **Radio › Accounts** and add an account for each person.
2. Open **Radio › Remote access**, choose **Tailscale** or **Home network**, and turn it on. Tailscale works from anywhere. Home network works on your Wi-Fi only, and the browser warns once about its certificate.
3. Open the link it shows in the phone's browser and sign in.

Don't open a port on your router for Fascia. Use Tailscale to reach it from outside.

## Transmitting safely

Fascia can key your transmitter. It stops transmitting when the program or browser that keyed it goes away, and after the radio's own time-out, or three minutes if that is off. Keep an antenna or dummy load connected, and stay at the station while anything can transmit.

The same goes for a rotator. Those other than Meridian were tried only against pretend controllers, so watch the antenna until you have seen yours turn and stop.

## What it asks the internet for

The radio, the log and the decoders work offline. PropDeck fetches its numbers and lists from the [services below](#thanks-to).

- **Your call sign** goes to three of them, and only after you turn them on: PSK Reporter, which also gets your grid square; WWFF, for its list of activators; and the DX cluster, which you sign in to with it.
- **The DX cluster** isn't encrypted, whichever program you use. If yours asks for a password, don't use one you have elsewhere. A spot you send goes out worldwide under your call sign, and only when you press **Send**.
- **QRZ and LoTW** are used only once you set them up.
- **Lightning** near you is watched from the start, once your grid square is set. **PropDeck › Setup** turns it off, and the maps have their own switch. It is a heads-up, not a safety warning: strikes can arrive late or be missing.

## Updating

Run the new installer over your current version. Your settings and log are kept. If you run Fascia as a Windows service and setup asks whether to register it again, answer **Yes**.

## If something goes wrong

| What you see | What to check |
| --- | --- |
| `Not connected; retrying` over USB | Close other programs that use the COM port. The speed must match the radio's CAT RATE; Fascia starts with 38400. |
| `Not connected; retrying` over the SCU-LAN10 | Check its address, and that no other program is signed in to it. |
| No COM port in the list | Switch the radio on and install its USB driver, then open **Radio link** again. |
| No scope over USB | Set **SCU-LAN10** to ON in the radio's menu, and close other programs that read the scope. |

Still stuck, or found a bug? [Open an issue](https://github.com/Supergoldfish101/fascia-releases/issues) with your Fascia version and how the radio is connected. Fascia keeps a week of logs in `%LOCALAPPDATA%\Fascia\logs`. Read them before you attach one, because issues are public.

## Check the download

Run this in PowerShell in your download folder, and compare the result with the `.sha256` file on the [release page](https://github.com/Supergoldfish101/fascia-releases/releases/latest):

```powershell
Get-FileHash .\Fascia_0.1.84_x64-setup.exe -Algorithm SHA256
```

## Uninstall

Choose **Settings → Apps → Installed apps → Fascia → Uninstall**. Your settings and log stay on your PC unless you choose to delete them.

## Thanks to

- **Sun and space weather:** NOAA's Space Weather Prediction Center. Pictures of the sun are courtesy of NASA/SDO and the AIA, EVE, and HMI science teams; the moon is from NASA's Scientific Visualization Studio.
- **Propagation:** [KC2G](https://prop.kc2g.com/) and the Global Ionosphere Radio Observatory for the MUF maps, and VOACAP by NTIA/ITS, in James Watson's port.
- **On the air:** [PSK Reporter](https://pskreporter.info/) and M0LTE's live feed, [NG3K](https://www.ng3k.com/Misc/adxo.html) for the DXpeditions, [POTA](https://pota.app/), [SOTA](https://www.sota.org.uk) and [WWFF](https://wwff.co/), and the operators who run the DX clusters.
- **Satellites:** [CelesTrak](https://celestrak.org) and AMSAT.
- **Lightning:** [Blitzortung.org](https://www.blitzortung.org) and its contributors (CC BY-SA 4.0).

The licenses of everything inside Fascia are in the `licences` folder where it is installed.

---

<sub>Fascia is independent software, not made, endorsed or supported by the radio's manufacturer. Yaesu and FT-710 are trademarks of Yaesu Musen Co., Ltd. Other product names belong to their owners. This repository holds the installers only.</sub>
