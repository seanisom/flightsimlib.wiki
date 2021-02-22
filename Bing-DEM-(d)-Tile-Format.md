# Bing DEM (d) Tile Format

Microsoft Flight Simulator streams elevation (DEM) data through Bing Maps. This data supplements the local elevation data stored in CGL to provide a higher-resolution basemap.

## Tile Overview

Existence of `d` tiles in the Bing Maps Quadtree is given via `cm` tiles of type cmdtr, and additional CGL augmentation is defined by a coverage map hosted on MSFS Azure.

URL format (with the latest known generation of 9980) is given by:
```
https://kh.ssl.ak.tiles.virtualearth.net/tiles/d{quad_key}?diu=diu3d&g=9980&n=z
```
Where {quad_key} is the appropriate [Bing Maps QuadKey ID](https://docs.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system).

## Tile File Format

DEM Tiles are a simple format based on JPEG XR (Windows HD Photo) Compression. They are a stored as a single channel raster heightmap, both quantized to range of "Earth Height" values (see below), as well as delta compressed from a base (average) value;

### File Header - 13 bytes
* 0x0 - File version (uint8_t - always 4)
* 0x1 - Width (uint32_t - always 257 pixels)
* 0x5 - Height (uint32_t - always 257 pixels)
* 0x9 - JXR Size (uint32_t - size of following block)

### JXR Compressed Image

Following the header is the compressed block. You can read using WIC, or go custom / x-platform [using jxrlib](https://github.com/4creators/jxrlib).

Using `jxrlib` you'd want to use `GUID_PKPixelFormat16bppGrayFixedPoint` when you create your `PKFormatConverter`.

### Using Heightmap data

There is a quantization table that first needs to be constructed, as the compressed values are lookups into this table for actual heights.

Then you do a signed 16 bit addition of the average height with the value, and then subtract the minimum lookup index to get the table lookup value.

Where `dx`, `dy` are your width and height indices respectively, and `data` is your decompressed jxr:

```
const auto value = *(int16_t*)(data + 2 * (dx * width + dy));
const auto lookup = (int16_t)temp_data + (int16_t)avg_height;
const auto height = scaleMeters[val - lookup];
```

The decoded `height` is raw elevation above the WGS ellipsoid height (so does not need to be undulated), just plug straight in with lat and lon to the WGS84 equations to get a WGS84 position

### Unary corrections

There is a facility in the code to provide unary correction for error every 16 columns / rows in the code, however this has not been seen as being used / necessary. This will be updated as our understanding evolves.
