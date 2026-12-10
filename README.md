# SliceLite

A free, simple round meter for your **FlexRadio**, on the
**Waveshare ESP32-S3-Knob-Touch-LCD-1.8**.

On receive it shows the S-meter of the slice you're on. On transmit it shows forward power, SWR and
your mic level. It only *reads* the radio: it never changes anything, and it doesn't take a
SmartSDR client slot.

**Install it from your browser:** https://va3mw.github.io/SliceLite/

<p align="center">
  <img src="docs/screen-rx.png" width="280" alt="Receive: S4, -99 dBm, slice A DIGU, 144.150.000">
  &nbsp;&nbsp;
  <img src="docs/screen-tx.png" width="280" alt="Transmit: 67 W, SWR 1.08, 7.075.151">
</p>
<p align="center"><em>Receive and transmit, captured from the display itself</em></p>

## What it shows

**Receiving**

- The S-meter of the slice you're on, as a bar around the edge, with a peak marker that is held
  for a moment
- The S-unit (S1 to S9, then S9+10 and so on) and the signal level in dBm
- The slice letter, the mode and the frequency
- The name of the SmartSDR station using that slice

**Transmitting**

- Forward power in watts, on a scale that suits the radio: 120 W for the 100 W radios, 600 W for
  the 500 W Aurora. SliceLite tells them apart by the radio's serial number.
- SWR: green below 1.5, amber below 2, red above
- Mic level, with the peak held
- The frequency

It switches between the two by itself as you key up and unkey.

**Otherwise** it says what is going on, so you're never left looking at a frozen meter:

| Message | Meaning |
|---|---|
| Standby | The radio is on, but no SmartSDR, Maestro or SmartSDR for iOS/Mac is connected |
| No slice | A SmartSDR is connected but has no slice open |
| Starting | The radio answers on the network but is still starting up |
| Radio off | The radio doesn't answer at all: powered off, unplugged or off the network |
| Looking | Looking for the radio (just after start-up, or after the network came back) |
| No Wi-Fi | The display can't reach your Wi-Fi network |
| Set up Wi-Fi | The display has no Wi-Fi details yet: see *Installing* below |

When the radio comes back, so does the meter.

## The knob

<p align="center">
  <img src="docs/screen-help.png" width="240" alt="Help: SliceLite, Lite version, the radio in use and its address">
  &nbsp;&nbsp;
  <img src="docs/screen-picker.png" width="240" alt="Which radio? one of two radios on the network, marked IN USE">
</p>

- **Turn it once** for **Help**: the SliceLite version, and the radio it is showing with its
  address. Help stays until you turn the knob again.
- **Turn again** for **Which radio?** Each click shows the next FlexRadio on your network; the one
  in use is marked *IN USE*. Stop turning, and about 3 seconds later the radio shown is chosen.
  If you don't turn past the first one, nothing changes and it goes back to the meter.

The touch screen isn't used.

## Choosing the radio

- **One FlexRadio on your network:** SliceLite finds it and uses it by itself.
- **More than one:** *Which radio?* appears the first time. Turn the knob to yours and stop.

The choice is remembered by the radio's serial number, so it survives a restart and follows the
radio if its IP address changes. SliceLite never switches to a different radio by itself: if
yours is off, it says **Radio off** and waits for it.

## What you need

- A **Waveshare ESP32-S3-Knob-Touch-LCD-1.8** (the round 1.8" display with a knob)
- A USB-C cable that carries data (some cables only charge), and a computer with **Chrome or
  Edge** to install SliceLite
- A **FlexRadio 6000, 8000 or Aurora** series radio
- **2.4 GHz Wi-Fi** on the **same network (subnet)** as the radio. The display finds the radio by
  the radio's own network broadcasts, and those don't cross routers or VLANs.

## Installing

1. Plug the display into your computer with the USB-C cable.
2. Open **https://va3mw.github.io/SliceLite/** in Chrome or Edge and click **Install**.
3. Pick the display's serial port and let it install (about a minute).
4. When it asks, choose your Wi-Fi network and enter its password.
5. Unplug it, power it from any USB supply near the radio, and it finds your FlexRadio.

Your Wi-Fi details are kept on the display and never sent anywhere else.

- **Updating:** do the same again. Your Wi-Fi details and radio choice are kept, unless you tick
  the installer's option to erase the device.
- **Changing Wi-Fi:** plug it in and run the installer again; it asks for the network.

## Read-only: what it sends

SliceLite connects to the radio as a non-GUI API client, the same kind of connection loggers and
utilities use, so it doesn't use one of the radio's SmartSDR client slots. All it ever sends the
radio is: where to send the meter readings, requests for the radio's info and for the meter,
slice, client and transmit status, and a keep-alive. It has no way to tune, key the radio, or
change the power, antennas, profiles or any other setting.

It talks only to your radio on your own network, and doesn't connect to the internet.

## Stand

A 3D-printable desk stand for the display: [SliceOled-stand.stl](SliceOled-stand.stl).

## Troubleshooting

- **Stays on "Looking for a FlexRadio"**: the display and the radio must be on the same network.
  A radio on another subnet or VLAN, or one reached over a VPN, can't be found.
- **"No Wi-Fi"**: the display only works with 2.4 GHz networks. If the password changed, run the
  installer again.
- **The installer doesn't see the display**: try another USB-C cable (one that carries data), and
  close any other program using that serial port.
- **Power shows 0 W on transmit**: in the digital modes the radio sends no power until your
  digital program sends it audio. On a transverter port the radio's own power meter reads 0.

## Licence

SliceLite is free to use: see [LICENSE.txt](LICENSE.txt) and the
[third-party notices](docs/NOTICES.txt).

FlexRadio, SmartSDR, Maestro and Aurora are trademarks of FlexRadio Systems. SliceLite is an
independent project, not made, endorsed or supported by FlexRadio Systems or Waveshare.
