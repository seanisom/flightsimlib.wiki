# MSFS Vector Data - CGL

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

Note: All vecXXX.cgl content is derived from OpenStreetMap, so it is all under an open data license: ODBL. This restricts how you publish transformations and modifications of this data. I am not a lawyer and if you have any concerns about this you may want to consult one. I will reproduce the license notice for the database from MSFS Here:

```
This database may contain data licensed under the Open Database License version 1.0, available at https://www.opendatacommons.org/licenses/odbl/1.0/
```

## Vector Classes

* Roads (31 types) - line strings
* Land Features (28 types) - polygons
* Rivers (1 type) - line strings
* Water (7 types) - multi-polygons 
* Points (20 types) - points
* Railways (9 types) - line strings
* Power Lines (2 types) - line strings

## Vector Data Types

CGL stores data as array buckets, meaning all classes of data (Roads, for example) are identical in data structure, but which array element / bucket they are stored under determines the "type" of the data.

In the `geojson` output, this is written as the `"properties.msfsClass"` tag in each future. The naming scheme I developed based off of the OpenStreetMap types for each item - none of this is present in the CGL or in the SDK.

Note that every entry here maps mostly directly to a set of 1-n OpenStreetMap tags defining the type. I will update with a table of those tags shortly. Note that in many cases, more recent (< 1 year) edits to OpenStreetMap have not been picked up by MSFS.

Here are the data types for each class - 0 indexed:

### Roads:
```
"road_motorway_rhd" // 0
"road_motorway_lhd",
"road_motorway_link_rhd",
"road_motorway_link_lhd",
"road_trunk_rhd",
"road_trunk_lhd",
"road_trunk_link_rhd",
"road_trunk_link_lhd",
"road_primary_rhd",
"road_primary_lhd",
"road_primary_link_rhd",
"road_primary_link_lhd",
"road_secondary_rhd",
"road_secondary_lhd",
"road_secondary_link_rhd",
"road_secondary_link_lhd",
"road_tertiary_rhd",
"road_tertiary_lhd",
"road_tertiary_link_rhd",
"road_tertiary_link_lhd",
"road_residential_rhd",
"road_residential_lhd",
"road_service_rhd",
"road_service_lhd",
"road_living_street_rhd",
"road_living_street_lhd",
"road_unclassified_rhd",
"road_unclassified_lhd",
"road_track_rhd",
"road_track_lhd",
"road_footway" // 30
```

### Land:
```
"land_vineyard", // 0
"land_cemetery",
"land_plant_nursery",
"land_orchard",
"land_grass",
"land_garden",
"land_park",
"land_residential",
"land_camp_pitch",
"land_caravan_site",
"land_parking",
"land_beach",
"land_glacier",
"land_aerodrome",
"land_14",
"land_15",
"land_industrial",
"land_pitch",
"land_solar_plant",
"land_nuclear_plant",
"land_wetland",
"land_pedestrian",
"land_square",
"land_religious",
"land_place_of_worship",
"land_sand",
"land_reef",
"land_farmland" // 27
```

### Water:
```
"water_riverbank", // 0
"water_wastewater",
"water_unclassified",
"water_pond",
"water_reservoir",
"water_coastline",
"water_other" //6
```

### Points:
```
"point_tree_broadleaved", // 0
"point_tree_needleleaved",
"point_tree_palm",
"point_tree_leafless",
"point_tree",
"point_wind_turbine_horizontal",
"point_wind_turbine_vertical",
"point_windmill",
"point_windmill_vaneless",
"point_storage_tank",
"point_tower",
"point_water_tower",
"point_mast",
"point_mast_communication",
"point_tower_communication",
"point_chimney_communication",
"point_tower_cooling",
"point_tower_radar",
"point_weather_station",
"point_silo" // 19
```

### Rails:
```
"rail_heavy", // 0
"rail_disused",
"rail_tram",
"rail_subway",
"rail_narrow_gauge",
"rail_light",
"rail_preserved",
"rail_monorail",
"rail_funicular" // 8
```

### Power Lines:
```
"power_tower", // 0
"power_pole" // 1
```

## Attributes

There are additional attributes (written as `properties.msfs*`) tags for each feature, that depend on the class. These will soon be documented.

TBD

## File Format

TBD