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

## Questions
1. Recommended map SDK?
1. Is there a good way / API to get GNSS data?

GSV sentence 
NMEA