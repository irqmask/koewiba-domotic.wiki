Welcome to the koewiba-domotic wiki!

# Roadmap 

# Points to discuss
Sollen die "Set"-Befehle aus dem High-Level-Protokoll besser in "Tell" o.ä. umbenannt werden? Antwort auf "Request" wäre dann "Tell" Request Version / Tell Version. State Messages würden dann "Tell State" heißen.

Funktionsspezifikationen schreiben: Wir haben bisher nur grob eine Befehlsübersicht, was in einem Befehl drin steht, aber nicht, wie ein Befehl in einem speziellen Anwendungsfall benutzt wird. Wie funktioniert z.B. der Firmware Download, wie ist der Befehlsablauf, beschrieben in Sequenz und State-Diagrammen um die Funktion genügend zu Beschreiben um zeitlich sporadische und örtlich getrennte Entwicklung zu ermöglichen.
Beispiele:
- Firmware Übertragung
- Lichtsteuerung
- Schalosiensteuerung
- Markiesensteuerung



# General TODO
- Add 24V to bushub_atmega328, _atmega324 and _attiny1634 connectors.
- Update existing schematics and pcbs using the bushub modules
- Add very basic roomthermostate
- Add optional clock and alarmclock functions to applib (e.g. for timed opening and closing of rollershutters). Separate existing clock code into systemclock module.
- Add alarmclock to rollershutters
- extend rollershutter software to support more than one rollershutter
- automatically reconnect, when socket connection was closed for every kwbrouter and kwbmqttgateway for kwb and mqtt communication

# Planned modules
- Multi-Rollershutter Controller (HW+sw)
- 8key input (HW+SW)
- roomthermostate (HW+SW)
- heater-controller (HW+SW)
- fs20/fht80_gateway (HW+SW)
- Light switch controller (HW+SW)

# Planned software
simple engineering software to setup new and extend existing KWB home automation system
## Features
- Add new modules
- list existing modules
- upload new firmware to modules
- edit module registers
- set functionality and sub-funcktionality of modules
- export Openhab Item configuration
### General
- console based, so it can run on headless RasPi over SSH.
- extendable, to be able to add grafical environment

