As already mentioned the data used here were digitized using QGIS. The data need to be "prepared" in terms of topology, cost definition for Dijkstra's algorithm etc.

First open you terminal and create the database:

`createdb routdb`

(you need to have the **CreateDB** privilige. Otherwise login as _postgres_ user and create the database giving ownership to user)

Then download shp2pgsql-gui and run it. Set the connection details (username, password and routedb as database), set "geometry" column and SRID and upload you data.

Log in to the database as user postgres:

`psql routedb -U postgres -h localhost -p 5432 -W`

and enter you password.

Load **PostGIS** and **pgRouting** extensions

`CREATE EXTENSION postgis;`

`CREATE EXTENSION pgrouting;`

After the extensions have been loaded exit the database and enter as _user_:

`psql routedb`

Topology needs to have source and target columns in the road network so alter you **roads** table:
`ALTER TABLE roads ADD source INT4;`

`ALTER TABLE roads ADD target INT4;`

New columns have been added to the database and it's time to create the topology. In the terminal type:

`SELECT pgr_createTopology('roads', 1, 'geom', 'gid', 'source', 'target');`

The previously created columns source and target have now been filled in a new table is created named _roads_vertices_pgr_  Topology has now been created in terms of start and end of each line. We need to solve the problem of intersection though. Nodes have to be created there too so we'll use the **pgr_nodeNetwork** tool.
So in the terminal type in the following command: 

`SELECT pgr_nodeNetwork('roads', 1, 'gid', 'geom');`

A new table _roads_noded_ is create and finally create the topology for this table:

`SELECT pgr_createTopology('roads_noded', 1, 'geom', 'id', 'source', 'target');`

pgr_nodeNedwork does not copy all the columns from the original table **roads** so the columns need to be copied: 
(_street_ column is the addresses, _district_ is the name of the area the road is located and category is the road category in terms of highway, or city roads - 4 for non accessible roads, 3 for small roads, 2 for city roads, 1 for major roads and 0 for highways)

`ALTER TABLE roads_noded
  ADD COLUMN street VARCHAR,
  ADD COLUMN district VARCHAR,
  ADD COLUMN category VARCHAR;`

Then copy the data from the original table:

 `UPDATE roads_noded AS new
   SET
     street = old.street,
     category = old.category,
     district = old.district,
   FROM roads AS old
  WHERE new.old_id = old.id;`


In order to determine the cost in Dijkstra's algorithm, two more columns are added, distance and time

`ALTER TABLE roads_noded ADD distance FLOAT8;`

`ALTER TABLE roads_noded ADD time FLOAT8;`

`UPDATE roads_noded SET distance = ST_Length(geom) / 1000;`

Some roads are not accessible or suitable for vehicles so their needs to be determined as -1

     `UPDATE roads_noded SET

         time = 

          CASE category

              WHEN "4" THEN -1

              WHEN "3" THEN distance / 35

              WHEN "2" THEN distance / 45

              WHEN "1" THEN distance / 55

            WHEN "0" THEN distance / 90

     END`

The distance for types of roads that are not suitable for vehicles are also set to -1

    `UPDATE roads_noded SET

        distance =

          CASE type
  
             WHEN '4' THEN -1

             ELSE distance

         END;`

The database is set for testing using Dijkstra's algorithm.

`SELECT * FROM pgr_dijktsra('SELECT id, source, target, time AS cost FROM roads_noded', source, target, false)`

The cost parameter can either be time or distance depending on the user's need.

Finally we need to add the _temporary_ database. Since the user input is coming asynchronously via AJAX, then first input needs to be stored somewhere until the second input is coming. Thus we stored the results in a database whose records are cleared after the results are done, with the _clearTempDb_ method in the PHH script

`CREATE TABLE temporary (x1 numeric, y1 numeric, x2 numeric, y2 numeric, user_d varchar);`

After placing the files in the appropriate folders and changing connection parameters in the files, you should be good to go!


