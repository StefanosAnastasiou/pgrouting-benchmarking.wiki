Welcome to the pgrouting-benchmarking wiki!

All files should be stored in localhost server root located in **/var/www/html** in debian based Operating systems.

This approach assumes you are using your own data. Otherwise you can download [OpenStreet Map](https://mapzen.com/data/metro-extracts/) data or you can download them using the plugin in QGIS.

For the MapServer shortest path approach take the **routing_function.sql** file and run it in pgAdmin or you terminal (after having connected to the database). This will create a new function that takes as parameters x1, y1 (start point) and x2, y2 (endpoint).
Take the **routing_layer.map** file and place the code inside your mapfile. Change the WMS parameters according
to your area as well as the default_x1, default_y1, default_x2 and default_y2.
Then copy the **mapserver_rendering.html** file in your localhost and that's it!!

For the client side rendering approach make a new folder (name it whatever you want) and place it in **/var/www/html**.  Take **model.php**, **route.php** and **client-side_rendering.html** and place them in that folder. Open your browser and type **localhost/folderName/client-side_rendering.html**. Don't forget to change the connection parameters accordingly in the **model.php** file. 

