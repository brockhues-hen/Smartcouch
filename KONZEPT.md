# SmartCouch — ESP32 Smart-Home-Adapter für Relaxsessel/Sofa

> Wiederhergestellt am 2026-06-15. Der Nextcloud-Ordner war nach der Migration
> auf hs02 leer (nur DB-Eintrag, keine Dateien auf der Platte). Inhalt war auf
> VPS/Backups/hs01/hs02 nicht auffindbar. Dieses Dokument fasst den bekannten
> Stand aus der Projekt-Notiz zusammen.

Universeller Smart-Home-Adapter für elektrische Relaxsessel/Sofas mit RJ45-Handschalter.

## Status (Stand Notiz)
- Hardware bestellt (2026-04-02), wartet auf Zeit
- [x] Konzept und Anforderungen
- [x] Teile bestellt (~35 EUR Prototyp)
- [ ] Prototyp zusammenstecken
- [ ] RJ45 Pinbelegung ermitteln
- [ ] ESP32 Firmware (Setup-Modus, WLAN, Relais)
- [ ] Home Assistant Integration (ESPHome/MQTT)
- [ ] Testen, PCB Design, Gehäuse, App

## Konzept
- Box zwischen Handschalter und Steuerbox (RJ45 pass-through + ESP32 + 8-Kanal Relais)
- Sofa-Antrieb: dci EasySwing 3M-Basic (DC 29V, 5A max)
- Auto-Kalibrierung: Pin-Zuordnung per BLE-App
