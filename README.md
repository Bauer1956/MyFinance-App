# MyFinance

Eine private, installierbare Finanzübersicht für Einnahmen und Ausgaben. Die Anwendung benötigt keine Anmeldung und überträgt keine Buchungsdaten an einen Server.

## Speichern und starten

- **Nur lokal ausprobieren:** `index.html` im Browser öffnen. Buchungen werden im lokalen Browserspeicher abgelegt. Im privaten/Inkognito-Modus können Daten beim Schließen verloren gehen.
- **Als installierbare App nutzen:** Die Dateien dieses Repositorys auf einen Webserver mit **HTTPS** legen (zum Beispiel über GitHub Pages). Danach die Seite im Browser öffnen und „App installieren“ wählen. Auf iPhone/iPad im Teilen-Menü „Zum Home-Bildschirm“ verwenden. Für Installation und Offlinebetrieb ist HTTPS erforderlich; `file://` reicht dafür nicht.
- **Offline:** Nach dem ersten erfolgreichen Laden wird die App-Oberfläche zwischengespeichert. Buchungen selbst bleiben auf dem jeweiligen Gerät und im jeweiligen Browser.

## Daten sichern und übertragen

- **Sicherung** lädt eine JSON-Datei mit den Buchungen herunter.
- **Import** stellt eine MyFinance-JSON-Sicherung wieder her und ersetzt die aktuell gespeicherten Buchungen.
- **CSV exportieren** erstellt eine Tabelle zur Weiterverarbeitung.

Sicherungen enthalten persönliche Finanzdaten. Bitte an einem geschützten Ort aufbewahren. Browserdaten löschen oder Browser/Gerät wechseln kann lokale Buchungen entfernen; exportiere daher regelmäßig eine Sicherung.

## Dateien

- `index.html` – komplette Anwendung und Oberfläche
- `manifest.json` – Installationsmetadaten
- `sw.js` – Offline-App-Shell (Service Worker)
- `icon.svg` – App-Symbol
