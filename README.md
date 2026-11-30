# RPBC Field Tailgate

Phone app for RPBC field H&S tailgate forms. Forms are saved on the phone and exported to OneDrive by hand.

## Files

| File | What it is |
| --- | --- |
| index.html | The whole app, including the 205 GeoMaster trial patches and 77 forests |
| sw.js | Makes the app work with no signal after the first visit |
| manifest.webmanifest | App name and icon for "Add to Home Screen" |
| icon-192.png, icon-512.png, apple-touch-icon.png | App icons |

## Put it on GitHub Pages

1. Sign in at github.com (or create a free account).
2. Click **+** (top right) > **New repository**. Name it `rpbc-field-tailgate`, choose **Public**, and click **Create repository**.
3. On the new repository page, click **uploading an existing file**. Drag in all the files from this folder (not the folder itself), then click **Commit changes**.
4. Go to **Settings > Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. Wait a minute or two, then refresh the Pages settings. The address appears at the top, for example `https://YOUR-USERNAME.github.io/rpbc-field-tailgate/`.

Note: on a free GitHub account the site is public. Anyone with the address can open it (it is not listed anywhere). Forms people fill in stay on their own phone and are never sent to GitHub.

## Install on an iPhone

1. Open the address in **Safari** (it must be Safari).
2. Tap **Share** > **Add to Home Screen** > **Add**.
3. Open it once from the Home Screen while you have signal. After that it works with no signal.
4. The first time you tap **Capture GPS**, allow location access.

## Pull data from GPS

In section 2, **Pull data from GPS** uses the phone's location (or the patch location if GPS isn't available) and needs signal. It shows:

- Weather warnings for the rest of today: strong gusts, gusts or wind over the 43 km/h drone limit (drone jobs), thunderstorms, heavy rain, snow, frost or ice, and heat. Data: Open-Meteo.
- UV, only when it is high (6 or more).
- Nearest hospital and medical centres with straight-line distance, phone (if listed) and Google Maps directions; a warning if the nearest hospital is more than 60 km away. Data: OpenStreetMap.
- Poor coverage, when the data is slow or fails to load.

It fills in the Weather and Nearest medical centre fields if they are empty. Only the location is sent to these free services.

## Saving forms to OneDrive

1. Make sure the OneDrive app is installed and signed in.
2. In the app, open **My forms**, tap a form, then tap **Save to Files / OneDrive**.
3. In the share sheet, choose **Save to Files** and pick your OneDrive folder (or choose **OneDrive** directly).
4. Save again after closing the day with the end-of-day review, so OneDrive has the final copy.

The top bar shows how many forms still need saving to OneDrive. Incident records must be kept for at least 5 years.

Forms stay on the phone until deleted. Keep the app on the Home Screen: iPhone can clear website data for sites opened only in Safari and not visited for a while.

## Updating the app

Upload the new `index.html` over the old one (repository > **Add file > Upload files**). Also open `sw.js`, change `rpbc-tailgate-v1` to `v2` (then `v3` and so on), and commit, so phones pick up the new version. Phones get the update the next time the app is opened with signal, then closed and reopened.
