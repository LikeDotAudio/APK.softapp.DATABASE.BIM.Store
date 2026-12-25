# DATABASE.BIM.Store contracts

## Server consumed (`DATABASE.server.BIM`, base `/api/bim`)

| Request | Use | Kept at |
|---|---|---|
| `GET /stats`, `/facets`, `/parts?…`, `/makers`, `/makers/<slug>` | home, catalogue, makers | `js/api.js:60-69`, `js/logic.js` `partsQuery`, `facetsQuery` |
| `GET /parts/<maker>/<model>` | part page | `js/api.js`, `js/logic.js:220` `partUrl` |
| `GET …/<model>.svg`, `.ifc`, `.json` | panel drawing, downloads (`.ifc` with `Accept: model/step`) | `js/api.js:82-92` |
| `GET /parts/<id>/live` | live bench devices, through the picker | `js/app.js:634` `showLive` |
| `PUT /parts/<maker>/<model>` | save edited JSON | `js/api.js:70` |
| `DELETE /parts/<maker>/<model>` | delete a part | `js/api.js:75` |

All requests use `credentials: 'same-origin'`. Multi-value filters are comma-joined; flags are `=1` (`js/logic.js:15-17`). Page size is 48 (`js/logic.js:27`).

## Addresses (hash routes)

`#/`, `#/catalog?q=&category=&maker=&class=&stage=&connector=&ru=&has_image=1&has_ports=1&sort=&page=&layout=`, `#/maker/<slug>`, `#/makers?q=`, `#/part/<maker>/<model>` (`js/logic.js:93` `parseHash`, `:117` `buildHash`). Sorts: `featured, name, model, ports, ru, updated` (`js/logic.js:19`).

## Configuration

| Item | Kept at |
|---|---|
| `?api=<url>` overrides and is remembered; `?api=` forgets; default `/api/bim` | `js/logic.js:195-212` |
| `localStorage` key `apk.bim.store.api` | `js/logic.js:196` |

## The library picker (contract `apk.bim.library@1`)

`js/bimLibrary.js` loads `/APK%3AOS/system/bim/library/picker.js`, then `https://apk.audio/…` (`:21`). It returns `{bim, ref}`; a reference is `{part, url, rev[, globalId]}` (`:54`). Drag type `application/x-apk-bim` (`:26`), shortcut `Ctrl+Shift+L` (`:27`). The file header says the same file is in every editor that adds a device.

## Data schema and formats

Part schema `apk.bim.part/1` (owned by `DATABASE.server.BIM`). Downloads: IFC4 / IFC4X3 STEP (`.ifc`), BIM JSON, SVG panel.

## App description and problem codes

`APKSoftapp.describe` at `js/app.js:604`. Status to code mapping at `js/api.js:19` (`fetch_failed`, `http_forbidden`, `http_not_found`, `timeout`, `http_server_error`, `save_failed`, `bad_input`); the codes come from `contracts/problems`.

## Tests

`npm test` runs `node --test tests/*.test.mjs`.
