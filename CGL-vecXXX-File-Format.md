# MSFS Vector Data - CGL

Vector data is now able to be fully read from MSFS!

The `cgldec` tool can help with decompressing and extracting from CGL and converting to geojson.

## Vector Classes

* Roads (31 types) - line strings
* Land Features (28 types) - polygons
* Rivers (1 type) - line strings
* Water (7 types) - multi-polygons 
* Points (20 types) - points
* Railways (9 types) - line strings
* Power Lines (2 types) - line strings

## Vector Data Types

Here are the data types for each class - 0 indexed:

```
	const std::vector<std::string> Roads
	{
		"road_motorway_rhd",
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
		"road_footway"
	};
	const std::vector<std::string> Land = 
	{
		"land_vineyard",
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
		"land_farmland"
	};
	const std::vector<std::string> Water = 
	{
		"water_riverbank",
		"water_wastewater",
		"water_unclassified",
		"water_pond",
		"water_reservoir",
		"water_coastline",
		"water_other"
	};
	const std::vector<std::string> Points =
	{
		"point_tree_broadleaved",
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
		"point_silo"
	};
	std::vector<std::string> Rails = 
	{
		"rail_heavy",
		"rail_disused",
		"rail_tram",
		"rail_subway",
		"rail_narrow_gauge",
		"rail_light",
		"rail_preserved",
		"rail_monorail",
		"rail_funicular"
	};
	std::vector<std::string> RailCrossing = 
	{
		"none",
		"culvert",
		"bridge"
	};
	std::vector<std::string> Power = 
	{
		"power_tower",
		"power_pole"
	};
```

## Attributes

TBD

## File Format

TBD