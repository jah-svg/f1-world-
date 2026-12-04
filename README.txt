F1 WORLD – Installationspaket

DATEIEN
- index.html: deine App
- manifest.json: Installationsinformationen für Android
- sw.js: Offline-Grundgerüst
- icon.svg: App-Symbol

WICHTIG
Eine PWA kann auf Android nur zuverlässig installiert werden, wenn sie über eine sichere HTTPS-Adresse geöffnet wird (oder lokal auf localhost).
Die ZIP-Datei allein installiert noch keine App.

SO INSTALLIERST DU SIE
1. Entpacke die ZIP-Datei.
2. Lade alle vier Dateien gemeinsam auf einen HTTPS-Webhost hoch (z. B. GitHub Pages oder Netlify).
3. Öffne die veröffentlichte HTTPS-Adresse in Chrome auf deinem Android-Handy.
4. Öffne das Chrome-Menü (⋮) und wähle „App installieren“ oder „Zum Startbildschirm hinzufügen“.
5. Bestätige.

DATENQUELLE
Die App fragt OpenF1 unter https://api.openf1.org/v1 ab.
Historische Daten ab 2023 sind kostenlos und ohne API-Schlüssel verfügbar.
Live-Daten während eines laufenden Rennwochenendes benötigen einen OpenF1-Live-Zugang.
Die App benötigt Internet für aktuelle API-Antworten.

Hinweis: F1 WORLD ist ein unabhängiges Fan-Projekt und keine offizielle Formula-1-App.
