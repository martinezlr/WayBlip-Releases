
# WayBlip — Privacy Policy / Política de privacidad

**Last updated / Última actualización: December 8, 2026**

---

# 🇪🇸 Política de privacidad

## 1. Información general

WayBlip es una aplicación Android de gestión personal de puntos de interés.

Permite guardar lugares, descripciones, coordenadas, categorías, favoritos y fotografías en el dispositivo.

WayBlip no proporciona cuentas de usuario, autenticación propia ni un servidor del desarrollador para almacenar o sincronizar los datos guardados.

La aplicación utiliza servicios externos para proporcionar cartografía, geocodificación y navegación. Estos servicios se describen en esta política.

## 2. Datos almacenados localmente

WayBlip puede almacenar en el dispositivo:

- Nombres de lugares.
- Descripciones y notas.
- Coordenadas geográficas.
- Categorías e iconos.
- Estado de favoritos.
- Fotografías asociadas a los lugares.

La información de los lugares se almacena mediante SQLite y Room. Los archivos correspondientes se guardan en el almacenamiento utilizado por la aplicación.

El proyecto no dispone de un servidor propio que reciba los lugares guardados, sus descripciones ni las fotografías.

## 3. Permisos de Android

La aplicación utiliza los siguientes permisos:

- INTERNET: necesario para cargar recursos cartográficos y realizar búsquedas.
- ACCESS_COARSE_LOCATION: acceso a ubicación aproximada cuando el usuario concede el permiso.
- ACCESS_FINE_LOCATION: acceso a ubicación precisa cuando el usuario concede el permiso.

Las funciones de ubicación dependen de los permisos concedidos mediante Android.

WayBlip no declara ACCESS_BACKGROUND_LOCATION y no está diseñada para realizar un seguimiento continuo de la ubicación en segundo plano.

El manifiesto principal no declara permisos de cámara, micrófono ni contactos.

## 4. Servicios externos

### 4.1 OpenFreeMap

WayBlip utiliza OpenFreeMap para cargar los mapas mediante MapLibre.

Servicio:
https://openfreemap.org/

Privacidad:
https://openfreemap.org/privacy/

Condiciones:
https://openfreemap.org/tos/

Las solicitudes cartográficas pueden transmitir información técnica de conexión y las zonas del mapa solicitadas.

El tratamiento de esta información se rige por las condiciones y la política de privacidad del proveedor, que pueden cambiar.

### 4.2 OpenStreetMap y OpenMapTiles

La cartografía utiliza datos y componentes de proyectos externos, incluidos OpenStreetMap y OpenMapTiles.

OpenStreetMap distribuye sus datos bajo la licencia Open Database License (ODbL).

OpenMapTiles utiliza licencias específicas para su código, esquema y diseño cartográfico.

WayBlip mantiene los créditos correspondientes en la interfaz del mapa.

Información de derechos y licencias:
https://www.openstreetmap.org/copyright

Proyecto OpenMapTiles:
https://openmaptiles.org/

### 4.3 Photon — búsqueda de calles y direcciones

WayBlip utiliza el servicio público de geocodificación Photon para buscar calles, direcciones y lugares.

Servicio:
https://photon.komoot.io/

Proyecto:
https://github.com/komoot/photon

Al realizar una búsqueda, WayBlip puede transmitir a Photon:

- El texto introducido en la barra de búsqueda.
- Las coordenadas del centro actual del mapa, cuando están disponibles.
- El idioma solicitado y parámetros técnicos de búsqueda.
- Información técnica de conexión necesaria para realizar la solicitud.

Las coordenadas del centro del mapa se utilizan para priorizar resultados cercanos. No equivalen necesariamente a la ubicación GPS del usuario.

Los lugares guardados, sus descripciones y las fotografías no se incluyen en las solicitudes de búsqueda.

El servidor público de Photon está sujeto a límites de uso razonable, puede limitar solicitudes excesivas y no garantiza disponibilidad permanente.

Photon utiliza datos de OpenStreetMap. La búsqueda muestra la atribución correspondiente.

WayBlip no controla el funcionamiento, los registros técnicos ni los periodos de conservación del servicio público de Photon.

### 4.4 Google Maps

WayBlip permite abrir Google Maps para obtener indicaciones hacia un lugar guardado.

Cuando el usuario utiliza esta función, las coordenadas del destino se incluyen en el enlace externo que abre Google Maps.

El tratamiento posterior queda sujeto a las políticas y condiciones de Google.

Privacidad:
https://policies.google.com/privacy

Documentación:
https://developers.google.com/maps/documentation/urls/get-started

## 5. Copias de seguridad

WayBlip permite exportar e importar manualmente copias de seguridad en formato JSON.

Estos archivos contienen información de lugares y categorías, pero no incluyen fotografías.

Las copias automáticas de Android están desactivadas mediante la configuración del manifiesto y existen reglas de exclusión para copias en la nube y transferencias entre dispositivos.

El usuario decide dónde guardar los archivos exportados.

Los proveedores externos de almacenamiento pueden aplicar sus propias condiciones y políticas de privacidad.

Los archivos JSON exportados fuera del almacenamiento privado de la aplicación deben eliminarse por separado.

## 6. Publicidad y analítica

La versión actual de WayBlip no incorpora funciones propias de publicidad, cuentas de usuario ni sincronización con servidores del desarrollador.

El inventario de dependencias de ejecución revisado para esta versión no identifica SDK de publicidad o analítica.

