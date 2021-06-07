# MSFS Vector Data

Vector data is now able to be fully read from MSFS!

The `cgldec` tool can help with decompressing and extracting from CGL and converting to geojson.

## Using CGLDEC to extract vector data

A picture is worth a thousand words: See the example tile here:
[vec032010110132.geojson](https://gist.github.com/seanisom/1c7f10e55d50bc0f05efe2f14ad11407)

Geojson is a great format for geodata, as while inefficient for storage of large databases, it is very simple to inspect as text/json, query, and read and write. Mapbox supports this natively and GitHub can even use this integration to display it graphically.

To replicate this:
1. [Download CGLDEC on fsdeveloper.com here](https://www.fsdeveloper.com/forum/threads/bgldec-a-resample-bgl-and-cgl-decompressor.433789/)
2. Run `cgldec` as such (replacing the path to your fs-base-cgl package in MSFS and a suitable output folder): 
3. `cgldec extract -f "C:\FS\MSFS\Official\Steam\fs-base-cgl" -q 032010110132 -o "C:\CGL"`
4. [Navigate to Mapbox's geojson.io](https://geojson.io/) and `Open` the file you just saved
5. Play with the map, annotate, edit, inspect in the table, etc - learn your way around the geojson schema
6. Make sure you are logged in via GitHub (top right), then `Save` (as Gist). You now have your very own map!

Note: All vecXXX.cgl content is derived from OpenStreetMap, so it is all under an open data license: ODBL. This restricts how you publish transformations and modifications of this data. I am not a lawyer and if you have any concerns about this you may want to consult one. I will reproduce the license notice for the database from MSFS here:

`This database may contain data licensed under the Open Database License version 1.0, available at https://www.opendatacommons.org/licenses/odbl/1.0/`

## Geojson Format

### General

CGL stores types as offsets into static arrays, meaning all types within a class of data (Roads, for example) are identical in data structure, but which array element they are stored under determines the "type" of the data.

In the `geojson` output, this is written as the `"properties.msfsClass"` tag in each feature. The naming scheme I developed based off of the OpenStreetMap types for each item - none of this is present in the CGL or in the SDK.

Each data item in CGL vectors maps cleanly to a geojson `Feature`.  [You can learn more about the geojson format on Wikipedia](https://en.wikipedia.org/wiki/GeoJSON). Each `Feature` has an associated `geometry` which contains the raw point data, which has a `type`, for example: `LineString`. The `type` for each vector class is given below. 

Raw point data is stored as a quantized `uint16_t` representing the interval `[0, 1]` times the extent of the tile bounds. The geojson data converts this back to `double` however depending on the LOD this can represent significant error from the original lat, long coordinates. Due to this compression, the double values in the geojson can be described as very precise, but not very accurate compared to the input OSM data. Also note the geojson stores in the `x,y` axis format mathematically, so these values are actually `long,lat`.

Every MSFS type here maps to a set of 1-n OpenStreetMap tags defining the type. There are certainly more tags (and maybe even other variations) that can be present on instances of each type in OSM, but the goal here is to represent the minimum viable set for each type. Note that in many cases, more recent (< 1 year) edits to OpenStreetMap have not been picked up by MSFS, and if tags don't match exactly, the data is likely excluded or sent to the default bucket.

### Types

### Roads:
`LineString` - 31 types

| Index | msfsClass                 | Tags                                           | Notes                                                  |
|-------|---------------------------|------------------------------------------------|--------------------------------------------------------|
| 0     | `road_motorway_rhd`       | `highway=motorway`,  `driving_side=right`      | Default width (everything below): `12.5`m              |
| 1     | `road_motorway_lhd`       | `highway=motorway`,  `driving_side=left`       | All: highway with no `driving_side` default to `right` |
| 2     | `road_motorway_link_rhd`  | `highway=motorway_link`, `driving_side=right`  |                                                        |
| 3     | `road_motorway_link_lhd`  | `highway=motorway_link`, `driving_side=left`   |                                                        |
| 4     | `road_trunk_rhd`          | `highway=trunk`, `driving_side=right`          |                                                        |
| 5     | `road_trunk_lhd`          | `highway=trunk`, `driving_side=left`           |                                                        |
| 6     | `road_trunk_link_rhd`     | `highway=trunk_link`, `driving_side=right`     |                                                        |
| 7     | `road_trunk_link_lhd`     | `highway=trunk_link`, `driving_side=left`      |                                                        |
| 8     | `road_primary_rhd`        | `highway=primary`, `driving_side=right`        |                                                        |
| 9     | `road_primary_lhd`        | `highway=primary`, `driving_side=left`         |                                                        |
| 10    | `road_primary_link_rhd`   | `highway=primary_link`, `driving_side=right`   |                                                        |
| 11    | `road_primary_link_lhd`   | `highway=primary_link`, `driving_side=left`    |                                                        |
| 12    | `road_secondary_rhd`      | `highway=secondary`, `driving_side=right`      | Default width (everything below): `10.0`m              |
| 13    | `road_secondary_lhd`      | `highway=secondary`, `driving_side=left`       | Other power plant types exist in OSM, only nuclear seen|
| 14    | `road_secondary_link_rhd` | `highway=secondary_link`, `driving_side=right` |                                                        |
| 15    | `road_secondary_link_lhd` | `highway=secondary_link`, `driving_side=left`  |                                                        |
| 16    | `road_tertiary_rhd`       | `highway=tertiary`, `driving_side=right`       |                                                        |
| 17    | `road_tertiary_lhd`       | `highway=tertiary`, `driving_side=left`        |                                                        |
| 18    | `road_tertiary_link_rhd`  | `highway=tertiary_link`, `driving_side=right`  |                                                        |
| 19    | `road_tertiary_link_lhd`  | `highway=tertiary_link`, `driving_side=left`   |                                                        |
| 20    | `road_residential_rhd`    | `highway=residential`, `driving_side=right`    |                                                        |
| 21    | `road_residential_lhd`    | `highway=residential`, `driving_side=left`     |                                                        |
| 22    | `road_service_rhd`        | `highway=service`, `driving_side=right`        |                                                        |
| 23    | `road_service_lhd`        | `highway=service`, `driving_side=left`         |                                                        |
| 24    | `road_living_street_rhd`  | `highway=living_street`, `driving_side=right`  |                                                        |
| 25    | `road_living_street_lhd`  | `highway=living_street`, `driving_side=left`   |                                                        |
| 26    | `road_unclassified_rhd`   | `highway=unclassified`, `driving_side=right`   |                                                        |
| 27    | `road_unclassified_lhd`,  | `highway=unclassified`, `driving_side=left`    |                                                        |
| 28    | `road_track_rhd`          | `highway=track`, `driving_side=right`          | Default width: `7.5`m                                  |
| 29    | `road_track_lhd`          | `highway=track`, `driving_side=left`           |                                                        |
| 30    | `road_footway`            | `highway=footway`                              | Default width: `3.0`m; `driving_side` is ignored       |

### Land:
`Polygon` - 28 types

| Index | msfsClass               | Tags                                  | Notes                                             |
|-------|-------------------------|---------------------------------------|---------------------------------------------------|
| 0     | `land_vineyard`         | `landuse=vineyard`                    |                                                   |
| 1     | `land_cemetery`         | `landuse=cemetery`                    |                                                   |
| 2     | `land_plant_nursery`    | `landuse=plant_nursery`               |                                                   |
| 3     | `land_orchard`          | `landuse=orchard`                     |                                                   |
| 4     | `land_grass`            | `landuse=grass`                       |                                                   |
| 5     | `land_garden`           | `leisure=garden`                      |                                                   |
| 6     | `land_park`             | `leisure=park`                        |                                                   |
| 7     | `land_residential`      | `landuse=residential`                 |                                                   |
| 8     | `land_camp_pitch`       | `tourism=camp_pitch`                  |                                                   |
| 9     | `land_caravan_site`     | `tourism=caravan_site`                |                                                   |
| 10    | `land_parking`          | `amenity=parking`                     | Parking spots are generated (how?)                |
| 11    | `land_beach`            | `natural=beach`                       |                                                   |
| 12    | `land_glacier`          | `natural=glacier`                     |                                                   |
| 13    | `land_aerodrome`        | `aeroway=aerodrom`                    | Unknown how this interacts with BGL airport polys |
| 14    | `land_14`               | Unknown                               | Index unused in default CGL files                 |
| 15    | `land_15`               | Unknown                               | Index unused in default CGL files                 |
| 16    | `land_industrial`       | `landuse=industrial`                  |                                                   |
| 17    | `land_pitch`            | `leisure=pitch`                       |                                                   |
| 18    | `land_solar_plant`      | `plant:source=solar`, `power=plant`   |                                                   |
| 19    | `land_nuclear_plant`    | `plant:source=nuclear`, `power=plant` |                                                   |
| 20    | `land_wetland`          | `natural=wetland`                     |                                                   |
| 21    | `land_pedestrian`       | `area=yes`, `highway=pedestrian`      | See OSM docs, there are other tags for this too   |
| 22    | `land_square`           | `place=square`                        |                                                   |
| 23    | `land_religious`        | `landuse=religious`                   |                                                   |
| 24    | `land_place_of_worship` | `amenity=place_of_worship`            |                                                   |
| 25    | `land_sand`             | `natural=sand`                        |                                                   |
| 26    | `land_reef`             | `natural=reef`                        |                                                   |
| 27    | `land_farmland`         | `landuse=farmland`                    |                                                   |

### Rivers:
Rivers are represented as `LineString`, do not have a type, and are not stored in buckets, they are all rendered the same.

Note that any `water_riverbank` poly takes precedence over any river. Rivers are only used as a backup, mostly for smaller water systems that are rendered linearly on the map or for de-cluttering riverbank polys at lower LOD.

### Water:
`MultiPolygon` - 7 types

Note: Water is not stored by bucket, it has a type attribute for each `MultiPolygon` (collection of polygons, may or may not intersect / have holes). See file format notes.

Also note the child property `msfsHeights` array is as of version 19 stored separately in `vecnxxx.cgl` files. The format of these tiles is simply an array of floats - one per multipolygon, and many water types have this set to NaN - which is represented as `-750.0f`m in the sim. In the tile debug this is represented as `Missing`, and valid values are in the range of `(-750.0f, 10000.0f)`m. These were likely split out into separate tiles due to licensing - as MS DEM is not under ODBL. `cgldec` does not read this data from `vecn` tiles and combine it into geojson due to the incompatible licenses, however I am exploring other solutions to this that may be suitable if not redistributed.

| Index | msfsClass          | Tags                                | Notes                                                    |
|-------|--------------------|-------------------------------------|----------------------------------------------------------|
| 0     | water_riverbank    | `waterway=riverbank`                | Higher priority than river line strings                  |
| 1     | water_wastewater   | `natural=water`, `water=wastewater` | Unclear how rendered                                     |
| 2     | water_unclassified | `natural=water`                     | Default water mapping                                    |
| 3     | water_pond         | `natural=water`,`water=pond`        |                                                          |
| 4     | water_reservoir    | `landuse=reservoir`                 | Also: `natural=water`, `water=reservoir`                 |
| 5     | water_coastline    | `natural=coastline`                 | Unclear how used, overlays other water types             |
| 6     | water_other        | None                                | Unused in default CGL but is a catch-all for other types |

### Points:
`MultiPoint` - 20 types

| Index | msfsClass                       | Tags                                                                                                          | Notes                                          |
|-------|---------------------------------|---------------------------------------------------------------------------------------------------------------|------------------------------------------------|
| 0     | `point_tree_broadleaved`        | `natural=tree`, `leaf_type=broadleaved`                                                                       |                                                |
| 1     | `point_tree_needleleaved`       | `natural=tree`, `leaf_type=needleleaved`                                                                      |                                                |
| 2     | `point_tree_palm`               | `natural=tree`, `leaf_type=palm`                                                                              |                                                |
| 3     | `point_tree_leafless`           | `natural=tree`, `leaf_type=leafless`                                                                          |                                                |
| 4     | `point_tree`                    | `natural=tree`                                                                                                | Default tree mapping                           |
| 5     | `point_wind_turbine_horizontal` | `power=generator`, `generator:method=wind_turbine`, `generator:source=wind`, `generator:type=horizontal_axis` | Default wind_turbine                           |
| 6     | `point_wind_turbine_vertical`   | `power=generator`, `generator:method=wind_turbine`, `generator:source=wind`, `generator:type=vertical_axis`   |                                                |
| 7     | `point_windmill`                | `man_made=windmill`                                                                                           | Default windmill                               |
| 8     | `point_windmill_vaneless`       | `man_made=windmill`, `windmill:vanes=no`                                                                      |                                                |
| 9     | `point_storage_tank`            | `man_made=storage_tank`                                                                                       |                                                |
| 10    | `point_tower`                   | `man_made=tower`                                                                                              | Default tower                                  |
| 11    | `point_water_tower`             | `man_made=water_tower`                                                                                        |                                                |
| 12    | `point_mast`                    | `man_made=mast`                                                                                               |                                                |
| 13    | `point_mast_communication`      | `man_made=mast`, `tower:type=communication`                                                                   | Unclear how the communication varieties differ |
| 14    | `point_tower_communication`     | `man_made=tower`, `tower:type=communication`                                                                  |                                                |
| 15    | `point_chimney_communication`   | `man_made=chimney`, `tower:type=communication`                                                                |                                                |
| 16    | `point_tower_cooling`           | `man_made=tower`, `tower:type=cooling`                                                                        |                                                |
| 17    | `point_tower_radar`             | `man_made=tower`, `tower:type=radar`                                                                          |                                                |
| 18    | `point_weather_station`         | `man_made=monitoring_station`, `monitoring:weather=yes`                                                       |                                                |
| 19    | `point_silo`                    | `man_made=silo`                                                                                               |                                                |

### Rails:
`LineString` - 9 types

| Index | msfsClass           | Tags                   | Notes                                                   |
|-------|---------------------|------------------------|---------------------------------------------------------|
| 0     | `rail_heavy`        | `railway=rail`         | Other types of `railway` seem to map to this by default |
| 1     | `rail_disused`      | `railway=disused`      |                                                         |
| 2     | `rail_tram`         | `railway=tram`         |                                                         |
| 3     | `rail_subway`       | `railway=subway`       | Excluded from sim data when `tunnel=yes`                |
| 4     | `rail_narrow_gauge` | `railway=narrow_gauge` |                                                         |
| 5     | `rail_light`        | `railway=light_rail`   |                                                         |
| 6     | `rail_preserved`    | `railway=preserved`    |                                                         |
| 7     | `rail_monorail`     | `railway=monorail`     |                                                         |
| 8     | `rail_funicular`    | `railway=funicular`    |                                                         |

### Power Lines:
`LineString` - 2 types

| Index | msfsClass           | Tags                   | Notes                                                   |
|-------|---------------------|------------------------|---------------------------------------------------------|
| 0     | `power_tower`       | `power=tower`          | Equivalent of FSX power lines (large, high-tension)     |
| 1     | `power_pole`        | `power=pole`           | Smaller lines                                           |

## Metadata

In geojson, each `Feature` has a `properties` field that serves as an unstructured, nested key-value store for application specific metadata to be stored with the `geometry`. In CGL vectors there are additional metadata present for most classes, written as `properties.msfs*` tags for each feature. 

| Property           | Classes                    | Type            | Notes                                                                              |
|--------------------|----------------------------|-----------------|------------------------------------------------------------------------------------|
| `msfsClass`        | All                        | `String`(enum)  | [Defined Above](#types)                                                            |
| `msfsIndex`        | All                        | `Integer`       | Index of data in the CGL - for debugging                                           |
| `msfsWidth`        | `Roads`, `Rivers`, `Rails` | `Number`(float) | Width (meters) of the feature. See above notes for defaults.                       |
| `msfsId`           | `Roads`, `Rails`, `Power`  | `Integer`       | Numeric ID for logical multiple `LineString` to provide continuity (traffic, etc)  |
| `msfsRoadFlags`    | `Roads`                    | `Integer`       | Unknown `uint8_t` bit field for roads, maybe crossings. Help wanted!               |
| `msfsLanes`        | `Roads`                    | `Integer`       | Number of traffic lanes, default (0) gives 1                                       |
| `msfsLevel`        | `Roads`, `Rails`           | `Integer`       | Level of bridge, default `-1` if no bridge, else `0-n` ground up (OSM:`layer=`)    |
| `msfsHeights`      | `Water`                    | `Array`(float)  | Water feature height above WGS84 geoid. Many don't have this, default: `-750.0`m   |
| `msfsRailCrossing` | `Rails`                    | `String`(enum)  | If intersects, crossing type: `none`, `culvert`, or `bridge`                       |
| `stroke`           | All                        | `String`        | Semi-standardized Mapbox tags; outline color (hex) for debugging, not in CGL       |
| `stroke-width`     | All                        | `Number`        | Outline width (pixels) for debugging, not in CGL                                   |
| `stroke-opacity`   | All                        | `Number`        | Outline transparency to underlying base map (percent) for debugging, not in CGL    |
| `fill`             | `Land`, `Water`            | `String`        | Polygon fill area color (hex) for debugging, not in CGL                            |
| `fill-opacity`     | `Land`, `Water`            | `Number`        | Polygon fill area transparency (percent) for debugging, not in CGL                 |

## Binary Format

### CGL General

Vector tiled CGL files (vecXXX.cgl) follow the base CGL format, so before you can get to decoding the actual vector tile, you must first parse the CGL header, decompress the section pointers, find the block for the given quadkey, and then decompress it. All CGL file compression is 7-Zip LZMA, which comes with an API for many languages.

I don't have the CGL file itself documented yet. In the meantime, you can reference the [muumimorko/MSFS2020_CGLTools](https://github.com/muumimorko/MSFS2020_CGLTools/blob/main/cgl_decompress.py) python code, as well as [Appendix C in the blackshark.ai patent](https://patents.google.com/patent/US10636209B1/en). Note - CGL itself is not part of the patent claims, it is just the container format.

Do make note of the content version field (`uint16_t`) in the header at offset `+18` from the file base - you will need this when reading the tile as the format depends on the version.

### Vector Tile 

[Full code to parse a Binary Vector Tile is given here.](https://github.com/seanisom/flightsimlib/blob/master/src/VectorTile.cpp#L605)

Here are the basics, but for a full description, reference the code.

#### Packed Bitmask

Most sections start with a Packed Bitmask, indicating what types are present for the section. This bitmask can be either an 8, 16, or 32 bit unsigned integer depending on the type (only the precision necessary are used - for example, there are 31 Road types, so `uint32_t` is necessary, but only 2 Power types, which can fit in a `uint8_t`. This is the `unpack_bitmask` member template in the code.

As an example, if the first four bytes of the file are `0x80000005`, that would indicate there are roads of types `road_motorway_rhd`, `road_motorway_link_rhd`, and `road_footway` only present in the list. If the bytes are 0, there is no data and the section is skipped.

There are no headers in the file, it is critical all sections are parsed in order, and that the correct number of bytes are read for each bitmask or count in order to preserve the parsing structure for further sections.

If the bitmask contains data, an array is then built to store the `features` for section. For each bit present in a bitmask, an offset (`uint16_t`) is read from the stream for the type. This is because each feature does not store a type, the types is implicit from the subsection of the features array governed by these initial offsets. An additional offset at the end is the total length of the features array. For example, for the first bytes of a file:

`0x80000005` `0x00` `0x10` `0x12` `0x23`

The file has three types of Roads, 0x23 total features, with 0x10 off those motorways, 0x2 of those motorway_links, and 0x11 footways.

Once the bitmask and offsets are read, a feature array is allocated, and statically sized array index for each type is allocated pointing to the start and end array elements for each type (which are set equal for types that aren't present).

#### Counts

Not all sections are indexed by type, some start directly with the features. For these, a single `uint16_t` is given for the feature size. Similarly to the bitmask, if this is 0 the 2 bytes are consumed and then parsing moves on to the next section

#### Parsing Order

The file structure is as follows:
`uint32_t` - Roads bitmask
`uint32_t` - Land bitmask
`uint16_t` - Water feature count (no bitmask)
`uint16_t` - River feature count (no bitmask)
`uint32_t` - Points bitmask
`uint16_t` - Rails bitmask
`uint8_t`  - Power bitmask
`uint16_t` - Unknown1 bitmask
`uint8_t`  - Unknown2 bitmask

#### Features
Features are all a different format for each type. See the source code for the details of each in the absence of documentation.

#### Vertices
All sections ultimately contain vertex data after any features or any other supplemental metadata. This is a single vertex buffer per section, all with the same format.

First there is a `uint16_t` count of vertices to follow. This should be nonzero.

Each vertex is 32 bits - a `uint16_t` for x (longitude), and a `uint16_t` for y (latitude). The `uint16_t` value is quantized from (0.0f-1.0f), however with a dynamic range of 65535 (1 smaller than the maximum range for a uint16_t) - this is because this range can also be used to represent signed values, which are normalized on both sides of 0 to (-32767.5, 32767.5) - mapped linearly to (-1.0, 1.0).

To translate a quantized `uint16_t` vertex to lat / lon, use the following formula given in the [IVectorTile::VertexToLatLon function](https://github.com/seanisom/flightsimlib/blob/master/src/VectorTile.cpp#L206):

```
void VectorTile::VertexToLatLon(geo::LatLon& ll, const VectorVertex& vertex) const
{
	ll.Lon = m_bounds.tl_lon + m_bounds.delta_lon * static_cast<double>(vertex.Start) * 0.00001525902189669642175936522469;
	ll.Lat = m_bounds.tl_lat + m_bounds.delta_lat * static_cast<double>(vertex.End) * 0.00001525902189669642175936522469;
}
```

The more generalized form to unpack signed values (for example, from building tiles) is:
```
void Q16ToFloat(float* dest, const uint16_t* quantized)
{
	dest[0] = (static_cast<float>(quantized[0]) - 32767.5f) * 0.000030518044f;
	dest[1] = (static_cast<float>(quantized[1]) - 32767.5f) * 0.000030518044f;
}

To use these with unsigned values as in Vector tiles, you would need to add 1.0f then multiply by 0.5f (or more efficiently, just use the premultiplied version in `VertexToLatLon`)
```