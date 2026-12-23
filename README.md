# ha-warema-esp

Ein ESP32-S3 macht den Warema WMS Stick (USB) per WLAN für Home Assistant nutzbar.

> **Inoffizielles Projekt.** Es steht in keiner Verbindung zu Warema und wird von Warema weder unterstützt noch geprüft. „Warema“ und „WMS“ dienen nur dazu, das passende Gerät zu benennen. Nutzung auf eigene Gefahr.

> **Noch nicht auf Hardware getestet.** ESPHome 2026.12.2 akzeptiert die Konfiguration als gültig. Vollständig übersetzt und mit einem echten Stick ausprobiert wurde sie noch nicht.

## So funktioniert es

```
WMS-Geräte  <-- Funk -->  WMS Stick  <-- USB -->  ESP32-S3  <-- WLAN/TCP -->  Home Assistant
```

Der ESP32-S3 reicht nur die seriellen Daten des Sticks weiter. Das WMS-Protokoll übernimmt in Home Assistant die Integration [ha-warema-wms](https://github.com/mike-goldfinger/ha-warema-wms), die ab Version 1.9.0 auch Sticks im Netzwerk unterstützt. MQTT ist nicht nötig.

## Voraussetzungen

- ESP32-S3-Board mit USB-Host-fähigem Anschluss. Die Konfiguration ist auf das ESP32-S3-DevKitC-1 mit dem Modul ESP32-S3-WROOM-2 ausgelegt. Für andere Module `flash_size` und `flash_mode` in `warema-bridge.yaml` anpassen.
- Warema WMS Stick (USB-Chip FT232R, Kennung 0403:6001)
- 5-V-Versorgung für den Stick: Beim ESP32-S3-DevKitC-1 gibt die Buchse „USB“ keine 5 V aus. Dort braucht es einen USB-Hub mit Netzteil oder einen OTG-Adapter mit Einspeisung.
- ESPHome, Home Assistant und ha-warema-wms (über HACS)
- Kanal, PAN-ID und Schlüssel des eigenen WMS-Netzes, oder ein Handsender zum Anlernen

## Einrichtung

1. `secrets.yaml.example` nach `secrets.yaml` kopieren und die eigenen Werte eintragen.
2. In `warema-bridge.yaml` bei `allowed_ips` die IP-Adresse von Home Assistant eintragen.
3. Den ESP32-S3 beim ersten Mal per USB-Kabel flashen, noch ohne Stick, beim DevKitC-1 über die Buchse „UART“: `esphome run warema-bridge.yaml`
4. Den Stick mit eigener 5-V-Versorgung anstecken, beim DevKitC-1 an die Buchse „USB“. Im Log sollte ein FTDI-Chip vom Typ R erscheinen.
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