Los proveedores externos de cartografía y geocodificación pueden realizar sus propios registros técnicos conforme a sus políticas.

## 7. Eliminación de datos

Los datos almacenados en el espacio privado de WayBlip pueden eliminarse borrando los datos de la aplicación o desinstalándola.

Los archivos JSON exportados a otra ubicación deben eliminarse por separado.

Los datos técnicos que puedan haber sido procesados por servicios externos están sujetos a las políticas de esos proveedores.

## 8. Contacto del proyecto

Proyecto: WayBlip.

Página pública:
https://github.com/martinezlr/WayBlip-Releases

Perfil del proyecto:
https://github.com/martinezlr

Este canal se proporciona para consultas generales sobre el proyecto. No se deben publicar datos personales o información sensible en espacios públicos de GitHub.

## 9. Cambios en esta política

Esta política podrá actualizarse cuando cambien las funcionalidades de WayBlip, sus dependencias o los servicios externos utilizados.

La fecha de la última actualización se indica al comienzo del documento.

---

# 🇬🇧 Privacy Policy

## 1. General information

WayBlip is an Android application for personal point-of-interest management.

It allows users to save places, descriptions, coordinates, categories, favorites and photographs on their devices.

WayBlip does not provide user accounts, its own authentication system or a developer-operated server for storing or synchronizing saved data.

The application uses external services for mapping, geocoding and navigation. These services are described in this policy.

## 2. Data stored locally

WayBlip may store the following information on the device:

- Place names.
- Descriptions and notes.
- Geographic coordinates.
- Categories and icons.
- Favorite status.
- Photographs associated with places.

Place information is stored using SQLite and Room. Corresponding files are stored in the application's storage.

The project does not operate a proprietary server that receives saved places, their descriptions or photographs.

## 3. Android permissions

The application uses the following permissions:

- INTERNET: required to load map resources and perform searches.
- ACCESS_COARSE_LOCATION: approximate location access when permission is granted.
- ACCESS_FINE_LOCATION: precise location access when permission is granted.

Location features depend on permissions granted through Android.

WayBlip does not declare ACCESS_BACKGROUND_LOCATION and is not designed to continuously track location in the background.

The main application manifest does not declare camera, microphone or contacts permissions.

## 4. External services

### 4.1 OpenFreeMap

WayBlip uses OpenFreeMap to load maps through MapLibre.

Service:
https://openfreemap.org/

Privacy:
https://openfreemap.org/privacy/

Terms:
https://openfreemap.org/tos/

Map requests may transmit technical connection information and the requested map areas.

Processing is governed by the provider's terms and privacy policy, which may change.

### 4.2 OpenStreetMap and OpenMapTiles

The map uses data and components from external projects, including OpenStreetMap and OpenMapTiles.

OpenStreetMap distributes its data under the Open Database License (ODbL).

OpenMapTiles uses specific licenses for its code, schema and cartographic design.

WayBlip retains the relevant credits in the map interface.

Copyright and licensing:
https://www.openstreetmap.org/copyright

OpenMapTiles:
https://openmaptiles.org/

### 4.3 Photon — street and address search

WayBlip uses the public Photon geocoding service to search for streets, addresses and places.

Service:
https://photon.komoot.io/

Project:
https://github.com/komoot/photon

When a search is performed, WayBlip may send Photon:

- The text entered in the search bar.
- The coordinates of the current map center, when available.
- The requested language and technical search parameters.
- Technical connection information required to make the request.

Map-center coordinates are used to prioritize nearby results. They do not necessarily represent the user's GPS location.

Saved places, descriptions and photographs are not included in search requests.

The public Photon server is subject to reasonable-use limits, may restrict excessive requests and does not guarantee permanent availability.

Photon uses OpenStreetMap data. Search results display the corresponding attribution.

WayBlip does not control the public Photon service's operation, technical logs or data retention periods.

### 4.4 Google Maps

WayBlip can open Google Maps to obtain directions to a saved place.

When the user uses this feature, destination coordinates are included in the external link that opens Google Maps.

Subsequent processing is governed by Google's own policies and terms.

Privacy:
https://policies.google.com/privacy

Documentation:
https://developers.google.com/maps/documentation/urls/get-started

## 5. Backups

WayBlip allows users to manually export and import JSON backups.

These files contain place and category information but do not include photographs.

Android automatic backups are disabled through the application manifest configuration, and exclusion rules are provided for cloud backups and device transfers.

Users choose where exported backup files are stored.

External storage providers may apply their own terms and privacy policies.

JSON files exported outside the application's private storage must be deleted separately.

## 6. Advertising and analytics

The current version of WayBlip does not implement its own advertising, user accounts or synchronization with developer-operated servers.

The runtime dependency inventory reviewed for this version does not identify advertising or analytics SDKs.

External mapping and geocoding providers may maintain their own technical logs under their respective policies.

## 7. Data deletion

Data stored in WayBlip's private application storage can be deleted by clearing application data or uninstalling the application.

JSON backup files exported to another location must be deleted separately.

Technical data processed by external services is subject to those providers' policies.

## 8. Project contact

Project: WayBlip.

Public project page:
https://github.com/martinezlr/WayBlip-Releases

Project profile:
https://github.com/martinezlr

This channel is provided for general project enquiries. Do not post personal data or sensitive information in public GitHub spaces.

## 9. Changes to this policy

This policy may be updated when WayBlip's features, dependencies or external services change.

The last updated date is shown at the beginning of this document.
