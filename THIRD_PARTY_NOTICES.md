
# WayBlip — Third-Party Notices

WayBlip uses third-party open-source software, geographic data and external services.

This document identifies the principal runtime dependencies and external services reviewed for this release. It is not intended to be an exhaustive inventory of every transitive dependency.

## 1. Android and Kotlin libraries

The principal Android and Kotlin dependencies include:

- Kotlin Standard Library 2.2.10
- AndroidX Activity Compose 1.13.0
- AndroidX Core KTX 1.18.0
- Jetpack Compose UI 1.11.2
- Jetpack Compose Material 3 1.4.0
- Compose Material Icons Extended 1.7.8
- AndroidX Navigation Compose 2.10.2
- AndroidX Lifecycle 2.11.1
- AndroidX Room 2.8.5
- AndroidX SQLite 2.6.2
- Kotlin Coroutines 1.10.2
- Gson 2.10.1
- OkHttp 4.12.0
- Okio 3.6.0
- Timber 5.0.1
- JSpecify 1.0.0
- JetBrains Java Annotations 23.0.0
- Guava ListenableFuture 1.0

The listed libraries are distributed under the Apache License 2.0, according to their respective project license information.

Apache License 2.0:
https://www.apache.org/licenses/LICENSE-2.0

## 2. MapLibre

WayBlip uses MapLibre Native Android to display interactive maps.

Principal components:

- MapLibre Native Android SDK 13.8.0
- MapLibre Android Gestures 0.0.4
- MapLibre Android Turf 6.0.1
- MapLibre Android GeoJSON 6.0.1

The identified licenses are:

- MapLibre Native Android SDK: BSD 2-Clause.
- MapLibre Android Gestures: BSD 2-Clause.
- MapLibre Turf and GeoJSON utilities: Apache License 2.0.

Applicable copyright notices and license conditions must be retained when redistributing these components.

MapLibre Native Android license:
https://github.com/maplibre/maplibre-native/blob/main/platform/android/LICENSE.md

Project:
https://github.com/maplibre/maplibre-native

## 3. OpenMapTiles

WayBlip uses a map style based on the OpenMapTiles schema and cartographic design.

The OpenMapTiles project identifies:

- BSD 3-Clause License for its code and schema.
- Creative Commons Attribution 4.0 International (CC BY 4.0) for its cartographic design.

Attribution is required.

Official license:
https://github.com/openmaptiles/openmaptiles/blob/master/LICENSE.md

Project:
https://openmaptiles.org/

## 4. OpenStreetMap

The underlying geographic data includes OpenStreetMap data.

OpenStreetMap data is licensed under the Open Database License 1.0 (ODbL).

Attribution to OpenStreetMap contributors is required.

Copyright and licensing:
https://www.openstreetmap.org/copyright

ODbL 1.0:
https://opendatacommons.org/licenses/odbl/1-0/

## 5. OpenFreeMap

WayBlip uses the public OpenFreeMap tile service.

OpenFreeMap is an external hosted service and is not an Android library bundled with the application.

Map style endpoint:
https://tiles.openfreemap.org/styles/liberty

Terms of Service:
https://openfreemap.org/tos/

Privacy Policy:
https://openfreemap.org/privacy/

Availability and conditions are governed by the provider's own terms and policies.

## 6. Photon

WayBlip uses the public Photon geocoding API for street, address and place searches.

Photon is an external HTTPS service. The Photon server is not bundled or hosted by WayBlip.

Service:
https://photon.komoot.io/

Open-source project:
https://github.com/komoot/photon

Photon is an open-source geocoder built for OpenStreetMap data.

The public demo server is intended for reasonable use. Excessive use may be restricted, and availability is not guaranteed.

The application sends search text and, when available, the current map center coordinates to prioritize nearby results.

OpenStreetMap attribution applies to the geographic data used by Photon.

## 7. Google Maps

WayBlip can open Google Maps through external Maps URLs to provide directions to saved locations.

The application uses external URLs and does not include the Google Maps Android SDK in the supplied release runtime dependency inventory.

Google Maps URLs documentation:
https://developers.google.com/maps/documentation/urls/get-started

When the user requests directions, the selected destination coordinates are included in the external navigation URL.

Google services are subject to Google's own terms and policies.

## 8. Map attribution

The application displays map provider credits through the MapLibre attribution interface.

The map attribution includes:

- MapLibre Android
- OpenFreeMap
- OpenMapTiles
- OpenStreetMap contributors

The street-search interface also identifies Photon and OpenStreetMap contributors.

These attributions must remain accessible and must not be removed or obscured.

## 9. License information

Principal license references:

- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0
- BSD 2-Clause: https://opensource.org/license/bsd-2-clause
- BSD 3-Clause: https://opensource.org/license/bsd-3-clause
- CC BY 4.0: https://creativecommons.org/licenses/by/4.0/legalcode
- Open Database License 1.0: https://opendatacommons.org/licenses/odbl/1-0/

Applicable copyright notices and full license texts must accompany distributed copies of third-party components as required by their respective licenses.

## 10. Scope and updates

This document identifies the principal dependencies and external services reviewed for this release.

It does not guarantee that every transitive dependency or every copyright holder is listed exhaustively.

The complete resolved release dependency graph and license metadata should be checked whenever application dependencies change.

This document should be updated when application dependencies, map providers or external services change.
