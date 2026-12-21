# SONDER

Private Garderoben-App. Dieses Repository enthält nur die fertig gebaute Web-App für GitHub Pages.

- Die App öffnet sich nur mit dem hinterlegten Zugang. Eine Registrierung gibt es nicht.
- Persönliche Startdaten liegen ausschliesslich verschlüsselt in `sonder-daten.enc.json` (PBKDF2-SHA256 mit 600 000 Runden, AES-256-GCM).
- Der eigentliche Bestand wird nie hier gespeichert, sondern nur im Browser des eigenen Geräts.
