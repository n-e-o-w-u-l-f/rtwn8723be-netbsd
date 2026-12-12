# rtwn8723be-netbsd

[English](README.md) · [Deutsch](README.de.md) · [Français](README.fr.md)

Experimenteller NetBSD-Treiber und Hardware-Inbetriebnahme für Realtek RTL8723BE.

Die private Kernel-Konfiguration und beide nativen Build-Werkzeuge prüfen
dieselben 49 verschiedenen C-Quelldateien, darunter `rtwn8723be_dm.c`.
Private RTL-Kernel-Konfigurationen schließen `i915drmkms` aus, damit der
WLAN-Build unabhängig vom Grafiktreiber geprüft werden kann.

## Projektdateien

- [STATUS.md](STATUS.md)
- [CHANGELOG.md](CHANGELOG.md)
- [src](src)
- [tests](tests)

[Vollständige Anleitung und Plattformdetails](README.md)
