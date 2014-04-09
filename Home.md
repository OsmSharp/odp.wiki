OsmSharpDataProcessor is a simple tool that exposes some of OsmSharp's functionality and that acts as a tool to process OpenSteetMap-data to work better with OsmSharp.

Basic options of the OsmSharpDataProcessor are:
- Reading/writing OSM-XML (.osm).
- Reading OSM-PBF (.osm.pbf).
- Writing to SQLite DB.
- Writing to Redis DB.
- Creating and writing OsmSharp-vector format file for rendering.
- Creating and writing OsmSharp-routing format file.

## Usage

Basic example converting from OSM-PBF to OSM-XML:

`--read-pbf somefile.xml.pbf --write-xml somefile.osm`

> Create OsmSharp-vector file from an OSM-XML file and a MapCSS file. The cutoffs are zoom-level that are used to index the data. Use zoom levels in ranges that the data will be viewed.

`--read-xml somefile.osm --write-scene scene=somefile.map css=somefile.mapcss cutoffs=16,13,10`
