As already mentioned the data used here were digitized using QGIS. The data need to be "prepared" in terms of topology, cost definition for Dijkstra's algorithm etc.

First open you terminal and create the database:

`createdb routdb`

(you need to have the **CreateDB** privilige. Otherwise login as _postgres_ user and create the database giving ownership to user)

Then download shp2pgsql-gui and run it. Set the connection details (username, password and routedb as database), set "geometry" column and SRID and upload you data.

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

The previously created columns source and target have now been filled in a new table is created named _roads_vertices_pgr_  Topology has now been created in terms of start and end of each line. We need to solve the problem of intersection though. Node have to be created there too so we'll use the **pgr_nodeNetwork** tool.
So in the terminal type in the following command: 

`SELECT pgr_nodeNetwork('roads', 1, 'gid', 'geom');`

A new table _roads_noded_ is create and finally create the topology for this table:

`SELECT pgr_createTopology('roads_noded', 1, 'geom', 'id', 'source', 'target');`

pgr_nodeNedwork does not copy all the columns from the original table **roads** so the columns need to be copied: 
(_street_ column is the addresses, _district_ is the name of the area the road is located and category is the road category in terms of highway, or city roads)

`ALTER TABLE roads_noded
  ADD COLUMN street VARCHAR,
  ADD COLUMN district VARCHAR,
  ADD COLUMN category VARCHAR;`

