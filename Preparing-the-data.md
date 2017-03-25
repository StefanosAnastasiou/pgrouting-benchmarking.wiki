As I mentioned the data used here were digitized. The data need to be "prepared" in terms of topology, cost definition for Dijkstra's algorithm etc.

First open you terminal and create the database:

`createdb routdb`

(you need to have the **CreateDB** privilige)

Then download shp2pgsql-gui and run it. Set the connection details (username, password and routedb as databse), set "geometry" column and SRID and upload you data.

Log in to the database as user postgres:

`psql routedb -U postgres -h localhost -p 5432 -W`

and enter you password.

Load **PostGIS** and **pgRouting** extensions

`CREATE EXTENSION postgis`

`CREATE EXTENSION pgrouting`

After the extensions have been loaded exit the database and enter as user:

`psql routedb`

Topology needs to have source and target columns in the road network so alter you **roads** table:
`ALTER TABLE roasd ADD source INT4`

`ALTER TABLE roads ADD target INT4`

New columns have been added to the database and it's time to create the topology. In the terminal type:

`SELECT pgr_createTopology('roads', 1, 'geom', 'gid', 'source', 'target');`

The previously created columns source and target have now been filled in a new table is created named _roads_vertices_pgr_ 

