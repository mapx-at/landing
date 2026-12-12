---
title: "Routing-API Österreich: Routenplaner und Isochronen"
crumb: "Routing"
key: routing
layout: topic
translationKey: routing
url: /routing-api/
lastmod: 2026-11-17
images: ["/img/og-image.png"]
description: "Routing-API für Österreich: Routen für Auto, Lkw, Rad und zu Fuß, Isochronen, Fahrzeitmatrix und Tourenoptimierung auf GIP-Daten. Kostenlos mit Token."
---

# Routing-API für Österreich: Routenplaner, Isochronen und Fahrzeitmatrix

<p class="mx-lead">Die Routing-API berechnet Routen für Auto, Lkw, Rad und zu Fuß auf dem österreichischen Straßengraphen. Sie liefert außerdem Isochronen, Fahrzeitmatrizen, Map Matching und Tourenoptimierung. Sie richtet sich an Entwickler von Routenplanern, Logistik-, Tourismus- und Standortanwendungen in Österreich.</p>

<div class="mx-btns">
{{< hextra/hero-button text="Kostenlos starten" link="https://account.mapx.at/login?lang=de" >}}
{{< hextra/hero-button text="Doku: Routing" link="https://docs.mapx.at/de/guides/navigation/" style="background:transparent;color:inherit;border:1px solid rgb(156 163 175 / .5)" >}}
</div>

{{< demo id="routing" >}}

## Was die Schnittstelle kann

- `POST /routing/v1/directions`: Routen mit 2 bis 25 Punkten, optional mit Abbiegeschritten, Alternativen sowie Sprach- und Bannerhinweisen. Profile: `driving`, `driving-traffic`, `driving-truck`, `cycling`, `cycling-mtb`, `walking`. Für Start und Ziel genügt die Kurzform `GET /routing/v1/directions` mit `from`, `to` und `profile`.
- `POST /routing/v1/isochrone`: Isochronen, also die Fläche, die in 5, 10 oder 15 Minuten erreichbar ist (`times` in Sekunden). Zu Fuß plus öffentlicher Verkehr rechnet `POST /transit/v1/isochrone`.
- `POST /routing/v1/matrix`: Fahrzeitmatrix und Entfernungen, bis zu 1000 Quellen und 1000 Ziele, höchstens 2500 Zellen je Anfrage.
- `POST /routing/v1/matching`: Map Matching, GPS-Punkte auf das Straßennetz legen.
- `POST /routing/v1/optimization`: Tourenplanung für mehrere Fahrzeuge mit Kapazitäten und Zeitfenstern, auch die beste Reihenfolge von Stopps für ein Fahrzeug. Braucht einen geheimen Token.
- Lkw: Fahrzeuggewicht, Höhe, Breite und Länge werden berücksichtigt. Maut und Autobahnen lassen sich mit `exclude` meiden.

## Beispiel

Eine Route von Wien nach Melk:

```bash
curl -s -H "Authorization: Bearer YOUR_TOKEN" "https://api.mapx.at/routing/v1/directions?profile=driving&from=16.3725,48.2085&to=15.3294,48.2272&overview=simplified" | jq
```

```js
const res = await fetch("https://api.mapx.at/routing/v1/directions?profile=driving&from=16.3725,48.2085&to=15.3294,48.2272&overview=simplified", { headers: { Authorization: "Bearer YOUR_TOKEN" } });
const data = await res.json();
```

Wohin kommt man zu Fuß in 5, 10 und 15 Minuten? Rechenaufträge sind `POST` mit JSON-Körper, Zeiten in Sekunden:

```bash
curl -s -X POST -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" \
  -d '{"profile":"walking","location":[16.3725,48.2085],"times":[300,600,900]}' \
  "https://api.mapx.at/routing/v1/isochrone" | jq
```

Fahrzeiten zwischen drei Orten:

```bash
curl -s -X POST -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" \
  -d '{"profile":"driving","sources":[[16.3725,48.2085],[15.3294,48.2272],[14.2858,48.3069]]}' \
  "https://api.mapx.at/routing/v1/matrix" | jq
```

## Woher die Daten kommen

Das Routing rechnet auf dem Routingexport der Graphenintegrations-Plattform GIP.at (CC BY 4.0). Die Mautdaten stammen von der ASFINAG (CC BY 4.0). Die Quelle sind offene Verwaltungsdaten, OpenStreetMap kommt nicht zum Einsatz.

## Einschränkungen

- Nur Österreich.
- Routen, Isochronen und Map Matching liegen in der Zone `route` mit 5 Anfragen pro Sekunde, Matrix und Optimierung in der Zone `heavy` mit 30 Anfragen pro Minute.
- Bezirksweite Lkw-Verbote aus Freitext-Verordnungen werden nicht geroutet. Betroffene Straßen stehen als Hinweis in den Abbiegeschritten.
- `exclude: ["toll"]` meidet auch vignettenfreie Autobahnabschnitte, weil der Straßengraph kein Vignettenmerkmal hat.
- Die Tourenplanung ist auf 10 Fahrzeuge begrenzt. Bis 10 Aufträge kommt die Antwort sofort, größere Aufgaben laufen als Job, dessen Ergebnis du abholst.
- Gibt es keine Route, antwortet die API mit `422` und dem `code` `no-route`.
- Gesetzliche Tempolimits liefert `GET /routing/v1/speed-limits`. Modellierte Geschwindigkeiten im Graphen sind keine Limits.
- Die Quelle muss sichtbar genannt werden, JSON-Antworten tragen dafür ein Feld `attribution`.

## Loslegen

Der Zugang ist kostenlos mit Konto und Token. Parameter und Antworten stehen im [Routing-Guide](https://docs.mapx.at/de/guides/navigation/) und in der [Referenz zur Routing-API](https://docs.mapx.at/de/api/directions/).

<div class="mx-btns">
{{< hextra/hero-button text="Kostenlos starten" link="https://account.mapx.at/login?lang=de" >}}
</div>
