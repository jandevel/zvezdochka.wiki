**Clear table**

**Create tables**
```sql
CREATE TABLE pictures (
    id SERIAL PRIMARY KEY,
    file_path VARCHAR NOT NULL,
    event_id VARCHAR,
    is_favorite BOOLEAN DEFAULT FALSE,
    visible SMALLINT CHECK (visible IN (0, 1, 2)) NOT NULL,
    date_taken TIMESTAMP WITHOUT TIME ZONE,
    geom GEOMETRY(POINT, 4326)
);

CREATE TABLE events (
    id VARCHAR PRIMARY KEY,
    event_type SMALLINT CHECK (event_type IN (0, 1, 2)) NOT NULL,
    duration_type SMALLINT CHECK (duration_type IN (0, 1, 2)),
    name VARCHAR NOT NULL,
    start_date TIMESTAMP WITHOUT TIME ZONE,
    end_date TIMESTAMP WITHOUT TIME ZONE,
    distance FLOAT,
    commute_distance FLOAT,
    time_total TIME,
    time_motion TIME,
    avg_speed FLOAT,
    avg_motion_speed FLOAT,
    uphill FLOAT,
    downhill FLOAT,
    min_altitude SMALLINT,
    max_altitude SMALLINT,
    album_cover_pic_id INTEGER
);

CREATE TABLE gpx_tracks (
    id SERIAL PRIMARY KEY,
    file_path VARCHAR NOT NULL,
    event_id VARCHAR,
    gpx_data GEOMETRY(LINESTRING, 4326)
);
```

Get all GPX tracks in GEOJSON format
```sql
SELECT ST_AsGeoJSON(gpx_data) AS track FROM gpx_tracks;
```