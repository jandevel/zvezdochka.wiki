## Ogr2ogr tool
[Installation](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/gdal-ubuntu-pkg.html)
This approach installs 2021 year version of GDAL (use binary for getting the lates version)

Arguments:<br>
1: waypoints (Point), <br>
2: routes (Line String), <br>
3: tracks (Multi Line String), <br>
4: route_points (Point), <br>
5: track_points (Point)<br>

### Useful commands:
```bash
# Parse GPX track to a table with all fields as points
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" "filename.gpx" -nln gpx_tracks_tmp -overwrite

# Argument "routes" gives an empty table"
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" "filename.gpx" -nln gpx_tracks_tmp -overwrite -sql "select * from routes"

# Parse GPX track to a table
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" "filename.gpx" -nln gpx_tracks_tmp -overwrite -sql "select * from track_points"

# Gives MULTISTRING
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" "filename.gpx" -nln gpx_tracks_tmp -overwrite -sql "select * from tracks"

# Gives MULTISTRING (add record in existing table)
ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" "filename.gpx" -nln gpx_tracks_tmp -append -sql "select * from tracks"
```

## Workflow
- Upload GPX file(s) to backen server
- Go to the directory with the GPX files
- Run the following command:
```bash
for file in *.gpx; do
    substring=${file:1:5} # get the substring with event id from the file name
    echo "Processing $file with substring $substring..."
    ogr2ogr -f "PostgreSQL" PG:"host=localhost port=5432 dbname=dbname user=user password=password" $file -nln gpx_tracks_temp -append -sql "SELECT *, '$file' as file_path, '$substring' as event_id FROM tracks"
done
```
- Run the following command to move the data from the "gpx_tracks_temp" table to the gpx_tracks table:
```sql
INSERT INTO gpx_tracks (file_path, event_id, gpx_data)
SELECT file_path, event_id, ST_GeometryN(_ogr_geometry_, 1)
FROM gpx_tracks_temp;
```sql
- Run the following command to delete the data from the "gpx_tracks_temp" table:
```sql
TRUNCATE gpx_tracks_temp;
```

## References
- [ogr2ogr page](https://gdal.org/programs/ogr2ogr.html) <br>
- [Documentation of the GDAL gpx driver](https://gdal.org/drivers/vector/gpx.html) <br>
- [Import .gpx data to PostGIS using ogr2ogr](https://gis.stackexchange.com/questions/380918/import-gpx-data-to-postgis-using-ogr2ogr) <br>