# Using flightsimlib

flightsimlib is designed with simple Modern C++ constructs and is designed to be incredibly easy to use.

## Decompressing BGL Data

It is very easy to use the included.

See the `examples/decompression` example for a working sample of basic usage.

## Building flightsimlib

Although not strictly necessary, you can easily build flightsimlib from source under Visual Studio 2019.
Simply use the enclosed .sln to build or execute headless as a MSBuild task. The library builds in both x86 and x64 configs (and you most likely should just use the x64 build).

### A note on PTC

The `resample tool` from FSX (and its successors) heavily uses PTC (Progressive Transform Codec) compressed data. This is a proprietary image codec developer by Microsoft in the late 1990s that saw use in applications such as FSX, the Xbox 360 SDK, the Windows Journal app, and others. 

A high-level overview of this algorithm [can be found from Microsoft here](https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/PTC.pdf).

## Roadmap

The roadmap is currently in the main `readme.md`. 

I intend to port more of my features into flightsimlib, and also intend to make it truly cross-platform via CMake.

### A note on next steps

This is a living document, and I will add more as I expand the library functionality.

If you need help or have anything to contribute, feel free to open an issue or pull request.