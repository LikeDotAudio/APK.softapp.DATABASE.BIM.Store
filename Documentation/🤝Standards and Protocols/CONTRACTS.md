# DATABASE.BIM.Store contracts

## Server consumed (`DATABASE.server.BIM`, base `/api/bim`)

| Request | Use | Kept at |
|---|---|---|
| `GET /stats`, `/facets?…`, `/parts?…`, `/makers`, `/makers/<slug>` | home, catalogue, makers | `js/api.js:63-68`, `js/logic.js:146-158` |
| `GET /schema` | exported as `api.schema()`; the page does not call it | `js/api.js:64` |
| `GET /parts/<maker>/<model>` | part page | `js/api.js:69`, `js/logic.js:220` |
| `GET …/<model>.svg`, `.json`, `.ifc` | panel drawing and downloads (`.ifc` with `Accept: model/step`, never cached) | `js/api.js:80-93`, `js/app.js:403-405` |
| `GET /parts/<id>/live` | live bench devices, through the picker (`APKLibrary.liveDevices`) | `js/app.js:609`, `:639` |
| `PUT /parts/<maker>/<model>` | save edited JSON (`Content-Type: application/json`) | `js/api.js:37`, `:70-74` |
| `DELETE /parts/<maker>/<model>` | delete a part | `js/api.js:75-79` |

All requests use `credentials: 'same-origin'` (`js/api.js:39`). GET replies are cached for the page's life; a write clears the cache (`:52-58`, `:72`). Writes need the bench credential at the gateway (WEB.Traffic-Router) (`js/logic.js:461-463`).

### Query parameters

`q`, `maker`, `category`, `class`, `stage`, `connector`, `ru` (comma-joined), `has_image=1`, `has_ports=1`, `sort`, `offset`, `limit` (`js/logic.js:15-17`, `:72-83`, `:146-152`). Page size 48 (`:27`). Sorts: `featured, name, model, ports, ru, updated` (`:19-26`). The home page also asks `limit=12`, the maker shelf `limit=13` (`js/app.js:194-201`, `:448`). Stages: `stub`, `declared`, `seeded` (`js/logic.js:262`).

### Reply fields read

| Reply | Fields | Kept at |
|---|---|---|
| `/stats` | `parts`, `makers`, `declared`, `ports`, `by_category{}` | `js/app.js:76-79`, `:206-211` |
| `/parts` | `items[]`, `offset`, `total` | `js/app.js:249-270` |
| part summary | `id, image, symbol, model, name, manufacturer, maker, category, class, stage, rack_units, port_count, connectors[], description` | `js/app.js:159-171`, `js/logic.js:226-288` |
| `/facets` | per key `[{value, label, count}]` | `js/app.js:252`, `:309-323` |
| `/makers[/<slug>]` | `id, name, parts, icon, sector, aka[], portal/portals/links/website` | `js/app.js:205-219`, `:296-306`, `:451-457` |
| part | `id, maker, manufacturer, model, name, part_number, category, class, stage, symbol, description, aka[], note, sources[], updated_at`, `physical{rack_units,width_mm,height_mm,depth_mm,weight_kg,mount}`, `power{watts,btu_hr,voltage_v,current_a}`, `ext{}`, `ports[]{block,group,side,connector,signal,domain,face,count,labels}`, `media{product_page,manuals[{type,url}],images[{view,url}]}` | `js/logic.js:291-397`, `js/app.js:364-431` |
| error | `{error: string}` | `js/logic.js:457` |

## Addresses (hash routes)

`#/`, `#/catalog?…` (filter parameters plus `sort`, `page`, `layout=list`), `#/maker/<slug>?…`, `#/makers?q=`, `#/part/<maker>/<model>` (`js/logic.js:93-136`). Defaults stay out of the hash.

## Links out

`../../EDITORS/EDITORS.Device/index.html?part=<encoded id>` (`js/logic.js:232-234`). Links from records are allowed only when `http(s)`, a root path or a `./` `../` path (`:422-426`).

## Configuration

| Item | Kept at |
|---|---|
| `?api=<url>` overrides and is remembered; `?api=` forgets; default `/api/bim` | `js/logic.js:195-212` |
| `localStorage` key `apk.bim.store.api` | `js/logic.js:196`, `js/app.js:43-48` |

## The library picker (contract `apk.bim.library@1`)

`js/bimLibrary.js` loads `/APK%3AOS/system/bim/library/picker.js`, then the `https://apk.audio/` copy (`:21-22`); `setPickerUrls()` overrides. It expects `window.APKLibrary` with `pick()`, `liveDevices(id, base)` and `openDefaultGui(device, name)` (`:37`, `:69-77`; `js/app.js:634-654`). A pick is `[{bim, ref}]`; cancel rejects with `AbortError` / `cancelled`. An element keeps `{bimId, bimRef:{part, url, rev[, globalId]}}` (`:54-66`). Drag type `application/x-apk-bim` carries `{bim, ref}` (`:26`, `:121-128`); shortcut Ctrl or Command+Shift+L (`:80-82`). Exports: `PICKER_URLS, setPickerUrls, BIM_MIME, SHORTCUT, loadLibrary, bimRefOf, bimFields, pickFromLibrary, isLibraryShortcut, libraryButton, readLibraryDrop, acceptLibraryDrops`. The Store page uses only `loadLibrary` (`js/app.js:16`). Live device fields read: `name, serial, address, resource, state (online|graveyard|…), panel{at[],key}` (`js/app.js:646-650`).

## Shared browser globals

| Global | Use | Kept at |
|---|---|---|
| `APKSoftapp` | `describe, explain, problem, showProblem, saveModel(part,{name,toIfc})` | `js/app.js:117-134`, `:549-555`, `:604` |
| `APKTable` | `markup()`, `scan()`; table ids `bim-store-spec-<n>`, `bim-store-ports` | `js/app.js:35-39`, `:414`, `:420`, `:441` |

## Data schema and files

Part schema `apk.bim.part/1` (owned by `DATABASE.server.BIM`). The footer states dimensions in mm, weight kg, power W, no prices (`index.html:41`). Downloads are named `<maker>_<model>.ifc`, `.bim.json`, `.svg` (`js/app.js:403-405`); Save Model writes `.ifc` (IFC4X3 type library) and `.json` (`:549-553`).

## App description and problem codes

`APKSoftapp.describe` at `js/app.js:604-628`, with the problem codes `fetch_failed, http_not_found, http_forbidden, http_server_error, bad_json, bad_input, save_failed`. Status mapping at `js/api.js:19-26`: 0 `fetch_failed`; 401/403 `http_forbidden`; 404/410 `http_not_found`; 408/504 `timeout`; other 5xx `http_server_error` for GET and `save_failed` for writes; else `bad_input`. Messages for 409, 413 (4 MB limit) and 422 are in `js/logic.js:465-467`. Codes come from `contracts/problems`.

## Manifest and tests

`display.json`: id `BIM_Store`, `kind: web`, `class: execution`, group `Design` / `Hardware & Devices`, `autostart: false`. `package.json` 2.0.0; `npm test` runs `node --test tests/*.test.mjs`.

## Audit coverage

Read line by line: `display.json`, `index.html`, `package.json`, `js/api.js`, `js/app.js`, `js/bimLibrary.js`, `js/logic.js`, `tests/api.test.mjs`, `tests/bimLibrary.test.mjs`, `css/store.css`, and `tests/logic.test.mjs`.

Not read: `vendor/` (vendored copies), `README.md` and other documentation pages.
