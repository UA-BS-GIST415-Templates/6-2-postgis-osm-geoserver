# Assignment: PostGIS to GeoServer
## Worth: 30 Points

## Overview

GeoServer most commonly serves data from spatial databases. Using a PostGIS database as the backend means GeoServer always serves the most current data — updating a record in PostGIS automatically updates what GeoServer serves, with no file re-imports required. This is the architecture behind most production web GIS systems.

In this assignment you will import OpenStreetMap (OSM) data for Arizona into your PostGIS database, publish those layers through GeoServer, create custom styles (SLDs) in QGIS, and build a Layer Group showing the complete OSM dataset for Tucson.

## Prerequisites

- PostGIS and GeoServer running via `docker compose` (from Assignment 6-0)
- The `gist415` Docker network is active
- QGIS installed
- PgAdmin connected to your PostGIS instance

## Deliverables

Submit a Pull Request from a branch named `osm` → `master`. Your branch must contain:

| File | Points | Description |
|------|--------|-------------|
| `landuse.sld` | 5 pts | SLD style file for the `landuse` layer |
| `roads.sld` | 5 pts | SLD style file for the `roads` layer |
| `pois.sld` | 5 pts | SLD style file for the `pois` layer |
| `geoserver_layer_group_preview.png` | 5 pts | OpenLayers preview of the `osm` Layer Group, zoomed into Tucson |
| `qgis_layer_group_preview.png` | 5 pts | QGIS view of the `osm` Layer Group via WMS |
| Pull Request | 5 pts | PR from `osm` → `master`, not merged |

---

## Assignment

### 1. Import OSM Data into PostGIS

With your PostGIS container running on the `gist415` network, run the following command to import Arizona OpenStreetMap data into a new database named `arizona`:

```
docker run --network gist415 \
  -e STATE=arizona \
  -e DATABASE=arizona \
  aaryno/populate-docker-geo populate-postgis.sh
```

This will download OSM data from Geofabrik and import it directly into your PostGIS database. You will see many `INSERT 0 1` lines as rows are inserted. The import takes several minutes depending on your internet connection.

> **Note:** If the `aaryno/populate-docker-geo` image is unavailable, contact your instructor for an alternative data import method.

Once complete, verify the import in PgAdmin by connecting to the `arizona` database and checking that tables like `roads`, `landuse`, `pois`, `buildings_a`, etc. exist.

### 2. Load the Layers in GeoServer

