# Planet STAC Extension

- **Title:** Planet Labs
- **Identifier:** `https://planetlabs.github.io/stac-extension/{{version}}/schema.json` (see the [releases page](https://planetlabs.github.io/stac-extension/) for a list of published versions)
- **Field Name Prefix:** pl
- **Scope:** Item
- **Extension [Maturity Classification](https://github.com/radiantearth/stac-spec/tree/master/extensions/README.md#extension-maturity):** Proposal
- **Owner**: @cholmes @tschaub @m-mohr

This document describes the Planet Labs Extension to the [SpatioTemporal Asset Catalog](https://github.com/radiantearth/stac-spec) (STAC) specification. The extension defines fields specific to the products offered by Planet Labs.

The fields defined here are mostly mapped directly from the Item Properties defined in the [Planet API](https://developers.planet.com/docs/apis/data/items-assets/). If possible the fields are mapped to commonly used fields in STAC, including a variety of extensions (e.g. eo, view). See [Field mapping and scope](mapping.md) for a table that maps between Planet Item Properties and STAC fields. Sometimes fields don't map 1:1 and need a slight conversion, which will be mentioned in the description for each field here. It also gives an overview over the fields that are available for the individual item types.

**The following item types are covered by this extension:**

- PlanetScope:
  - [`PSOrthoTile`](https://developers.planet.com/docs/data/psorthotile/)
  - [`PSScene`](https://developers.planet.com/docs/data/psscene/)
- RapidEye:
  - [`REOrthoTile`](https://developers.planet.com/docs/data/reorthotile/)
  - [`REScene`](https://developers.planet.com/docs/data/rescene/)
- Pelican:
  - `PelicanScene`
- Tanager:
  - `TanagerScene`
  - `TanagerMethane`
- SkySat:
  - [`SkySatCollect`](https://developers.planet.com/docs/data/skysatcollect/)
  - [`SkySatScene`](https://developers.planet.com/docs/data/skysatscene/)
  - [`SkySatVideo`](https://developers.planet.com/docs/data/skysatvideo/)
- Landsat
  - [`Landsat8L1G`](https://developers.planet.com/docs/data/landsat-8/)
- MODIS
  - [`MOD09GA`, `MYD09GA`, `MOD09GQ`, `MYD09GQ`](https://developers.planet.com/apis/orders/product-bundles-reference/)
- Sentinel
  - [`Sentinel1`](https://developers.planet.com/apis/orders/product-bundles-reference/)
  - [`Sentinel2L1C`](https://developers.planet.com/docs/data/sentinel2l1c/)

The deprecated item types `PSScene3Band` and `PSScene4Band` are not supported and will not be validated.

**Important links for this extension:**

- Examples:
  - [Browse in STAC Browser](https://radiantearth.github.io/stac-browser/#/external/raw.githubusercontent.com/planetlabs/stac-extension/main/examples/catalog.json)
  - PlanetScope:
    - [PSScene Item](examples/items/psscene.json)
    - [PSOrthoTile Item](examples/items/psorthotile.json)
  - RapidEye:
    - [REOrthoTile Item](examples/items/psorthotile.json)
    - [REScene Item](examples/items/rescene.json)
  - SkySat:
    - [SkySatCollect Item](examples/items/skysatcollect.json)
    - [SkySatScene Item](examples/items/skysatscene.json)
  - Others:
    - [Landsat8L1G Item](examples/items/Landsat8L1G.json)
    - [MOD09GA Item](examples/items/MOD09GA.json)
    - [MOD09GQ Item](examples/items/MOD09GQ.json)
    - [MYD09GA Item](examples/items/MYD09GA.json)
    - [MYD09GQ Item](examples/items/MYD09GQ.json)
    - [Sentinel1 Item](examples/items/Sentinel1.json)
    - [Sentinel2L1C Item](examples/items/Sentinel2L1C.json)
- [JSON Schema](./schema.json)

## Generic alternatives to the `pl:` fields

Most of this extension predates the generic extensions that now cover the same
ground. Where a generic field exists it is the better choice: it is understood
by tools that have never heard of Planet, and it keeps one concept from having
two spellings across the STAC ecosystem. The `pl:` fields are not removed — items
already written with them stay valid — but new producers should prefer the
right-hand column.

| This extension | Generic alternative | Defined in |
| -------------- | ------------------- | ---------- |
| `pl:item_type` | `product:type` | [Product v1.1.0](https://github.com/stac-extensions/product) |
| `pl:quality_category` | `product:quality_status` | [Product v1.1.0](https://github.com/stac-extensions/product) |
| `pl:strip_id` | `instrument:datatake_id` | [Instruments v0.2.0](https://github.com/stac-extensions/instruments) |
| `pl:grid_cell` | `grid:code` | [Grid v1.1.0](https://github.com/stac-extensions/grid) |
| `pl:pixel_resolution` | `raster:spatial_resolution` | [Raster v2.0.0](https://github.com/stac-extensions/raster) |
| `pl:clear_percent` | `statistics`, e.g. `statistics.clear` | [STAC Common Metadata](https://github.com/radiantearth/stac-spec/blob/master/commons/common-metadata.md#statistics-object) |
| `pl:black_fill` | `statistics`, e.g. `statistics.black_fill` | [STAC Common Metadata](https://github.com/radiantearth/stac-spec/blob/master/commons/common-metadata.md#statistics-object) |

Notes on the ones that are not a straight rename:

- **`pl:quality_category` → `product:quality_status`** also changes the values.
  `product:quality_status` is `nominal` or `degraded`, so `standard` becomes
  `nominal` and `test` becomes `degraded`.
- **`pl:pixel_resolution` → `raster:spatial_resolution`** carries the same
  number. The resolution is also implicit in `proj:transform`, whose first and
  fifth elements are the pixel size, so an Item that already has a transform is
  not obliged to state it twice.
- **`pl:clear_percent` and `pl:black_fill` have no dedicated generic field.**
  The Statistics Object is the place for them: it documents `minimum`,
  `maximum`, `mean` and friends, but says explicitly that "the object can also
  be extended with other statistical sizes that are not listed below ... such as
  vegetation cover, land cover". Note that `black_fill` is a 0 - 1 ratio in
  Planet's own output, not the 0 - 100 percentage this extension's table claims.
- **`pl:grid_cell` → `grid:code`** needs a prefixed code rather than the bare
  identifier. The Grid extension documents two Planet grids:
  - **Mosaic quads**, `PLQ-L{level}-{size}-{x}E-{y}N`, for example
    `PLQ-L15-4096-1107E-1360N`. Merged, and in Grid v1.1.0.
  - **Ortho tiles**, `PLOT-{zone}{row}{column}`, for example `PLOT-3159121`,
    which is the one `pl:grid_cell` maps onto for `PSOrthoTile` and
    `REOrthoTile`. This is still an open pull request
    ([stac-extensions/grid#20](https://github.com/stac-extensions/grid/pull/20)),
    so pin a version only once it lands. Single-digit UTM zones are zero-padded,
    so a zone 5 tile is `PLOT-0547904`.

`pl:ground_control`, `pl:ground_control_ratio`, `pl:publishing_stage` and
`pl:supported_assets` have no generic equivalent today and stay as they are.

## Item Properties Fields

The fields in the tables below can be used in these parts of STAC documents:
- [ ] Catalogs
- [ ] Collections
- [x] Item Properties (including Summaries in Collections)
- [ ] Assets (for both Collections and Items, including Item Asset Definitions in Collections)
- [ ] Links

### Planet-specific

| Field Name              | Type    | Description |
| ----------------------- | ------- | ----------- |
| pl:black_fill           | number  | The percentage of the item containing black fill in the range 0 - 100 (inclusive). |
| pl:clear_percent        | number  | Percent of clear values in dataset. Percentages must be provided in the range 0 - 100 (inclusive). |
| pl:grid_cell            | string  | The grid cell identifier of the gridded item. |
| pl:ground_control       | boolean | Positional accuracy of the item. If the item has uncertain positional accuracy, this value will be `false`. |
| pl:ground_control_ratio | number  | Ratio of individual scenes that are successfully rectified, in the range 0 - 1 (inclusive). Only applies to `SkySatCollect`. |
| pl:item_type            | string  | **REQUIRED**. Name of the item type. Allowed values: see below |
| pl:pixel_resolution     | number  | The spatial resolution, in meters. (This is meant to be deprecated in favor of [`spatial_resolution`](https://github.com/radiantearth/stac-spec/issues/1196).) |
| pl:publishing_stage     | string  | Stage of [publishing for an item](https://developers.planet.com/docs/apis/data/items-assets/#item-publishing-lifecycle). Allowed values: `preview`, `standard`, `finalized`. |
| pl:quality_category     | string  | Metric for image quality. Allowed values: `standard`, `test`. |
| pl:strip_id             | string  | The unique identifier of the image stripe that the item came from. |
| pl:supported_assets     | \[string] | The asset types that can be activated and downloaded for this item through the [Data API](https://developers.planet.com/docs/apis/data/items-assets/). These are asset *types*, not hrefs: an asset must be activated before it has a URL. Taken from the top-level `assets` member of a Data API item. Optional: it is not required for any `pl:item_type`. |

**Additional REQUIRED fields per `pl:item_type`:**

| Field Name              | PSOrthoTile | PSScene | REOrthoTile | REScene | SkySatCollect | SkySatScene | SkySatVideo | PelicanScene | TanagerScene | TanagerMethane | Landsat8L1G | M(O/Y)D09G(A/Q) | Sentinel1 | Sentinel2L1C |
| ----------------------- | ----------- | ------- | ----------- | ------- | ------------- | ----------- | ----------- | ------------ | ------------ | -------------- | ----------- | --------------- | --------- | ------------ |
| pl:black_fill           | ✓ |   | ✓ | ✓ |   |   |   |   |   |   |   | ✓ | ✓ | ✓ |
| pl:clear_percent        | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ |   |   |   |   |   |   |
| pl:grid_cell            | ✓ |   | ✓ |   |   |   |   |   |   |   |   |   |   |   |
| pl:ground_control       | ✓ | ✓ | ✓ |   |   | ✓ |   | ✓ | ✓ | ✓ |   |   |   |   |
| pl:ground_control_ratio |   |   |   |   | ✓ |   |   |   |   |   |   |   |   |   |
| pl:pixel_resolution     | ✓ | ✓ | ✓ |   | ✓ | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| pl:publishing_stage     | ✓ | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |
| pl:quality_category     | ✓ | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| pl:strip_id             | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |

#### pl:item_type

The following values exist for the Planet Labs satellites:

- PlanetScope:
  - [`PSOrthoTile`](https://developers.planet.com/docs/data/psorthotile/)
  - [`PSScene`](https://developers.planet.com/docs/data/psscene/)
  - `PSScene3Band`
  - `PSScene4Band`
- RapidEye:
  - [`REOrthoTile`](https://developers.planet.com/docs/data/reorthotile/)
  - [`REScene`](https://developers.planet.com/docs/data/rescene/)
- Pelican:
  - `PelicanScene`
- Tanager:
  - `TanagerScene`
  - `TanagerMethane`
- SkySat:
  - [`SkySatCollect`](https://developers.planet.com/docs/data/skysatcollect/)
  - [`SkySatScene`](https://developers.planet.com/docs/data/skysatscene/)
  - [`SkySatVideo`](https://developers.planet.com/docs/data/skysatvideo/)

The following item types don't come from Planet satellites, but had some support in Planet APIs:

- [`Landsat8L1G`](https://developers.planet.com/docs/data/landsat-8/)
- [`MOD09GA`, `MYD09GA`, `MOD09GQ`, `MYD09GQ`](https://developers.planet.com/apis/orders/product-bundles-reference/)
- [`Sentinel1`](https://developers.planet.com/apis/orders/product-bundles-reference/)
- [`Sentinel2L1C`](https://developers.planet.com/docs/data/sentinel2l1c/)

Of the values above, the Data API serves only `PSScene`, `REOrthoTile`, `REScene`,
`SkySatCollect`, `SkySatScene`, `SkySatVideo`, `PelicanScene`, `TanagerScene` and
`TanagerMethane`. `PSOrthoTile` and the four third-party groups are retired — the Data API
rejects them as item types — as are `PSScene3Band` and `PSScene4Band`. All of them remain
permitted in the `pl:item_type` enum so that STAC Items written while they were live still
validate.

The enum is informational: the JSON Schema applies its per-item-type requirements only when
`pl:item_type` matches one of the values above, so an unrecognised value is not rejected, it
simply has no additional requirements applied to it.

### Other Extensions and Specifications

This extension uses and requires additional fields from other specifications/extensions.

The following specifications are relevant here:
- [STAC Common Metadata](https://github.com/radiantearth/stac-spec/blob/master/item-spec/common-metadata.md)
- [STAC EO Extension](https://github.com/stac-extensions/eo) (v1.1.0 or later)
- [STAC Viewing Angles Extension](https://github.com/stac-extensions/view) (v1.0.0 or later)

| Field Name         | Type       | Description |
| ------------------ | ---------- | ----------- |
| constellation      | string     | **REQUIRED**. As defined in common metadata, but restricted to one of the constellations below. |
| platform           | string     | **REQUIRED.** Globally unique satellite identifier as defined in common metadata, but restricted to the patterns listed below. |
| instruments        | \[string\] | The instrument identifier as defined in common metadata, but restricted to those listed below. |
| datetime           | string     | **REQUIRED**. The acquisition time As defined in common metadata and STAC. |
| gsd                | number     | Ground sample distance as defined in common metadata. |
| eo:cloud_cover     | number     | Cloud cover as defined in the EO extension. |
| eo:snow_cover      | number     | Snow/ice cover as defined in the EO extension. |
| view:azimuth       | number     | Viewing azimuth angle (0 - 360) as defined in the Viewing Angles extension. |
| view:off_nadir     | number     | **REQUIRED**. The satellite's across-track, off-nadir viewing angle (0 - 90). |
| view:sun_azimuth   | number     | **REQUIRED**. Sun azimuth angle as defined in the Viewing Angles extension (0 - 360). |
| view:sun_elevation | number     | **REQUIRED**. Sun elevation angle as defined in the Viewing Angles extension (-90 - 90). |

**Additional REQUIRED fields per `pl:item_type`:**

| Field Name     | PSOrthoTile | PSScene | REOrthoTile | REScene | SkySatCollect | SkySatScene | SkySatVideo | Landsat8L1G | M(O/Y)D09G(A/Q) | Sentinel1 | Sentinel2L1C |
| -------------- | ----------- | ------- | ----------- | ------- | ------------- | ----------- | ----------- | ----------- | --------------- | --------- | ------------ |
| instruments               | ✓ | ✓ |   |   |   |   |   | ✓ | ✓ |   | ✓ |
| gsd                       | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ | ✓ | ✓ |
| eo:cloud_cover            | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ |   | ✓ |
| eo:snow_cover             |   | ✓ |   |   | ✓ | ✓ |   |   |   |   |   |
| view:azimuth              | ✓ | ✓ |   |   | ✓ | ✓ | ✓ |   |   |   |   |
| view:sun_azimuth          | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| view:sun_elevation        | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| sar:frequency_band        |   |   |   |   |   |   |   |   |   | ✓ |   |
| sar:instrument_mode       |   |   |   |   |   |   |   |   |   | ✓ |   |
| sar:observation_direction |   |   |   |   |   |   |   |   |   | ✓ |   |
| sar:polarizations         |   |   |   |   |   |   |   |   |   | ✓ |   |
| sar:product_type          |   |   |   |   |   |   |   |   |   | ✓ |   |

#### constellation

The following values exist for the Planet Labs satellites:

- PlanetScope: `planetscope`
- RapidEye: `rapideye`
- SkySat: `skysat`

For non Planet Satellites:

- Landsat8/MODIS: `usgs`
- Sentinel: `esa`

#### platform

The following patterns are allowed for the Planet Labs satellites:

- PlanetScope: `[0-9a-f]{2,}` (e.g. `0c08`, `227c`, etc.)
- RapidEye: `RapidEye-\d+` (e.g. `RapidEye-1`, `RapidEye-2`, etc.)
- SkySat: `SS(C\\d+|01|02)` (e.g. `SS01`, `SSC1`, `SSC19`, etc.)

For non Planet Satellites:

- Landsat8: `Landsat8`
- MODIS: `Terra` or `Aqua`
- Sentinel: `Sentinel\w+`

#### instruments

The following values exist for the Planet Labs satellites:

- PlanetScope: `PS2` (Dove Classic), `PS2.SD` (Dove-R), `PSB.SD` (SuperDove)
- RapidEye: n/a
- SkySat: n/a
  
For non Planet Satellites:

- Landsat8: `OLI_TIRS`
- MODIS: `MODIS`
- Sentinel1: n/a
- Sentinel2: `MSI`

Please note that the `instruments` field is always specified as an array.

#### view:off_nadir

This field is basically the `view_angle` field in the Planet API. The values are equal for SkySat and Planetscope, but for RapidEye they can also be negative (positive numbers denote east, negative numbers denote west). So the `view_angle` as defined by the Planet API maps 1:1 to `view:off_nadir`, but **for RapidEye you have to use the absolute value of `view_angle`**.

## Asset Fields

### Planet-specific

The fields in the tables below can be used in these parts of STAC documents:
- [ ] Catalogs
- [ ] Collections
- [ ] Item Properties (incl. Summaries in Collections)
- [x] Assets (for both Collections and Items, incl. Item Asset Definitions in Collections)
- [ ] Links

| Field Name     | Type   | Description |
| -------------- | ------ | ----------- |
| pl:asset_type  | string | The type of asset. |
| pl:bundle_type | string | The type of bundle the asset belongs to. |

### pl:asset_type

These asset types are specific to Planet and may lead to additional requirements in the future.

The allowed asset types can be found here per item type:

- PlanetScope:
  - [`PSOrthoTile`](https://developers.planet.com/docs/data/psorthotile/#available-asset-types)
  - [`PSScene`](https://developers.planet.com/docs/data/psscene/#available-asset-types)
- RapidEye:
  - [`REOrthoTile`](https://developers.planet.com/docs/data/reorthotile/#available-asset-types)
  - [`REScene`](https://developers.planet.com/docs/data/rescene/#available-asset-types)
- SkySat:
  - [`SkySatCollect`](https://developers.planet.com/docs/data/skysatcollect/#available-asset-types)
  - [`SkySatScene`](https://developers.planet.com/docs/data/skysatscene/#available-asset-types)
  - [`SkySatVideo`](https://developers.planet.com/docs/data/skysatvideo/#available-asset-types)
- Pelican and Tanager:
  - `PelicanScene`, `TanagerScene` and `TanagerMethane` list theirs in
    `supported_asset_types` at `https://api.planet.com/data/v1/item-types/{item_type}`
- Landsat, Sentinel, MODIS
  - These asset types aren't documented as much on the Planet side, but can be explored [here](https://developers.planet.com/apis/orders/product-bundles-reference/) or in the schema

The [JSON Schema](./schema.json) also provides a full list of all allowed values.

### Other Extensions and Specifications

Additionally, this extension uses and partially requires additional fields from other specifications/ extensions. The following specifications are relevant here:
- [STAC Common Metadata](https://github.com/radiantearth/stac-spec/blob/master/item-spec/common-metadata.md)
- [STAC Authentication Extension](https://github.com/stac-extensions/authentication) (v1.1.0 or later)
- [STAC Projection Extension](https://github.com/stac-extensions/projection) (v2.1.0 or later)
- [STAC Raster Extension](https://github.com/stac-extensions/raster) (v1.0.0 or later)

For Sentinel1
- [STAC SAR Extension](https://github.com/stac-extensions/sar) (v1.0.0 or later)

| Field Name   | Type        | Description |
| ------------ | ----------- | ----------- |
| created      | string      | **REQUIRED**. Time the item was published by Planet, i.e. the Data API's `published`, as defined in STAC Common Metadata. |
| updated      | string      | **REQUIRED**. Time of most recent data update as defined in STAC Common Metadata. |
| proj:code    | string      | The CRS code, e.g. `EPSG:32652`, as defined in the Projection extension. `proj:epsg` was removed in projection v2.0.0 and must not be used. |
| proj:shape   | \[integer\] | The number of rows and cols in the image as defined in the Projection extension. |
| raster:bands | \[[Raster Band Object](https://github.com/stac-extensions/raster#raster-band-object)] | The bands of the file with a `spatial_resolution`. |

These fields should only be provided for actual data files (e.g. COG), not for metadata (e.g. XML). Currently, the JSON Schema does not fully validate these fields.

The fields defined in the [Projection extension](https://github.com/stac-extensions/projection#fields) can either be used at the Asset-level or go into the Item Properties. To avoid ambiguities it is recommended to have them at the Asset-level, but both is allowed.

**Additional REQUIRED fields per `pl:item_type`:**

| Field Name                           | PSOrthoTile | PSScene | REOrthoTile | REScene | SkySatCollect | SkySatScene | SkySatVideo | Landsat8L1G | M(O/Y)D09G(A/Q) | Sentinel1 | Sentinel2L1C |
| ------------------------------------ | ----------- | ------- | ----------- | ------- | ------------- | ----------- | ----------- | ----------- | --------------- | --------- | ------------ |
| proj:code                            | ✓ |   | ✓ |   |   |   |   | ✓ |   | ✓ | ✓ |
| proj:shape                           | ✓ | ✓ | ✓ | ✓ |   |   |   | ✓ |   | ✓ | ✓ |
| raster:bands\[\*].spatial_resolution | ✓ | ✓ | ✓ |   | ✓ | ✓ |   | ✓ |   |   | ✓ |

*Note: These requirements are not enforced in the JSON Schema yet.*

## Providers

For the `providers` field in a STAC Collection (or in the STAC Item Properties), it is recommended to provide the following details for Planet:

- Name: `Planet Labs PBC`
- Roles: at least `producer` and `licensor`
