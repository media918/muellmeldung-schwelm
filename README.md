# Müllmeldung Schwelm (PWA)

Schlankes Formular zum Melden illegal entsorgter Müllansammlungen im Stadtgebiet Schwelm (PLZ 58332).
Die App ist eine Progressive Web App (PWA): Sie läuft auf Android und iOS, kann wie eine App
installiert werden und benötigt **keinen Server**.

## Funktionsweise

- Formular mit 5 Checkboxen zur Art des Mülls (mindestens eine muss gewählt sein, Mehrfachauswahl möglich)
- Details-Feld (max. 500 Zeichen) und Fundort-Feld (max. 200 Zeichen) mit Zeichenzähler und Limit-Warnung
- Angaben der meldenden Person (Name, Mailadresse mit Live-Prüfung)
- Prüfung der Pflichtangaben vor dem Senden; bei Fehlern erscheint ein klarer Hinweis
- Beim Senden wird die Mail (Empfänger `info@schwelmcleanup.de`, Betreff „Meldung: illegal entsorgter Müll“)
  in der Mail-App des Handys vorbereitet und dort versendet
- Nach dem Senden zeigt die App eine Sendebestätigung mit dem vollständigen Text der Meldung

## Datenschutz

Kein Server, keine Datenbank, keine Cookies, kein Tracking. Alle Eingaben bleiben lokal im Browser;
der Versand erfolgt ausschließlich über die eigene Mail-App der meldenden Person.

## App installieren

Die App muss per HTTPS erreichbar sein (z. B. GitHub Pages), damit sie installierbar ist.

- **Android (Chrome):** Seite öffnen → Menü → „Zum Startbildschirm hinzufügen“
- **iOS (Safari):** Seite öffnen → Teilen-Symbol → „Zum Home-Bildschirm“

## Deployment (GitHub Pages)

1. Repository in den Einstellungen unter *Pages* auf den Branch `main` (Ordner `/ (root)`) stellen.
2. Die App ist danach unter `https://<nutzer>.github.io/<repo>/` erreichbar und installierbar.

## Dateien

- `index.html` – die komplette App (Formular, Prüfung, Mail-Erstellung, Sendebestätigung)
- `manifest.webmanifest` – PWA-Manifest (Name, Icons, Farben)
- `sw.js` – Service Worker (Offline-Nutzung der App selbst)
- `icons/` – App-Icons
