- [Database queries](https://github.com/jandevel/zvezdochka/wiki/Database-Queries)
- [Loading GPX tracks](https://github.com/jandevel/zvezdochka/wiki/Database-Load-GPX)

# Tables
**events table**

Information about events.

Fields:
- id (VARCHAR PRIMARY KEY)
- event_type (SMALLINT)
    - 0: cycle tour
    - 1: travel tour
    - 2: year
- duration_type (SMALLINT)
    - 0: one-day
    - 1: multi-day
    - 2: long-haul
- name (VARCHAR)
- start_date (TIMESTAMP WITHOUT TIME ZONE)
- end_date (TIMESTAMP WITHOUT TIME ZONE, nullable for one-day tours)
- distance (FLOAT)
- commute_distance (FLOAT)
- time_total (TIME)
- time_motion (TIME)
- avg_speed (FLOAT)
- avg_motion_speed (FLOAT)
- downhill (FLOAT)
- uphill (FLOAT)
- min_altitude (SMALLINT)
- max_altitude (SMALLINT)
- altitude_range (VARCHAR)
- album_cover_pic_id (INT, foreign key referencing pictures)

**pictures table**

Information about all the pictures.

Fields:
- id (SERIAL PRIMARY KEY)
- file_path (VARCHAR, path to the image file or its URI on S3)
- event_id (VARCHAR, foreign key referencing the id in events)
- is_favorite (BOOLEAN)
- visible (SMALLINT)
    - 0: hidden
    - 1: visible for admin only
    - 2: visible in album
- date_taken (TIMESTAMP WITHOUT TIME ZONE)
- geom (GEOMETRY(POINT, 4326))

**gpx_tracks table**

Information about all the GPX tracks ant their spatial data.

Fields:
- id (SERIAL PRIMARY KEY)
- file_path (VARCHAR, path to the GPX file or its URI on S3)
- event_id (VARCHAR, foreign key referencing the id in events)
- gpx_data (GEOMETRY(LINESTRING, 4326))

**gpx_tracks_temp table**

Service table for loading GPX tracks using ogr2ogr.