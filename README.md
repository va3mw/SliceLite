# SliceLite

A free, simple round meter for your **FlexRadio**, on the **Waveshare ESP32-S3-Knob-Touch-LCD-1.8**.
On receive it shows the S-meter of the slice you're on; on transmit, forward power, SWR and mic
level. It is read-only: it never changes anything on the radio and never takes a SmartSDR slot.

**Install it from your browser:** https://va3mw.github.io/SliceLite/

The installer flashes the display and then asks for your Wi-Fi network. The display finds your
FlexRadio by itself; with more than one radio on the network, turn the knob to choose.

SliceLite is free to use; see [LICENSE.txt](LICENSE.txt) and the
[third-party notices](docs/NOTICES.txt). FlexRadio, SmartSDR and Aurora are trademarks of
FlexRadio Systems. SliceLite is an independent project, not made, endorsed or supported by
FlexRadio Systems or Waveshare.
