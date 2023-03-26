# Planning

## Features
- display user's position, movement speed and direction on a map
- display GNSS satellites' postion relative to the user

## Tech stack
- Implementation: Kotlin-based native Android application
- Architecture: MVVM  
<img src="https://developer.android.com/static/topic/libraries/architecture/images/mad-arch-overview.png" width="500"/><br>
- `LiveData`: UI state handling
- `OkHttp`: web traffic if needed

## Map SDK
SDK options I could use to display a map and markers

### Google Maps SDK for Android
- Documentation: https://developers.google.com/maps/documentation/android-sdk/map
- I'd probably use a `MapView` so I could display an overlay with the speed and directional data on the bottom or side of the screen.
- displaying a marker:
  - [adding marker to a map](https://developers.google.com/maps/documentation/android-sdk/map-with-marker)
  - [customise marker icon](https://developers.google.com/android/reference/com/google/android/gms/maps/model/MarkerOptions#icon(com.google.android.gms.maps.model.BitmapDescriptor))

### ArcGIS SDK for Kotlin (Beta)
- Documenatation: https://developers.arcgis.com/kotlin/
- displaying a marker:
  - [add point, line or polygon](https://developers.arcgis.com/kotlin/maps-2d/tutorials/add-a-point-line-and-polygon/)
  - [add graphics](https://developers.arcgis.com/kotlin/maps-2d/add-graphics-to-a-map-view/)

### osmDroid - OpenStreetMap
- Github Repository: https://github.com/osmdroid/osmdroid/wiki
- [How to use (Kotlin)](https://github.com/osmdroid/osmdroid/wiki/How-to-use-the-osmdroid-library-(Kotlin))
- Scarce information


# Final plan

## UI plan
<img src="https://user-images.githubusercontent.com/47602777/227794194-c5038eba-0e8b-4925-bd71-be204d132b8d.png" width=400 />

## Architectural design
![arch](https://user-images.githubusercontent.com/47602777/227794200-d101b18a-c096-4754-ab58-e3fa09e12aa9.png)

## Speed view
In this view I will use a `MapView` on which the current position of the phone will be visible. It will also display the speed and the direction of movement, but I am not sure whether I can show this on the map or put them on an overlaying view.

## Satellite view
I will query NMEA messages from the Android system's `LocationManager`. From these the GSV sentences can be used to determine the position of satellites in view.

### NMEA
A detailed description of NMEA messages can be found [here](https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_MessageOverview.html).

### GSV
A GSV message string identifies the number of SVs(space vehicle) in view, the PRN(satellite’s unique pseudorandom noise code) numbers, elevations, azimuths, and SNR values. Example GSV message strings are:
```
$GPGSV,8,1,25,21,44,141,47,15,14,049,44,6,31,255,46,3,25,280,44*75
$GPGSV,8,2,25,18,61,057,48,22,68,320,52,27,34,268,47,24,32,076,45*76
$GPGSV,8,3,25,14,51,214,49,19,23,308,46*7E
$GPGSV,8,4,25,51,44,183,49,46,41,169,43,48,36,220,45*47
$GLGSV,8,5,25,82,49,219,52,76,22,051,41,83,37,316,51,67,57,010,51*6C
$GLGSV,8,6,25,77,24,108,44,81,10,181,46,78,1,152,34,66,18,060,45*50
$GLGSV,8,7,25,68,37,284,50*5C
$GBGSV,8,8,25,111,35,221,47,112,4,179,39,114,48,290,48*11 
```
(Source: [https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_GSV.html](https://receiverhelp.trimble.com/alloy-gnss/en-us/NMEA-0183messages_GSV.html))


#### GSV message fields    
                                        
Field | Meaning
-- | --
4 | SV PRN number
5 | Elevation (altitude), in degrees, 90° maximum
6 | Azimuth, degrees from True North, 000° through 359°

<img src="https://user-images.githubusercontent.com/47602777/227794997-e21a10b1-e62c-46e5-9ffd-76f5afda4d23.png" width=350/><br>
(Source: [https://en.wikipedia.org/wiki/Azimuth](https://en.wikipedia.org/wiki/Azimuth))


### petr-s/android-nmea-parser
I found a library for parsing NMEA messages: https://github.com/petr-s/android-nmea-parser. I might use or fork this.
