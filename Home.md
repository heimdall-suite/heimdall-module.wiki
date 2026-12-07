**heimdall-module** is a module for the transmitter's JR module bay,
built around an ESP32-C3, part of the
[Heimdall Suite](https://github.com/heimdall-suite). It sits between the
radio and the suite's own wireless devices: the radio talks to it over
the bay's S.Port or CRSF line, and it relays to devices such as
[heimdall-switch](https://github.com/heimdall-suite/heimdall-switch/wiki)
over Bluetooth LE.

## Status

**Hardware only, not built yet.** The board (rev 2) is drawn in KiCad and
fitted to a 3D-printed case; no board has been made or tested, and there
is no firmware. Nothing here is ready to use.

## Where things are

| What | Where |
|---|---|
| Pin assignment, bay interface, case fit | The repo's [README](https://github.com/heimdall-suite/heimdall-module#readme) |
| Schematic and PCB (KiCad) | [`hardware/kicad/`](https://github.com/heimdall-suite/heimdall-module/tree/main/hardware/kicad) |
| Work in progress | [Issues](https://github.com/heimdall-suite/heimdall-module/issues) |

This wiki gets user pages once there is a module to use.
