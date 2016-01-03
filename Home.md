ODP is a simple tool that exposes some of OsmSharp's functionality to act as a CLI tool to process OpenSteetMap-data.

Basic supported features are:

- Reading/writing OSM-XML (.osm).
- Reading/writing OSM-PBF (.osm.pbf).
- Merging multiple sources.
- Creating and writing OsmSharp-routing format file.
- Creating routable shapefiles based on OSM-data.

## Usage by example

Basic example converting from OSM-PBF to OSM-XML:

`odp --read-pbf somefile.xml.pbf --write-xml somefile.osm`

Merge two files together:

`odp --read-pbf somefile1.osm.pbf --read-xml somefile2.osm --merge --write-pbf somefilemerged.osm.pbf`

Create OsmSharp-routing file from an OSM-XML file, in this case for cars only:

`odp --read-pbf someregion.osm.pbf --create-routerdb vehicles=car --contract car --write-routerdb someregion.c.cf.routing`

## Download

Download the latest release from the release page in this repo or download the daily build [here](http://osmsharp.com/sites/default/files/downloads/OsmSharpDataProcessor_v1.x_daily.zip).