# Field mapping and scope

The following table maps the Planet Item Properties as defined for their individual products to the
STAC Item properties (if not stated otherwise) and lists for which `pl:item_type` they apply:

Nine of these item types are served by the [Data API](https://developers.planet.com/docs/apis/data/)
today: `PSScene`, `REOrthoTile`, `REScene`, `SkySatCollect`, `SkySatScene`, `SkySatVideo`,
`PelicanScene`, `TanagerScene` and `TanagerMethane`. The remaining eight — `PSOrthoTile`,
`Landsat8L1G`, `MOD09GA`, `MOD09GQ`, `MYD09GA`, `MYD09GQ`, `Sentinel1` and `Sentinel2L1C` — are
retired: the Data API rejects them as item types and serves no items for them. They are kept here,
and in the `pl:item_type` enum, so that STAC Items written while they were live still validate.
Their columns record the historical mapping and are not verifiable against the API.

| STAC | Planet | PSOrthoTile | PSScene | REOrthoTile | REScene | SkySatCollect | SkySatScene | SkySatVideo | PelicanScene | TanagerScene | TanagerMethane | Landsat8L1G | MOD09GA | MOD09GQ | MYD09GA | MYD09GQ | Sentinel1 | Sentinel2L1C |
| ---- | ------ | ----------- | ------- | ----------- | ------- | ------------- | ----------- | ----------- | ------------ | ------------ | -------------- | ----------- | ------- | ------- | ------- | ------- | --------- | ------------ |
| assets (top-level, different structure) | **_permissions**           | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| *pl:supported_assets*                   | **assets** (top-level)     | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| -                                       | availability               |   |   |   |   | ✓ | ✓ |   | ✓ | ✓ |   |   |   |   |   |   |   |   |
| -                                       | browse_image_id            | ✓ |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |   |
| -                                       | collection_mode            |   |   |   |   |   |   |   |   | ✓ | ✓ |   |   |   |   |   |   |   |
| geometry (top-level)                    | **geometry**               | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| id (top-level)                          | **id**                     | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| datetime                                | **acquired**               | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | anomalous_pixels           | ✓ | ✓ | ✓ | ✓ |   |   |   |              |              |                | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ |
| *pl:black_fill*                         | black_fill                 | ✓ |   | ✓ | ✓ |   |   |   |              |              |                |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | camera_id                  |   |   |   |   |   | ✓ | ✓ |              |              |                |   |   |   |   |   |   |   |
| -                                       | catalog_id                 |   |   | ✓ | ✓ |   |   |   |              |              |                |   |   |   |   |   |   |   |
| -                                       | clear_confidence_percent   | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |
| *pl:clear_percent*                      | clear_percent              | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |
| eo:cloud_cover                          | cloud_cover                | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |              |              |                | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| eo:cloud_cover                          | cloud_percent              | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| proj:shape\[1] (assets)                 | columns                    | ✓ |   | ✓ | ✓ |   |   |   |              |              |                | ✓ |   |   |   |   | ✓ | ✓ |
| -                                       | data_version               |   | ✓ |   |   |   |   |   |              |              |                |   |   |   |   |   |   |   |
| proj:code (assets)                      | epsg_code                  | ✓ |   | ✓ |   |   |   |   |              |              |                | ✓ |   |   |   |   | ✓ | ✓ |
| *pl:grid_cell*                          | grid_cell                  | ✓ |   | ✓ |   |   |   |   |              |              |                |   |   |   |   |   |   |   |
| *pl:ground_control*                     | ground_control             | ✓ | ✓ | ✓ |   |   | ✓ |   | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| *pl:ground_control_ratio*               | ground_control_ratio       |   |   |   |   | ✓ |   |   |              |              |                |   |   |   |   |   |   |   |
| gsd                                     | **gsd**                    | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | heavy_haze_percent         | ✓ | ✓ |   |   | ✓ | ✓ |   |              |              |                |   |   |   |   |   |   |   |
| instruments\[0]                         | instrument                 | ✓ | ✓ |   |   |   |   |   |              |              |                | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| *pl:item_type*, collection (top-level)  | **item_type**              | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | light_haze_percent         | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| -                                       | origin_x                   | ✓ |   | ✓ |   |   |   |   |              |              |                | ✓ |   |   |   |   |   | ✓ |
| -                                       | origin_y                   | ✓ |   | ✓ |   |   |   |   |              |              |                | ✓ |   |   |   |   |   | ✓ |
| pl:pixel_resolution (spatial_resolution) | pixel_resolution          | ✓ | ✓ | ✓ |   | ✓ | ✓ |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| -                                       | planet_only                |   |   |   |   |   |   |   | ✓ |              |                |   |   |   |   |   |   |   |
| constellation                           | **provider**               | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| created                                 | **published**              | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| *pl:publishing_stage*                   | publishing_stage           | ✓ | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| *pl:quality_category*                   | quality_category           | ✓ | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| proj:shape\[0] (assets)                 | rows                       | ✓ |   | ✓ | ✓ |   |   |   |              |              |                | ✓ |   |   |   |   | ✓ | ✓ |
| view:azimuth                            | satellite_azimuth          | ✓ | ✓ |   |   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| platform                                | **satellite_id**           | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | shadow_percent             |   | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |
| eo:snow_cover                           | snow_ice_percent           |   | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |
| *pl:strip_id*                           | strip_id                   | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   |   |   |   |   |   |   |
| view:sun_azimuth                        | **sun_azimuth**            | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| view:sun_elevation                      | **sun_elevation**          | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| updated                                 | **updated**                | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| -                                       | usable_data                | ✓ |   | ✓ | ✓ |   |   |   |              |              |                | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| view:off_nadir (absolute value)         | **view_angle**             | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |   | ✓ |
| -                                       | visible_confidence_percent | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |
| -                                       | visible_percent            | ✓ | ✓ |   |   | ✓ | ✓ |   | ✓ |              |                |   |   |   |   |   |   |   |

Notes on the source fields:

- `assets` and `_permissions` are top-level members of a Data API item, not entries under
  `properties`. `assets` lists the asset *types* the item supports; `_permissions` lists what the
  calling account may actually download, so the two differ for accounts without full access.
- `eo:cloud_cover` is a percentage in the range 0 - 100, and has two possible sources. Where
  `cloud_percent` exists it is used directly, as it is already a percentage. Otherwise
  `cloud_cover` is used, which is a ratio in the range 0 - 1 and so is multiplied by 100. The two
  agree wherever both are present, and only the RapidEye types rely on the `cloud_cover` path.
- `collection` is the `pl:item_type` value, not `catalog_id`. `catalog_id` is a separate numeric
  identifier on the RapidEye types (for example `26067441`) and is not mapped.
- `data_version` is returned only by the single-item endpoint
  (`/data/v1/item-types/{type}/items/{id}`), not by search results.
- `availability` is universal on `SkySatCollect`, `SkySatScene` and `PelicanScene`, but appears on
  only about half of `TanagerScene` items and is effectively absent from `TanagerMethane`.
