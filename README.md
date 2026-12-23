# ha-warema-esp

Ein ESP32-S3 macht den Warema WMS Stick (USB) per WLAN für Home Assistant nutzbar.

> **Inoffizielles Projekt.** Es steht in keiner Verbindung zu Warema und wird von Warema weder unterstützt noch geprüft. „Warema“ und „WMS“ dienen nur dazu, das passende Gerät zu benennen. Nutzung auf eigene Gefahr.

> **Noch nicht auf Hardware getestet.** ESPHome 2026.12.2 akzeptiert beide Konfigurationen als gültig. Vollständig übersetzt und mit einem echten Stick ausprobiert wurden sie noch nicht.

## So funktioniert es

```
WMS-Geräte  <-- Funk -->  WMS Stick  <-- USB -->  ESP32-S3  <-- WLAN/TCP -->  Home Assistant
```

Der ESP32-S3 reicht nur die seriellen Daten des Sticks weiter. Das WMS-Protokoll übernimmt in Home Assistant die Integration [ha-warema-wms](https://github.com/mike-goldfinger/ha-warema-wms), die ab Version 1.9.0 auch Sticks im Netzwerk unterstützt. MQTT ist nicht nötig.

## Voraussetzungen

- ESP32-S3-Board mit USB-Host-fähigem Anschluss, siehe [Boards](#boards)
- Warema WMS Stick (USB-Chip FT232R, Kennung 0403:6001)
- 5-V-Versorgung für den Stick, je nach Board verschieden
- ESPHome, Home Assistant und ha-warema-wms (über HACS)
- Kanal, PAN-ID und Schlüssel des eigenen WMS-Netzes, oder ein Handsender zum Anlernen

## Boards

| Board | Modul | Konfiguration | Flashen und Log | Stick | 5 V für den Stick |
| --- | --- | --- | --- | --- | --- |
| Espressif ESP32-S3-DevKitC-1 | ESP32-S3-WROOM-2 | `warema-bridge.yaml` | Buchse „UART“ | Buchse „USB“ | von außen |
| YD-ESP32-S3 (Aufdruck YD-ESP32-23) | ESP32-S3-N16R8 | `warema-bridge-yd-esp32-s3.yaml` | Buchse „COM“ | Buchse „USB“ | vom Board, nach dem Schließen einer Lötbrücke |

Für andere Module `flash_size` und `flash_mode` anpassen.

### ESP32-S3-DevKitC-1

Die Buchse „USB“ gibt keine 5 V aus. Der Stick braucht deshalb einen OTG-Adapter mit Einspeisung oder einen USB-Hub mit Netzteil.

### YD-ESP32-S3

Laut [Schaltplan der Version 1.4](https://github.com/rtek1000/YD-ESP32-23/blob/main/YD-ESP32-S3-SCH-V1.4.pdf) versorgt das Board den Stick selbst, sobald die Lötbrücke „USB-OTG“ auf der Rückseite geschlossen ist. Andere Versionen können abweichen, deshalb vor dem Einstecken messen.

1. Die Firmware über „COM“ aufspielen. Das geht auch vor dem Löten.
2. Das Board stromlos machen und die Lötbrücke „USB-OTG“ schließen.
3. Netzteil oder PC an „COM“ anschließen, einen leeren Adapter von USB-C auf USB-A an „USB“.
4. Die Spannung an der USB-A-Buchse messen. Nur bei 4,4 bis 5,25 V den Stick einstecken.

> **Achtung:** Bei geschlossener Lötbrücke an „USB“ nie einen PC oder ein Netzteil anschließen. Die Buchse gibt dann selbst 5 V aus.

## Einrichtung

`<config>.yaml` steht für die Konfiguration des eigenen Boards aus der Tabelle oben.

1. `secrets.yaml.example` nach `secrets.yaml` kopieren und die eigenen Werte eintragen.
2. In `<config>.yaml` bei `allowed_ips` die IP-Adresse von Home Assistant eintragen.
3. Den ESP32-S3 beim ersten Mal per USB-Kabel flashen, noch ohne Stick: `esphome run <config>.yaml`
4. Die 5-V-Versorgung wie unter [Boards](#boards) herstellen und den Stick an „USB“ anstecken. Im Log sollte ein FTDI-Chip vom Typ R erscheinen.
5. Prüfen, ob der Stick antwortet: die IP des PCs vorübergehend in `allowed_ips` aufnehmen, eine rohe TCP-Verbindung zu Port 8638 öffnen und `{G}` senden. Erwartet wird `{gWMS USB-Stick}`. Danach die Verbindung wieder schließen.
6. ha-warema-wms einrichten, als Anschluss `socket://<IP des ESP>:8638` angeben und die Netzdaten eintragen.

Es darf immer nur ein Programm auf den Stick zugreifen. Andere Bridges vorher stoppen.

## Sicherheit

- Die TCP-Verbindung hat keine Anmeldung und keine Verschlüsselung. Wer im Netz mithört, kann den WMS-Schlüssel sehen. `allowed_ips` schränkt nur ein, wer sich verbinden darf. Nur im eigenen Netz betreiben und Port 8638 nie ins Internet freigeben.
- WMS-Schlüssel, PAN-ID und WLAN-Daten nicht in Issues, Logs oder Commits veröffentlichen.

## Bekannte offene Punkte

- Verliert nur der Stick kurz den Strom, meldet er sich eventuell nicht von selbst wieder im Funknetz an. Stick und ESP deshalb möglichst gemeinsam versorgen.
- Der Betrieb hinter einem USB-Hub ist noch zu prüfen.

## Lizenz

[MIT](LICENSE). Dieses Repo enthält keinen Code von Warema und keinen übernommenen Code anderer Projekte. ha-warema-wms ist ein eigenständiges Projekt unter MIT-Lizenz und wird separat installiert.
