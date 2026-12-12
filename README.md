> **Umgezogen ins Monorepo:** Dieses Repo ist seit 31.10.2026 als `viewer/` (mit Historie, `git subtree`) in
> [mapx-at/vector-tiles](https://github.com/mapx-at/vector-tiles) enthalten. Weiterentwicklung dort; dieses Repo wird nach
> der Umstellung archiviert.

# mapx.at – Landing

GitHub Pages (`CNAME` = mapx.at). `index.html` ist die Landing (Hugo, Quelle `site/`).
Die frühere Viewer-Seite (zuletzt `legacy-viewer.html`) und die Stil-Dateien `style.json`, `styles/`, `tools/build_style.py`
sind seit 20.11.2026 entfernt: Karte unter https://map.mapx.at, Stile nur über die API (`https://tiles.mapx.at/v1/styles/<id>`, seit der API v2; vorher static.mapx.at,
mit Token; Generator in mapx-at/vector-tiles, `viewer/tools/`).

## Neue Landing (seit 07.11.2026)

`index.html` ist jetzt die Landing (Hugo, Quelle `site/`).

Pages liefert weiter den Branch `main` aus. Das Build-Ergebnis (`index.html`, `lp/`) ist eingecheckt:
nach Änderungen in `site/` `site/build.sh` ausführen (Hugo extended 0.169.0) und committen
kann man mit `site/build.sh --check` prüfen (keine CI: das öffentliche Repo hat keinen Zugriff auf die self-hosted Runner).

## API v2 (Branch `v2`, Dezember 2026)

Beispiele und Texte nutzen die API v2: je Gebiet `https://api.mapx.at/<gebiet>/v1/…` (`search`, `routing`, `transit`, `traffic`,
`elevation`, `weather`, `climate`, `images`), Stile und Vektorkacheln von `https://tiles.mapx.at/v1/…`. Die Basis der Live-Beispiele
steht in `site/hugo.toml` (`params.apiBase`, im HTML als `data-api`). Vor der Umschaltung von `api.mapx.at` lässt sich die Seite
gegen die Bau-Adresse bauen, als statisches Verzeichnis ohne Änderung am Repo:

    cd site && HUGO_PARAMS_APIBASE=https://apiv2.mapx.at hugo --minify --cleanDestinationDir -d /tmp/landing-v2

Der Beispiel-Token gilt nur für die Herkunft `https://mapx.at`; zum Testen das Verzeichnis unter dieser Herkunft ausliefern
(z. B. Playwright `route('https://mapx.at/**')` auf das Verzeichnis). Der eingecheckte Build verwendet `https://api.mapx.at`.

## Zweisprachig und Konto-Links (seit 08.11.2026)

Die Landing gibt es auf Deutsch (`/`) und Englisch (`/en/`). Ein Template (`site/layouts/index.html`), Texte je Sprache in
`site/data/de.yaml` und `site/data/en.yaml`; `site/build.sh` schreibt `index.html`, `en/index.html` und `lp/`.
Navigation und Abschnitt „API-Zugang“ verlinken auf https://account.mapx.at (`/login`, `/register`, `/tokens`, `/usage`, `?lang=`).
Die Seite ruft selbst keine mapx-APIs auf (nur Codebeispiele), ein Token-Platzhalter ist daher nicht nötig.

## Galerie der Kartenstile (seit 21.11.2026)

`/galerie/` bzw. `/en/gallery/`: Raster der API-Stile, Klick öffnet ein Fenster mit Live-Karte (MapLibre 6.19.0 und pmtiles 4.5.0
lokal unter `site/static/lp/vendor/`, erst beim Öffnen geladen). Texte und Varianten: `site/data/gallery.yaml`, Layout
`site/layouts/gallery.html`, Skript `site/static/lp/gallery.js`. Direktlink je Stil: `/galerie/#streets-night`.

Vorschaubilder (`site/static/lp/img/gallery/<id>.webp`, 960 × 540) neu erzeugen, Orte/Zoom stehen im Skript:

    PATH=~/.nvm/versions/node/v24.13.1/bin:$PATH web-browse run site/tools/gallery-shots.mjs   # einzelne: GALLERY_ONLY=streets,outdoors

Das Skript liefert eine Minimalseite unter der Herkunft `https://mapx.at` aus (dafür gilt der öffentliche Token aus `site/hugo.toml`)
und nimmt die echte MapLibre-Darstellung samt Quellenangabe auf. Danach `bash site/build.sh`.
