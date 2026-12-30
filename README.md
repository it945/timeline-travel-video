# Timeline travel video

Turn your Google Maps Timeline into a vertical travel video, with a globe, your routes, the places you visited and a running kilometre count.

The app is one HTML file. There is nothing to install, and your Timeline file is never uploaded.

## How to use it

1. **Export your Timeline on your phone.**
   - Android: open the **Settings** app, then **Location > Location services > Timeline > Export Timeline data**.
   - iPhone: open **Google Maps**, tap your profile picture, then **Settings > Location & Privacy > Export Timeline data**.
   - If your menus look different, see [Google's help page](https://support.google.com/maps/answer/14169818).
2. **Copy the exported file to your computer.**
3. **Download the app.** Open [travel-video.html](travel-video.html) and click the download icon ("Download raw file").
4. **Open the downloaded file in Chrome** on a computer. You need to be online.
5. **Click "Choose file"** and pick your Timeline file.
6. **Choose the dates for your video.** Click a button, such as "All dates" or a year, or fill in "From" and "To" and click "Find trips". The app also suggests your home city. If the city is wrong, change it and click "Find trips" again.
7. **Check your trips.** Every trip in your dates is in the video, each with its own full scene. Untick the ones you don't want. You can also rename trips and correct their dates, stops and transport.
8. **Click "Play"** to watch the video, or **"Export"** to save it.

## Every trip in your dates

- The video gets as long as your trips need. If you choose a fixed length, all trips still get a scene, only faster. Lengths that are too short for that cannot be chosen.
- If a trip began before your dates or went on after them, the video shows the part within your dates.
- The page tells you about trips it leaves out, and you can add them with one click:
  - trips shorter than the minimum distance
  - trips to a place you visit often, which are hidden to protect your privacy

## Only what your Timeline recorded

The app adds no trips, routes or flights of its own.

- A **solid line** follows the points in your Timeline.
- A **dashed line** means that no route was recorded there. It counts the distance your Timeline gives or, if there is none, the direct distance.
- The icon shows the recorded transport: car, bus, motorcycle, bicycle, on foot, train, boat or plane. A round marker means that the transport was not recorded.
- If a flight seems to be missing, the table marks the trip. It stays a dashed line until you click "It was a flight".
- If your Timeline ends before you are home again, the trip ends at its last recorded place. If it starts while you are away, the trip starts at its first recorded place.
- You can add a leg by hand, but only where nothing was recorded. The table marks it as added by hand.

## Options

- **Title and End text:** the words at the start and the end of the video.
- **Length:** "Automatic" gives every trip the time it needs. You can also choose a fixed length from 15 seconds to 10 minutes.
- **Show dates in the video:** untick this to show only place names.
- **Minimum trip (km):** how far from your home city a trip has to go. It starts at 40 km.
- **Always show these places:** places near your home city and places you visit often only appear if you list them here.
- **Show the track only, without a name:** these places appear as a route, but are not named.

## Privacy

- Trips start and end at the centre of your home city, not at your address.
- Home, work and places you visit often are left out. Places you visit often only appear if you choose to show them. Home and work never do.
- **Watch the whole video before you share it.** The app only recognises places that Google marked as home or work, or that you visited often.
- Map images come from NASA, EOX and AWS, so those services can see which areas of the map you load. Code libraries and fonts come from jsDelivr.

## Good to know

- The video is 1080 x 1920 pixels at 30 frames per second. It is saved as an MP4 file without sound.
- Exporting is slow. On the test computer it took about ten minutes for each minute of video, and more on a slow internet connection. For a shorter video, choose fewer dates. Keep the tab open until it finishes.
- It was tested in Chrome on Windows. Other browsers may not be able to export.
- Older Google Takeout files work too: choose the monthly files from "Semantic Location History", several at once if you like. `Records.json` does not work. Older files have no time zone, so their dates follow the clock of your computer.

## Credits

- Imagery: NASA Blue Marble via NASA EOSDIS GIBS, and [Sentinel-2 cloudless](https://s2maps.eu) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016 & 2017), CC BY 4.0
- Elevation: Terrain Tiles by Mapzen/Tilezen on AWS, from SRTM and GMTED2010 (USGS), ETOPO1 (NOAA) and national datasets
- Town names: GeoNames, CC BY 4.0
- Built with MapLibre GL JS and Mediabunny
