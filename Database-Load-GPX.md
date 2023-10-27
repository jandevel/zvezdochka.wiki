## Ogr2ogr tool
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
```
- Run the following command to delete the data from the "gpx_tracks_temp" table:
```sql
TRUNCATE gpx_tracks_temp;
```

## Other useful commands:
```bash
```

## References
[Installation](https://mothergeo-py.readthedocs.io/en/latest/development/how-to/gdal-ubuntu-pkg.html)
This approach installs 2021 year version of GDAL (use binary for getting the lates version)