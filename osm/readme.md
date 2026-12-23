# Do this to ingest data

`wget -O osm/everything.osm --post-file=osm/everything.overpassql https://overpass-api.de/api/interpreter`

`osm2pgsql --slim --hstore-all --multi-geometry --prefix osm -d toronto osm/everything.osm`

