# potree-loader

A static [Potree](https://github.com/potree/potree) viewer that loads point clouds listed in its URL parameters.
It is served at **https://potree-loader.iconem.com/** (GitHub Pages).

The app used to live at `https://3d.iconem.com/apps/load_potree_project_from_urlparam/`. This repo is a copy of
that deployment: the same `index.html` and the same `Potree_1.8.2/` build folder, byte for byte, less `libs/Cesium/`
and the five Potree examples that load it (the loader never does; GitHub's push protection rejects Cesium.js for the
public Mapbox token built into it). To move an old link,
change only the host:

```
https://3d.iconem.com/apps/load_potree_project_from_urlparam/?...   (old)
https://potree-loader.iconem.com/apps/load_potree_project_from_urlparam/?...   (redirects to the next line, query and hash kept)
https://potree-loader.iconem.com/?...   (new, canonical)
```

## Usage

```
https://potree-loader.iconem.com/?fit=true&c=elevation&datasetsUrls=["https://host/path/cloud.js"]
```

Template for viewers (`{href}` is the dataset URL, see [Encoding](#encoding)):

```
https://potree-loader.iconem.com/?fit=true&c=elevation&datasetsUrls=["{href}"]
```

Examples:

```
# Potree 1.x (cloud.js) on Azure Blob with a SAS token, colored by elevation
https://potree-loader.iconem.com/?fit=true&c=elevation&datasetsUrls=%5B%22https%3A%2F%2Fplatformproductionstor.blob.core.windows.net%2F<container>%2Fcloud.js%3Fsv%3D...%26sig%3D...%253D%22%5D

# Public COPC file, colored by classification
https://potree-loader.iconem.com/?fit=true&c=classification&datasetsUrls=%5B%22https%3A%2F%2Fs3.amazonaws.com%2Fhobu-lidar%2Fautzen-classified.copc.laz%22%5D

# Two datasets at once (the sample clouds shipped in this repo, relative URLs)
https://potree-loader.iconem.com/?fit=true&datasetsUrls=["Potree_1.8.2/pointclouds/lion_takanawa_ept_laz/ept.json","Potree_1.8.2/pointclouds/lion_takanawa/cloud.js"]

# Camera position and target set from the URL
https://potree-loader.iconem.com/?datasetsUrls=["https://host/cloud.js"]&position=[10;20;30]&target=[0;0;0]
```

## URL parameters

Only one of `datasetsUrls`/`r`, `potreeProjectUrl` and `potreeProjectJson` is used, in that order of priority.

| Param | Value | Effect |
|---|---|---|
| `datasetsUrls` | JSON array of URLs, `["url1","url2"]` | Loads each point cloud with `Potree.loadPointCloud`. The format is picked from the URL: `ept.json` (EPT), `.copc.laz` (COPC), `cloud.js` (Potree 1.x), `metadata.json` (Potree 2.0 / PotreeConverter 2), `.vpc` (Arena4D). Point size is set to adaptive. |
| `r` | same as `datasetsUrls` | Short alias, checked before `datasetsUrls`. |
| `c` | attribute name | Active color attribute for each loaded cloud, for example `elevation`, `rgba`, `intensity`, `classification`, `return number`, `gps-time`, `indices`, `level of detail`, `composite`. |
| `fit` | `true` / `false` | `true` calls `viewer.fitToScreen()` after each cloud loads (or after 2 s for projects). **Always pass it**: a missing value is read as `null` and works, but a value that is not JSON (such as `fit=yes`) throws and stops the script. |
| `potreeProjectUrl` | URL of a Potree project JSON | Loads a project exported from Potree (Scene → Export → Potree) with `viewer.loadProject(url)`. |
| `potreeProjectJson` | URL-encoded project JSON | Same, with the project JSON inlined in the URL (`decodeURI` then `JSON.parse`; it must have `"type": "Potree"`). |

The page then calls Potree's `viewer.loadSettingsFromURL()`, which reads these:

| Param | Value |
|---|---|
| `pointSize` | number |
| `FOV` | degrees (page default 60) |
| `opacity` | 0 to 1 |
| `edlEnabled` | `true` / `false` (page default `true`) |
| `edlRadius`, `edlStrength` | numbers |
| `pointBudget` | number (page default 5 000 000) |
| `showBoundingBox` | `true` / `false` |
| `position`, `target` | `[x;y;z]`, separated by semicolons |
| `background` | `skybox`, `gradient`, `black`, `white`, `null` |

Do not use `material`, `pointSizing` or `quality`. The page lists them, but Potree 1.8 has no `viewer.setMaterial`,
`setPointSizing` or `setQuality`, so they throw a TypeError and the settings after them (`position`, `target`,
`background`) are skipped. Use `c` for the color attribute.

## Encoding

Each parameter is decoded once (`decodeURIComponent`). The safest way to build a link is to URL-encode the whole
JSON array once:

```js
const url = "https://potree-loader.iconem.com/?fit=true&c=elevation&datasetsUrls="
  + encodeURIComponent(JSON.stringify([datasetUrl]));
```

**SAS-signed Azure URLs** work this way. A SAS token already contains `%` escapes (`st=2026-12-07T10%3A43%3A27Z`,
`sig=...%2F...%3D`). Encoding the array once turns them into `%253A`, `%252F`, `%253D`; the page decodes them back
to the exact signed URL. Do not paste a SAS URL raw into `datasetsUrls=[...]`: its `&` would split the query and its
`%3D` would be decoded, which breaks the signature.

For Potree 1.x (`cloud.js`) datasets, the bundled `potree.js` has an Iconem patch in `XHRFactory`. Potree builds child
URLs by appending paths to the `cloud.js` URL, which would put them after the `?sv=...` query. The patch moves the
query back to the end of each request URL, so the SAS token is sent with every tile. Without it, SAS-signed `cloud.js`
datasets do not load. COPC and EPT URLs use fetch/range requests and need no patch for a single-file COPC.

## CORS requirement

The page fetches data from the browser, so the data host must send CORS headers allowing the page's origin
(`https://potree-loader.iconem.com`, or `*`). COPC needs HTTP range requests too (`Range` request header allowed,
`Content-Range`/`Content-Length` exposed).

The Iconem storage account `platformproductionstor` currently answers `Access-Control-Allow-Origin: *`, so no change
is needed. If its CORS rule is ever narrowed to listed origins, add the new one:

```sh
az storage cors add --account-name platformproductionstor --services b \
  --methods GET HEAD OPTIONS --origins https://potree-loader.iconem.com \
  --allowed-headers '*' --exposed-headers '*' --max-age 3600
```

(Portal: Storage account → Resource sharing (CORS) → Blob service → add the origin with GET, HEAD, OPTIONS.)

## Contents

- `index.html`: the loader page (unchanged from 3d.iconem.com, it references `./Potree_1.8.2/`).
- `apps/load_potree_project_from_urlparam/index.html`: redirect to `/`, keeping query and hash.
- `Potree_1.8.2/`: the Potree build as deployed on 3d.iconem.com. It is the official
  [Potree 1.8.2 release](https://github.com/potree/potree/releases/tag/1.8.2) (2023-12-12, COPC support; the viewer
  shows "1.8.0" because the release did not bump `Potree.version`) with one change: `build/potree/potree.js` carries
  the SAS patch above (rebuilt 2024-09-09). Every other file matches the release zip. The page source is also on the
  `load-potree-project-from-urlparam` branch of https://github.com/jo-chemla/potree
  (`examples/load_potree_project_from_urlparam.html`), but that branch has no build and not the patch, so do not
  replace `potree.js` with a fresh build without porting it.
- `CNAME`, `.nojekyll`: GitHub Pages custom domain, and no Jekyll processing.

## Running locally

Any static file server works, for example:

```sh
python -m http.server 8000 --directory .
# http://localhost:8000/?fit=true&datasetsUrls=["Potree_1.8.2/pointclouds/lion_takanawa/cloud.js"]
```

`python -m http.server` does not support range requests, so a COPC file served by it locally will not load; remote
COPC files and GitHub Pages are fine.
