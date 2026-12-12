# Schafkopf-Zähler

Mobile Web-App zum Zählen beim Schafkopfen (4–6 Spieler, Tarife, Verlauf, CSV-/JSON-Export).
Eine einzige HTML-Datei ohne Abhängigkeiten, installierbar als App (PWA) und offline nutzbar.
Die Daten liegen nur im Browser des jeweiligen Geräts (`localStorage`); über **Backup exportieren/importieren** lassen sie sich übertragen.

## Veröffentlichen mit GitHub Pages

1. Dieses Verzeichnis als GitHub-Repository pushen.
2. Im Repository: **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main**, Ordner **/docs** → Save
3. Nach ca. einer Minute ist die App erreichbar unter `https://<benutzer>.github.io/<repository>/`.

## Auf dem Handy installieren

- **iPhone (Safari):** Teilen-Symbol → „Zum Home-Bildschirm“.
- **Android (Chrome):** Menü ⋮ → „App installieren“ bzw. „Zum Startbildschirm hinzufügen“.

## Aufbau

| Datei | Zweck |
| --- | --- |
| `docs/index.html` | Die komplette App |
| `docs/manifest.webmanifest` | Name, Farben und Icons der installierten App |
| `docs/sw.js` | Service Worker für den Offline-Betrieb |
| `docs/icons/` | App-Icons (`icon.svg` ist die Vorlage der PNGs) |
| `docs/.nojekyll` | Sorgt dafür, dass GitHub Pages die Dateien unverändert ausliefert |

## Hinweise

- Nach einer Änderung an der App in `docs/sw.js` die Konstante `VERSION` erhöhen, damit installierte Apps den neuen Stand laden.
- Die KI-Zusammenfassung funktioniert nur in der Claude-Artifact-Version und ist hier ausgeblendet.
