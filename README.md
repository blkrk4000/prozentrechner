# Prozentrechner

Einfacher Prozentrechner als Web-App (PWA): nur die Rechenfunktionen, ohne Werbung und ohne Text.

**App:** https://blkrk4000.github.io/prozentrechner/

## Rechenarten

1. Wie viel sind X % von Y?
2. Wie viel % sind X von Y?
3. Von X zu Y sind wie viel %?
4. X plus/minus Y %
5. X sind Y % von wie viel?
6. X sind Y % mehr/weniger als wie viel?

## Bedienung

- Ergebnis erscheint sofort beim Tippen
- Deutsches Zahlenformat (Komma), Eingabe mit "1.234,5" oder "12,5"
- × leert eine Zeile, "Alle leeren" alle Zeilen
- Hell/Dunkel folgt automatisch dem System
- Offline nutzbar, auf dem Homescreen installierbar

## Technik

Eine statische Seite (`index.html`, `manifest.json`, `sw.js`), kein Build. Veröffentlichung über GitHub Pages per Actions-Workflow bei jedem Push auf `main`. Bei jeder Änderung Version in `package.json` und `sw.js` hochzählen.

## Lizenz

MIT
