# Google Maps / Places

## Descripción

**Estado real: NO implementado.**

Barberlytics Web **no usa** ninguna librería o SDK de Google Maps ni Google Places para autocompletar direcciones, mostrar mapas o resolver coordenadas. Todo lo relacionado con ubicación se maneja con:

1. **API propia del backend** (`general/get-states`, `general/get-cities`) — catálogos de países, estados y ciudades manuales.
2. **Inputs de texto libre** — el campo "Google Maps link" del [[Business Details]] es un simple `InputTextValidate` donde el owner pega la URL del mapa manualmente.

## Verificación

### `package.json`
No aparecen dependencias como:
- `@googlemaps/js-api-loader`
- `@react-google-maps/api`
- `google-map-react`
- `use-places-autocomplete`

### `index.html`
No carga el script `https://maps.googleapis.com/maps/api/js`.

### Handler `HandlerCountriesStatesCities`
`src/utils/handlerCountriesStatesCities.jsx` expone dos métodos:
- `getStates(country)` → `GET general/get-states?country=<code>`.
- `getCities(country, state)` → `GET general/get-cities?country=<code>&state=<code>`.

Ambos consultan el backend propio; los catálogos vienen precargados en la BD.

### Campos con "google maps" o "map"
- `Business Details` → `settingbusiness_google_maps` (array de `{location_google_maps, location_id}`) y `settingbusiness_google_maps_locations` (string por sucursal). Ambos son solo texto libre.
- `Locations` (`NewLocationsForm`) — usa `HandlerCountriesStatesCities` para dropdowns; no hay mapa embedido.
- `Customers` (`CustomersForm`) — idem para dirección del cliente.

## Endpoints backend usados en lugar de Places

| Verbo | Ruta | Uso |
|-------|------|-----|
| GET   | `general/get-states?country=<code>` | Listar estados/provincias de un país. |
| GET   | `general/get-cities?country=<code>&state=<code>` | Listar ciudades. |

Los países probablemente vienen de otro endpoint (`general/get-countries` o similar) — no verificado línea por línea.

## Consecuencias / limitaciones

- No hay autocomplete de direcciones. El usuario tipea manualmente calle, ciudad, zip.
- No hay validación geográfica (ej: verificar que un zip pertenezca a esa ciudad).
- No hay mapa embebido para mostrar la ubicación de la sucursal.
- La UX de "Google Maps link" en Business Details es débil: solo un `<input type="text">` con label.

## Recomendaciones futuras

Si se quiere agregar mapas/places:
1. Instalar `@react-google-maps/api` o similar.
2. Añadir API key en `env-*.js`.
3. Configurar restricciones de dominio en Google Cloud Console.
4. Reemplazar los inputs de dirección por `PlaceAutocomplete`.
5. Añadir `<Map>` embebido en el detalle de sucursal.

## Enlaces cruzados
- [[Business Details]]
- Módulo `11 - Companies & Locations`
- Módulo `07 - Customers`
