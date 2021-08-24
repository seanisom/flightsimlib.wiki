# DEM Tiles

Microsoft Flight Simulator streams elevation (DEM) data through Bing Maps. This data supplements the local elevation data stored in CGL to provide a higher-resolution basemap.

## flightsimlib support

I have finished code that can read these tiles and will add it to flightsimlib shortly. If you would like to decode them yourself in the meantime, continue reading.

## Tile Overview

Existence of `d` tiles in the Bing Maps Quadtree is given via `cm` tiles of type cmdtr, and additional CGL augmentation is defined by a coverage map hosted on MSFS Azure.

URL format (with the latest known generation of 9980) is given by:
```
https://kh.ssl.ak.tiles.virtualearth.net/tiles/d{quad_key}?diu=diu3d&g=9980&n=z
```
Where {quad_key} is the appropriate [Bing Maps QuadKey ID](https://docs.microsoft.com/en-us/bingmaps/articles/bing-maps-tile-system).

## Tile File Format

DEM Tiles are a simple format based on JPEG XR (Windows HD Photo) Compression. They are a stored as a single channel raster heightmap, both quantized to range of "Earth Height" values (see below), as well as delta compressed from a base (average) value;

### File Header - 17 bytes
* 0x0 - File version (uint8_t - always 4)
* 0x1 - Width (uint32_t - always 257 pixels)
* 0x5 - Height (uint32_t - always 257 pixels)
* 0x9 - Average Height Value (int32_t - see height algorithm below)
* 0xD - JXR Size (uint32_t - size of following block)

### JXR Compressed Image

Following the header at 0x11 (+17) is the compressed block. You can read using WIC, or go custom / x-platform [using jxrlib](https://github.com/4creators/jxrlib).

Using `jxrlib` you'd want to use `GUID_PKPixelFormat16bppGrayFixedPoint` when you create your `PKFormatConverter`.

### Using Heightmap data

There is a quantization table that first needs to be constructed, as the compressed values are lookups into this table for actual heights:

```
const short scaleMinIndex = -32767;
const short scaleMaxIndex = 32767;
const int scaleLength = 9;
double* scaleMeters = nullptr;

double* scale = new double[scaleLength]
{
	//	meters,	resolution, description 
	-11030.0, 10.0, // 10m per unit, "Marianas Trench"
	-280.0,   0.1,  // 10cm per unit, "lowest city"
	0.0,      0.01, // 1cm per unit, "sea level"
	5099.0,   0.2,  // 20cm per unit, "highest city"
	8872.0,         // "Mount Everest"
};

static double* CalculateScaleMeters()
{
	auto length = scaleMaxIndex - scaleMinIndex + 1;
	double* m = new double[length];
	int i = 0;
	short x0 = scaleMinIndex;
	while (i < scaleLength - 1)
	{
		double y0 = (double)scale[i];
		double r0 = (double)scale[i + 1];
		double y1 = (double)scale[i + 2];
		short x1;
		if (i + 4 >= scaleLength)
			x1 = scaleMaxIndex;
		else
		{
			double r1 = (double)scale[i + 3];
			x1 = (short)round(x0 + 2 * (y1 - y0) / (r0 + r1));
		}
		int dx = x1 - x0;
		double dy = y1 - y0;
		double dr = 2 * (dy / dx - r0) / dx;
		for (short x = x0; x < x1; x++)
		{
			m[x - scaleMinIndex] = (double)((x - x0) * (r0 + dr * (x - x0) / 2.0) + y0);
		}
		i += 2;
		x0 = x1;
	}
	m[length - 1] = scale[scaleLength - 1];
	return m;
}

scaleMeters = CalculateScaleMeters();

```

Then you do a signed 16 bit addition of the average height with the value, and then subtract the minimum lookup index to get the table lookup value.

Where `dx`, `dy` are your width and height indices respectively, and `data` is your decompressed jxr:

```
// the first cast is necessary as data is a uint8_t []
const auto value = (int16_t)(data + 2 * (dx * width + dy));
// This middle cast is in the code but doesn't seem necessary
const auto lookup = (int16_t)value + (int16_t)avg_height;
// This decoded lookup value is normalized then the index into the height array
const auto height = scaleMeters[lookup - scaleMinIndex];
```

Basically the jxr value is added to the average, normalized, then looked up in the table. The decoded `height` is raw elevation above the WGS ellipsoid height (so does not need to be undulated), just plug straight in with lat and lon to the WGS84 equations to get a WGS84 position.

### Unary corrections

There is a facility in the code to provide unary correction for error every 16 columns / rows in the code, however this has not been seen as being used / necessary. This will be updated as our understanding evolves.
