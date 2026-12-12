---
title: "Routing API Austria: directions and isochrones"
crumb: "Routing"
key: routing
layout: topic
translationKey: routing
url: /en/routing-api/
lastmod: 2026-11-17
images: ["/img/og-image.png"]
description: "Routing API for Austria: routes for car, truck, bike and foot, isochrones, travel-time matrix and tour optimization on the GIP road graph. Free with a token."
---

# Routing API for Austria: directions, isochrones and travel-time matrix

<p class="mx-lead">The routing API calculates routes for car, truck, bike and foot on the Austrian road graph. It also returns isochrones, travel-time matrices, map matching and tour optimization. It is meant for developers of route planners and of logistics, tourism and site-analysis applications in Austria.</p>

<div class="mx-btns">
{{< hextra/hero-button text="Get started free" link="https://account.mapx.at/login?lang=en" >}}
{{< hextra/hero-button text="Docs: routing" link="https://docs.mapx.at/guides/navigation/" style="background:transparent;color:inherit;border:1px solid rgb(156 163 175 / .5)" >}}
</div>

{{< demo id="routing" >}}

## What the API can do

- `POST /routing/v1/directions`: routes with 2 to 25 points, optionally with turn-by-turn steps, alternatives and voice and banner instructions. Profiles: `driving`, `driving-traffic`, `driving-truck`, `cycling`, `cycling-mtb`, `walking`. For an origin and a destination the short form `GET /routing/v1/directions` with `from`, `to` and `profile` is enough.
- `POST /routing/v1/isochrone`: isochrones, the area reachable in 5, 10 or 15 minutes (`times` in seconds). Walking plus public transport is calculated by `POST /transit/v1/isochrone`.
- `POST /routing/v1/matrix`: travel-time matrix and distances, up to 1000 sources and 1000 destinations, at most 2500 cells per request.
- `POST /routing/v1/matching`: map matching, snapping GPS points to the road network.
- `POST /routing/v1/optimization`: tour planning for several vehicles with capacities and time windows, including the best order of stops for one vehicle. Needs a secret token.
- Trucks: vehicle weight, height, width and length are taken into account. Tolls and motorways can be avoided with `exclude`.

## Example

A route from Vienna to Melk:

```bash
curl -s -H "Authorization: Bearer YOUR_TOKEN" "https://api.mapx.at/routing/v1/directions?profile=driving&from=16.3725,48.2085&to=15.3294,48.2272&overview=simplified" | jq
```

```js
const res = await fetch("https://api.mapx.at/routing/v1/directions?profile=driving&from=16.3725,48.2085&to=15.3294,48.2272&overview=simplified", { headers: { Authorization: "Bearer YOUR_TOKEN" } });
const data = await res.json();
```

Where can you get on foot in 5, 10 and 15 minutes? Computations are `POST` with a JSON body, times in seconds:

```bash
curl -s -X POST -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" \
  -d '{"profile":"walking","location":[16.3725,48.2085],"times":[300,600,900]}' \
  "https://api.mapx.at/routing/v1/isochrone" | jq
```

Travel times between three places:

```bash
curl -s -X POST -H "Authorization: Bearer YOUR_TOKEN" -H "Content-Type: application/json" \
  -d '{"profile":"driving","sources":[[16.3725,48.2085],[15.3294,48.2272],[14.2858,48.3069]]}' \
  "https://api.mapx.at/routing/v1/matrix" | jq
```

## Where the data comes from

Routing runs on the routing export of the Graph Integration Platform GIP.at (CC BY 4.0). Toll data comes from ASFINAG (CC BY 4.0). The source is open government data, OpenStreetMap is not used.

## Limitations

- Austria only.
- Routes, isochrones and map matching fall into the zone `route` with 5 requests per second, matrix and optimization into the zone `heavy` with 30 requests per minute.
- District-wide truck bans from free-text ordinances are not routed. Affected roads appear as a notice in the steps.
- `exclude: ["toll"]` also avoids motorway sections that need no vignette, because the road graph has no vignette attribute.
- Tour planning is limited to 10 vehicles. Up to 10 jobs are answered at once, larger tasks run as a job whose result you fetch.
- If there is no route the API answers `422` with the `code` `no-route`.
- Statutory speed limits come from `GET /routing/v1/speed-limits`. Modeled speeds in the graph are not limits.
- The source must be shown visibly, JSON responses carry an `attribution` field for this.

## Get started

Access is free with an account and a token. Parameters and responses are in the [routing guide](https://docs.mapx.at/guides/navigation/) and the [routing API reference](https://docs.mapx.at/api/directions/).

<div class="mx-btns">
{{< hextra/hero-button text="Get started free" link="https://account.mapx.at/login?lang=en" >}}
</div>