Open GeoServer in your browser at: [http://localhost:8280/geoserver/web](http://localhost:8280/geoserver/web)

Login with: `admin` / `geoserver`

#### Create a Workspace Named `osm`

GeoServer uses workspaces to organize data, similar to how folders organize files. Create a workspace for all your OSM data:

1. In the left menu, click **Workspaces** → **Add new workspace**
2. Name: `osm`
3. Namespace URI: `osm`
4. Check **Default workspace**
5. Click **Submit**

Reference: [docs.geoserver.org/stable/en/user/data/webadmin/workspaces.html](https://docs.geoserver.org/stable/en/user/data/webadmin/workspaces.html)

#### Create a PostGIS Data Store Named `osm`

A data store tells GeoServer where to find the data. Create a PostGIS data store pointing to your `arizona` database:

1. In the left menu, click **Stores** → **Add new store** → **PostGIS**
2. Workspace: `osm`
3. Data Source Name: `osm`
4. Host: `postgis` (this is the container hostname on the `gist415` network)
5. Port: `5432`
6. Database: `arizona`
7. User: `postgres`
8. Password: `postgres`
9. Click **Save**

Reference: [docs.geoserver.org/stable/en/user/data/database/postgis.html](https://docs.geoserver.org/stable/en/user/data/database/postgis.html)

#### Publish Layers

After saving the data store, GeoServer will list your available PostGIS tables. Click **Publish** for each of the following layers:

- `buildings_a`
- `landuse`
- `pois`
- `roads`
- `waterways`
- `water_a`
- `places`

For each layer, scroll to the **Bounding Boxes** section and click:
1. **Compute from data**
2. **Compute from native bounds**

Then click **Save**. Repeat for all layers.

Use **Layer Preview** (left menu) to verify each layer renders correctly before moving on.

### 3. Create Styles in QGIS

Open QGIS. Add your PostGIS layers via **Layer** → **Add Layer** → **Add PostGIS Layers**. Connect to `localhost:25432` with the `arizona` database.

For the `landuse`, `roads`, and `pois` layers:

1. Right-click the layer → **Properties** → **Symbology**
2. Change the style type to **Categorized** and select an appropriate column (e.g., `type` for landuse and pois, `type` or `highway` for roads)
3. Click **Classify** to load all unique values
4. Customize colors if desired
5. At the bottom of the dialog, click the **Style** drop-down → **Save Style** → **SLD Style File**
6. Name the file to match the table name (e.g., `landuse.sld`, `roads.sld`, `pois.sld`)

### 4. Upload Styles to GeoServer

In GeoServer:

1. Click **Styles** in the left menu → **Add a new style**
2. Name: `landuse` (matching the table name)
3. Workspace: `osm`
4. Click **Choose File** and select your SLD file
5. Click **Upload**
6. Click **Validate** to check for errors
7. Click **Submit**

Repeat for `roads.sld` and `pois.sld`.

To associate a style with its layer:
1. Click **Layers** → click the layer name
2. Click the **Publishing** tab
3. Under **WMS Settings**, change the **Default Style** to your new style
4. Click **Save**

### 5. Create a Layer Group

A Layer Group lets you serve multiple layers as a single named layer, with rendering order controlled in GeoServer.

1. Click **Layer Groups** in the left menu → **Add new layer group**
2. Name: `osm`
3. Title: `OSM Arizona`
4. Workspace: `osm`
5. Add all your published layers using **Add Layer**
6. Arrange order so that **polygon layers** (buildings_a, landuse, water_a) are at the **top** of the list (drawn first = underneath) and **line/point layers** (roads, waterways, pois, places) are at the **bottom** (drawn last = on top)
7. Click **Generate Bounds**
8. Click **Save**

Reference: [docs.geoserver.org/stable/en/user/data/webadmin/layergroups.html](https://docs.geoserver.org/stable/en/user/data/webadmin/layergroups.html)

### 6. Capture Deliverable Screenshots

**GeoServer screenshot:** Go to **Layer Preview** → find your `osm:osm` layer group → click **OpenLayers**. Zoom into Tucson, Arizona. Take a screenshot and name it `geoserver_layer_group_preview.png`.

**QGIS screenshot:** In QGIS, go to **Layer** → **Add Layer** → **Add WMS/WMTS Layer**. Create a new connection using the WMS GetCapabilities URL from the GeoServer Demos page. Connect and add your `osm` Layer Group. Take a screenshot of the QGIS desktop showing both the layer list and the map. Name it `qgis_layer_group_preview.png`.

---

## Submission

1. Add all five SLD files and two screenshots to a branch named `osm`
2. Commit: `Add OSM layers, SLDs, and GeoServer screenshots`
3. Push and open a Pull Request from `osm` → `master`
4. Do NOT merge — leave the PR open for instructor review

---

## Troubleshooting

| Problem | Solution |
|---------|----------|
| OSM import fails to connect to PostGIS | Make sure PostGIS is running with `--name postgis` and `--network gist415`. Check with `docker ps` |
| GeoServer can't connect to PostGIS data store | Use `postgis` as the host (container name on the network), not `localhost` |
| Layer Preview shows blank/gray map | The bounding box may not be set. Edit the layer and click `Compute from data` in the Bounding Box section |
| SLD validation errors | Open the SLD file in a text editor to inspect. Common issues: invalid color values or missing `<FeatureTypeStyle>` wrapper |
| QGIS can't add WMS layer | Use the WMS GetCapabilities URL from the GeoServer Demos page, not the GeoServer home page URL |
