# bGeigie Nano Firmware – eigene Weiterentwicklung

Basis ist die offizielle Firmware **1.4.5** aus [Safecast/bGeigieNanoKit](https://github.com/Safecast/bGeigieNanoKit)
(Stand 17.03.2025, Commit `2c47358`). Quellcode unter BSD-Lizenz, Copyright Lionel Bergeret, Rob Oudendijk
und weitere (siehe Kopf von `src/bGeigieNano.ino`). Display-Bibliotheken von Adafruit (BSD).

Gerät: bGeigie Nano Kit v1.1r5a mit Arduino Fio (ATmega328P, 3,3 V, 8 MHz), BLEBee 2.0.1, OpenLog, PA6H-GPS.

## Bauen
GitHub Actions baut bei jedem Push mit PlatformIO (`pio run -e fio`) und legt die `.hex`-Datei als
Vorab-Release ab. Die Speicherbelegung steht in der Zusammenfassung des Builds.

## Flashen (Kurzfassung, Details folgen)
1. **BLEBee abziehen** – er hängt am selben UART wie der Programmier-Anschluss.
2. 3,3-V-FTDI-Adapter an den 6-poligen Anschluss.
3. **Vorher die aktuelle Firmware sichern** (avrdude, Lesen des Flash).
4. Neue `.hex` mit avrdude schreiben (Fio-Bootloader, 57600 Baud).

## Änderungen in 1.4.5+1
- **Taster (D3) kurz drücken:** Dosisseite ein/aus – Gesamtdosis (µSv, 2 Nachkommastellen), Messzeit seit
  dem letzten Zurücksetzen, mittlere Dosisleistung, Maximum seit dem Einschalten. Springt nach 60 s
  automatisch zur normalen Anzeige zurück. Aufzeichnung und Bluetooth laufen normal weiter.
- **Taster 3 s halten (nur auf der Dosisseite):** Gesamtdosis zurücksetzen. Countdown auf dem Display,
  Loslassen bricht ab. Bestätigung: „DOSE RESET“ und rote LED blinkt dreimal.
- **Bluetooth, jede Minute:** `$BNBAT,<Volt>,<Prozent>,<Gesamtdosis µSv>,<Messzeit s>*CS`
- **Bluetooth, beim Start:** `$BNVER,<Version>,<Geräte-ID>*CS`
- Startbildschirm zeigt „1.4.5+1“. Die LOG-Kopfzeile bleibt `# format=1.4.5nano`, damit Safecast die Dateien
  wie bisher annimmt.
