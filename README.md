<a id="top"></a>

<div align="center">

[![Deutsch](https://img.shields.io/badge/🇩🇪_Deutsch-24292f?style=for-the-badge)](#deutsch)
[![English](https://img.shields.io/badge/🇬🇧_English-24292f?style=for-the-badge)](#english)

</div>

---

<a id="deutsch"></a>

<a id="iot-alarmanlage"></a>

# IoT-Alarmanlage

Die IoT-Alarmanlage verbindet Firmware für einen `Elegoo Uno R3` und zwei
`ESP8266` mit einem Web-Dashboard auf einem `Raspberry Pi Zero 2 W`. RFID und
zwei Reed-Kontakte steuern den lokalen Alarm. Der Sender überträgt
Alarmzustände per WLAN an den Empfänger. HMAC-SHA256 prüft Authentizität und
Integrität der Funknachrichten. Das Dashboard zeigt Telemetrie, Logs und
Aufnahmen und sendet freigegebene Befehle. Zum physischen Aufbau gehören
eigene Sender- und Empfängerplatinen sowie 3D-gedruckte Gehäuse.

Das Projekt entstand in meinem ersten Studiensemester.

<a id="de-demos"></a>

## Demonstrationen

<p align="center">
  <img src="media/videos/gifs/ac_deactivate_via_dashboard.gif" alt="Lokalen Alarm über das Web-Dashboard deaktivieren" width="37%">
  <img src="media/videos/gifs/prototyp_housings_3d.gif" alt="Prototyp mit 3D-gedruckten Gehäusen" width="11.7%">
  <img src="media/videos/gifs/receiver_via_dashboard.gif" alt="Entfernten Empfängeralarm über das Web-Dashboard bedienen" width="37%">
</p>

<p align="center">
  <img src="media/videos/gifs/sender_r3_pcb.gif" alt="Senderplatine für den Uno R3 im Testaufbau" width="37%">
  <img src="media/videos/gifs/receiver_pcb.gif" alt="Bestückte Empfängerplatine mit Statusanzeigen" width="11.7%">
</p>

## Funktionsübersicht

| Bereich | Umsetzung |
|---|---|
| Alarmsteuerung und Sensorik | Lokale Alarm-FSM auf dem Uno R3 mit MFRC522-RFID, zwei Reed-Kontakten, Summer und LEDs. |
| Mikrocontroller und Funk | Uno R3 und zwei ESP8266. UART zum Sender, UDP zwischen den ESPs und HTTP/JSON zur Pi-API. |
| Authentifizierung und Integrität | Lokale RFID-Freigabeliste, HMAC-SHA256 für UDP und getrennte Geräte-Token und HMACs für die API. |
| Persistenz | CRC-geschützter Alarmzustand im EEPROM des Uno. Telemetrie und Statusdaten auf dem Pi in JSON- und CSV-Dateien. |
| Dashboard und Telemetrie | HTTPS-Oberfläche mit Status, Befehlen, Logs und optionalen Kameraaufnahmen. |
| Platinen und Mechanik | KiCad- und Gerber-Daten für Sender und Empfänger sowie STL-Dateien für die Gehäuse. |

## Systemarchitektur

![Alarmarchitektur mit lokaler Steuerung am Uno, Funkpfad zwischen den ESP8266 und Dashboard auf dem Raspberry Pi](docs/system-architecture-de.svg)

<a id="de-aktueller-stand"></a>

## Aktueller Stand

| Ziel | Aktiver Sketch |
|---|---|
| Uno R3 | `firmware/elegoo_uno_r3/sketchR3/alarm_system/alarm_system.ino` |
| ESP-Sender | `firmware/esp8266/sender/sender.ino` |
| ESP-Empfaenger | `firmware/esp8266/receiver/receiver.ino` |

- Der Uno akzeptiert ohne private `uid_whitelist.local.h` keine Karte. Scharf-/Alarmzustand liegt CRC-geschützt in zwei EEPROM-Slots; ein offener Reed-Kreis löst scharf Alarm aus.
- UDP nutzt HMAC-SHA256, strikt monotone persistente Sequenzen und signierte ACKs. HTTP-Zustellungen nutzen getrennte Geräte-Token/-HMACs und ein durables `ALARMv2`-Apply-Journal.
- `nginx`/`PHP-FPM` bedienen den Browser per HTTPS und die ESPs über einen auf das IoT-WLAN beschränkten HTTP-Endpunkt. Der Dienst `iot-alarm-monitor` besitzt exklusiv Serial, Recorder und deren Löschpfade.
- Der Prototyp besitzt keine formale Produkt-, Safety- oder Security-Freigabe.

## Hardwareentwicklung

Die eigenen Sender- und Empfängerplatinen sind als [KiCad-Projekte mit Gerber-Fertigungsdaten](docs/HARDWARE.md#de-pcb) dokumentiert. Die [STL-Dateien](mechanics/prints_3d/) enthalten die Gehäusemodelle für Sender, Empfänger, RFID-Leser und Reed-Kontakt. Die Fotos zeigen eine bestückte Senderplatine und den verdrahteten Prototyp mit 3D-gedruckten Gehäusen.

<p align="center">
  <img src="media/photos/sender_pcb.jpg" alt="Bestückte Senderplatine" width="147">
  <img src="media/photos/prototype_housings_3d.jpg" alt="Verdrahteter Prototyp mit 3D-gedruckten Gehäusen" width="317"><br>
  <em>Bestückte Senderplatine und physischer Prototyp</em>
</p>

<a id="de-repository"></a>

## Repository

| Pfad | Inhalt |
|---|---|
| `firmware/` | drei aktive Arduino-Ziele |
| `web/` | Dashboard, API, Monitor und Deploy-Vorlagen |
| `hardware/` | KiCad-, Gerber- und Aufbauquellen |
| `mechanics/` | STL-Dateien und Vorschauen |
| `media/` | Projektfotos und fünf Demo-GIFs |
| `docs/`, `tests/` | kanonische Dokumentation und Nachweise |

<a id="de-einstieg"></a>

## Einstieg

[Build](docs/BUILD.md#deutsch) · [Hardware](docs/HARDWARE.md#deutsch) · [Web-Dashboard](web/README.md#deutsch) · [Tests](docs/TESTING.md#deutsch) · [Safety](SAFETY.md#deutsch) · [Security](SECURITY.md#deutsch)

<a id="de-sicherheitsgrenze"></a>

## Sicherheitsgrenze

Das System ist ein nicht zertifizierter Lernprototyp. Ausfälle von Strom, Funk, Speicher, Kamera oder Hardware können seine Funktion beeinträchtigen.

<a id="de-lokale-konfiguration"></a>

## Lokale Konfiguration

RFID-UIDs, WLAN-Daten, Token, HMAC-Secrets, Passwörter, PINs und Laufzeitdaten bleiben lokal. Vorlagen enden auf `.example`; private Werte liegen in ignorierten `*.local.*`-Dateien oder im geschützten `web/data/`.

<a id="de-lizenz"></a>

## Lizenz

Projekt-eigene Inhalte stehen unter der [MIT-Lizenz](LICENSE). Drittmaterial behält seine jeweiligen Rechte.
Eine [deutsche Übersetzung](docs/license-de.md) dient der Information.

<div align="center">

[![Nach oben](https://img.shields.io/badge/⬆_Nach_oben-24292f?style=for-the-badge)](#top)

</div>

---

<a id="english"></a>

<a id="iot-alarm-system"></a>

# IoT Alarm System

The IoT alarm system combines firmware for an `Elegoo Uno R3` and two
`ESP8266` nodes with a web dashboard on a `Raspberry Pi Zero 2 W`. RFID and two
reed contacts drive the local alarm. The sender transmits alarm states to the
receiver over Wi-Fi. HMAC-SHA256 verifies the authenticity and integrity of
radio messages. The dashboard displays telemetry, logs and recordings and
sends approved commands. The physical build includes custom sender and
receiver boards and 3D-printed enclosures.

The project began during the first semester of my degree.

<a id="en-demos"></a>

## Demos

<p align="center">
  <img src="media/videos/gifs/ac_deactivate_via_dashboard.gif" alt="Disarming the local alarm from the web dashboard" width="37%">
  <img src="media/videos/gifs/prototyp_housings_3d.gif" alt="Prototype with 3D-printed enclosures" width="11.7%">
  <img src="media/videos/gifs/receiver_via_dashboard.gif" alt="Controlling the remote receiver alarm from the web dashboard" width="37%">
</p>

<p align="center">
  <img src="media/videos/gifs/sender_r3_pcb.gif" alt="Uno R3 sender board on the test bench" width="37%">
  <img src="media/videos/gifs/receiver_pcb.gif" alt="Assembled receiver board with status indicators" width="11.7%">
</p>

## Feature Overview

| Area | Implementation |
|---|---|
| Alarm control and sensors | Local alarm FSM on the Uno R3 with MFRC522 RFID, two reed contacts, a buzzer and LEDs. |
| Microcontrollers and radio | Uno R3 and two ESP8266 nodes. UART to the sender, UDP between the ESPs and HTTP/JSON to the Pi API. |
| Authentication and integrity | Local RFID allowlist, HMAC-SHA256 for UDP and separate device tokens and HMACs for the API. |
| Persistence | CRC-protected alarm state in the Uno EEPROM. Telemetry and status data on the Pi in JSON and CSV files. |
| Dashboard and telemetry | HTTPS interface with status, commands, logs and optional camera recordings. |
| PCBs and mechanical design | KiCad and Gerber files for the sender and receiver, and STL files for the enclosures. |

## System Architecture

![Alarm architecture with local control on the Uno, the link between the ESP8266 nodes and the dashboard on the Raspberry Pi](docs/system-architecture-en.svg)

<a id="en-current-status"></a>

## Current Status

| Target | Active sketch |
|---|---|
| Uno R3 | `firmware/elegoo_uno_r3/sketchR3/alarm_system/alarm_system.ino` |
| ESP sender | `firmware/esp8266/sender/sender.ino` |
| ESP receiver | `firmware/esp8266/receiver/receiver.ino` |

- Without private `uid_whitelist.local.h`, the Uno accepts no card. Armed/alarm state is CRC-protected across two EEPROM slots; either open reed circuit triggers an armed system.
- UDP uses HMAC-SHA256, strict monotonic persistent sequences, and signed ACKs. HTTP delivery uses separate device tokens/HMACs and a durable `ALARMv2` apply journal.
- `nginx`/`PHP-FPM` serve the browser over HTTPS and the ESPs through an HTTP endpoint restricted to the IoT WiFi. The `iot-alarm-monitor` service exclusively owns serial, the recorder, and their deletion paths.
- The prototype has no formal product, safety, or security approval.

## Hardware Development

The custom sender and receiver boards are documented as [KiCad projects with Gerber fabrication files](docs/HARDWARE.md#en-pcb). The [STL files](mechanics/prints_3d/) contain the enclosure models for the sender, receiver, RFID reader and reed contact. The photos show an assembled sender board and the wired prototype with 3D-printed enclosures.

<p align="center">
  <img src="media/photos/sender_pcb.jpg" alt="Assembled sender board" width="147">
  <img src="media/photos/prototype_housings_3d.jpg" alt="Wired prototype with 3D-printed enclosures" width="317"><br>
  <em>Assembled sender board and physical prototype</em>
</p>

<a id="en-repository"></a>

## Repository

| Path | Contents |
|---|---|
| `firmware/` | three active Arduino targets |
| `web/` | dashboard, API, monitor, and deployment templates |
| `hardware/` | KiCad, Gerber, and assembly sources |
| `mechanics/` | STL files and previews |
| `media/` | project photos and five demo GIFs |
| `docs/`, `tests/` | canonical documentation and evidence |

<a id="en-getting-started"></a>

## Getting Started

[Build](docs/BUILD.md#english) · [Hardware](docs/HARDWARE.md#english) · [Web dashboard](web/README.md#english) · [Tests](docs/TESTING.md#english) · [Safety](SAFETY.md#english) · [Security](SECURITY.md#english)

<a id="en-security-boundary"></a>

## Security Boundary

The system is an uncertified learning prototype. Power, radio, storage, camera, or hardware failures may impair its operation.

<a id="en-local-configuration"></a>

## Local Configuration

RFID UIDs, WiFi credentials, tokens, HMAC secrets, passwords, PINs, and runtime data remain local. Templates end in `.example`; private values live in ignored `*.local.*` files or protected `web/data/`.

<a id="en-license"></a>

## License

Project-owned content uses the [MIT License](LICENSE). Third-party material retains its respective rights.
A [German translation](docs/license-de.md) is available for reference.

<div align="center">

[![Back to top](https://img.shields.io/badge/⬆_Back_to_top-24292f?style=for-the-badge)](#top)

</div>
