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
5. **Click "Choose file"** and pick your Timeline file. The app finds your trips and suggests your home city. If the city is wrong, change it and click "Find trips".
6. **Choose your trips.** Untick the ones you don't want. You can also rename trips, change their stops and add missing ones.
7. **Click "Play"** to watch the video, or **"Export"** to save it.

Want to try it first? Click "Android" next to "Try fake data". The traveller in it is invented.

## Options

- **Title, End text and Length:** the video can last from 15 seconds to 2 minutes.
- **Show dates in the video:** untick this to show only place names.
- **Full scene:** up to eight trips can have a longer scene of their own.
- **Minimum trip (km):** shorter trips are left out. It starts at 40 km.
- **Always show these places:** places near your home city and places you visit often only appear if you list them here.
- **Show the track only, without a name:** these places appear as a route, but are not named.

## Privacy

- Every trip starts and ends at the centre of your home city, not at your address.
- Home, work and places you visit often are left out.
- **Watch the whole video before you share it.** The app only recognises places that Google marked as home or work, or that you visited often.
- Map images come from NASA, EOX and AWS, so those services can see which areas of the map you load. Code libraries and fonts come from jsDelivr.

## Good to know

- The video is 1080 x 1920 pixels at 30 frames per second. It is saved as an MP4 file without sound.
- Exporting is slow. On the test computer, a 15-second video took about 3 minutes and a 2-minute video took 15 to 22 minutes. Keep the tab open until it finishes.
- It was tested in Chrome on Windows. Other browsers may not be able to export.
- If a flight seems to be missing from your Timeline, the app draws one and marks the trip so you can check it.
- Older Google Takeout files work too: choose the monthly files from "Semantic Location History", several at once if you like. `Records.json` does not work.

## Credits

- Imagery: NASA Blue Marble via NASA EOSDIS GIBS, and [Sentinel-2 cloudless](https://s2maps.eu) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016 & 2017), CC BY 4.0
- Elevation: Terrain Tiles by Mapzen/Tilezen on AWS, from SRTM and GMTED2010 (USGS), ETOPO1 (NOAA) and national datasets
- Town names: GeoNames, CC BY 4.0
- Built with MapLibre GL JS and Mediabunny
