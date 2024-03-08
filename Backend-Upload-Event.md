## Pipeline
- Create event folder
- Write a new event to the database
    - Combine startDateTime
    - Combine endDateTime
    - Replace "" values with null
    - Write data to the events table
- Save images to the server and database
    - Add EXIF data to the images and sort them by timestamp
    - Create a new folder for the event
- Save GPX tracks to the server and database
    - Save files to the server (format describe and place)
        - Extract datetime from the file
    - Load GPX tracks to the database


Не надо сортировать изображения при загрузке и включать в имя файла:
- Возможно придется дозагрузить фото
- Сортировать можно при выводе на клиенте


{
  Make: "Google",
  Model: "Pixel 7",
  DateTimeOriginal: "2023:10:28 08:48:43",
  SubsecTimeOriginal: "742",
  PixelXDimension: 4080,
  PixelYDimension: 3072,
  GPSVersionID: "2.2.0.0",
  GPSLatitudeRef: "N",
  GPSLatitude: [
    {
      numerator: 43,
      denominator: 1,
    },
    {
      numerator: 50,
      denominator: 1,
    },
    {
      numerator: 5144,
      denominator: 100,
    },
  ],
  GPSLongitudeRef: "W",
  GPSLongitude: [
    {
      numerator: 79,
      denominator: 1,
    },
    {
      numerator: 2,
      denominator: 1,
    },
    {
      numerator: 2773,
      denominator: 100,
    },
  ],
  GPSAltitudeRef: 0,
  GPSAltitude: {
    numerator: 5610,
    denominator: 100,
  },
  GPSTimeStamp: [
    {
      numerator: 12,
      denominator: 1,
    },
    {
      numerator: 48,
      denominator: 1,
    },
    {
      numerator: 33,
      denominator: 1,
    },
  ],
  GPSDateStamp: "2023:10:28",
}


{
  DateTimeOriginal: "2023:10:28 08:48:43",
  SubsecTimeOriginal: "742",
  GPSTimeStamp: [
    {
      numerator: 12,
      denominator: 1,
    },
    {
      numerator: 48,
      denominator: 1,
    },
    {
      numerator: 33,
      denominator: 1,
    },
  ],
  GPSDateStamp: "2023:10:28",
}


- id
- event_id
- filename
- filename_original
- datetime_original_local
- datetime_gpx_utc
- datetime_adjusted_utc
- camera
- model
- x_dim
- y_dim
- is_favotite
- is_visible
- geom
- altitude