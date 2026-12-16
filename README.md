<p align="center"><img src="docs/img/hero.jpg" width="100%" alt="Eodiya: three iPhone screens showing friends on a campus map, the live list and a shared timetable"></p>

<p align="center">
  <a href="https://skaeh07-spec.github.io/eodiya/?demo"><img src="https://img.shields.io/badge/%E2%96%B6%20%20Try%20the%20demo-4B5BFF?style=for-the-badge" height="50" alt="Try the demo"></a>
  &nbsp;&nbsp;
  <a href="https://skaeh07-spec.github.io/eodiya/"><img src="https://img.shields.io/badge/Open%20the%20app-0E1328?style=for-the-badge" height="50" alt="Open the app"></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/JavaScript-no%20framework-F7DF1E?logo=javascript&logoColor=black" alt="JavaScript, no framework">
  <img src="https://img.shields.io/badge/PWA-offline%20%C2%B7%20installable-5A0FC8?logo=pwa&logoColor=white" alt="Installable PWA">
  <img src="https://img.shields.io/badge/Firebase-Auth%20%C2%B7%20Firestore-FFCA28?logo=firebase&logoColor=black" alt="Firebase Auth and Firestore">
  <img src="https://img.shields.io/badge/MapLibre%20GL-OpenFreeMap-396CB2?logo=maplibre&logoColor=white" alt="MapLibre GL with OpenFreeMap">
  <img src="https://img.shields.io/badge/Tesseract.js-on--device%20OCR-3C8DBC" alt="Tesseract.js on-device OCR">
  <img src="https://img.shields.io/badge/Cloudflare%20Workers-Web%20Push-F38020?logo=cloudflare&logoColor=white" alt="Cloudflare Workers for Web Push">
</p>

**어디야? Eodiya** ("where are you?") is a timetable-sharing web app for university friends. Everyone enters their own class schedule once, shares it with a link, and from then on the app answers the questions we kept texting each other: *Where are you right now? When does your class end? When are we all free for lunch?*

I built it alone for my friends at the University of Waterloo. It runs on our phones as an installed home-screen app, and it knows campus well enough to say "민준 is in **DC**" instead of showing raw coordinates.

> The interface is in Korean, because that's who uses it. Captions below are in English. The **[demo](https://skaeh07-spec.github.io/eodiya/?demo)** fills the app with four made-up friends on campus. It saves nothing and sends nothing.

<table>
  <tr>
    <td align="center" width="25%"><h2>1</h2>HTML file runs the app<br><sub>about 2,700 lines, no build step</sub></td>
    <td align="center" width="25%"><h2>0</h2>map or OCR API keys<br><sub>maps, OCR and building data are keyless</sub></td>
    <td align="center" width="25%"><h2>$0</h2>to run<br><sub>GitHub Pages and free tiers of Firebase and Cloudflare</sub></td>
    <td align="center" width="25%"><h2>6</h2>Firestore collections<br><sub>each one locked down by <a href="firestore.rules">security rules</a></sub></td>
  </tr>
</table>

## What it does

<table>
  <tr>
    <td width="44%" align="center"><img src="docs/img/now.jpg" width="320" alt="The Now tab: a map card with friends' pins and a list of who is in class and who is free"></td>
    <td>
      <p><b>Now.</b> One list answers "where is everyone?": who is in class and in which room until when, who is free and for how long, and what their next class is. Friends can also post a short status like 📚 "studying at the library" that expires on its own.</p>
      <p><b>Skip today.</b> Mark a class as skipped and friends see "not going 😴" instead of a room you're not in.</p>
      <p><b>Any time, not just now.</b> Pick a day and time to see where everyone will be, say, Thursday at 2:30.</p>
    </td>
  </tr>
</table>

## Live map, in campus language

<table>
  <tr>
    <td>
      <p>Location sharing is <b>off by default</b> and only runs while the app is open. When it's on, friends appear as pins on a vector map, and every position is translated into the building it's in: <b>DC</b>, <b>MC</b>, <b>E7</b>, or "near SLC" when you're just outside.</p>
      <p><b>"민준 is nearby"</b> alerts fire when a friend comes within 100, 250 or 500 m, with a phone notification and a buzz.</p>
      <p>Tap the map for a full-screen view with a chip for each friend showing building, how long ago and how far away.</p>
    </td>
    <td width="52%" align="center"><img src="docs/img/map.jpg" width="460" alt="Full-screen map with friends' pins and a popup saying which building a friend is in"></td>
  </tr>
</table>

## Timetables and free time

Every timetable lands on one shared grid, by day or by week, one colour per person. The **free time** tab finds the gaps when everyone you selected is free at once.

<p align="center"><img src="docs/img/timetable.jpg" width="100%" alt="Week grid with everyone's classes, the free-time tab, and the day view"></p>

## Getting a timetable in

Typing a schedule is the part nobody finishes, so there are four ways in:

- **Screenshot of Quest** (Waterloo's student portal). OCR runs **on the phone** with Tesseract.js, so the screenshot never leaves the device.
- **Pasted text** from Quest's list view, or any `CS 136 | MWF | 10:30AM-11:20AM | MC 2065` style text.
- **Calendar file** (`.ics`) import, and export back out to Apple or Google Calendar.
- **By hand**, with day, time, room and repeat rules (every week, every other week, or a date range).

## How it's built

```mermaid
flowchart TB
  subgraph APP["index.html · one file, no build step"]
    UI["Views · Now · Timetable · Free time · Friends · Me"] --> CORE["Schedule engine<br/>who's in class · free slots · skips · repeats"]
    UI --> IMP["Import<br/>Tesseract.js OCR · Quest text parser · .ics"]
    UI --> MAP["Map<br/>MapLibre GL · OpenFreeMap vector tiles"]
    MAP --> BLD["Building lookup<br/>OpenStreetMap outlines · point-in-polygon"]
    UI --> NEAR["Nearby alerts<br/>distance · hysteresis · cooldown"]
  end
  SW["Service worker<br/>offline · install · push"] --- APP
  APP -->|"share link"| FRIEND["Friend's phone"]
  APP <-->|"people · locs · inbox · users"| FS[("Cloud Firestore<br/>+ Firebase Auth")]
  APP -->|"status posted"| WK["Cloudflare Worker<br/>Web Push"]
  WK -->|"push"| SW
  BLD -.->|"once, cached 30 days"| OSM["Overpass API"]
```

### Sharing without accounts

There is no sign-up. The first time you share, the app signs in anonymously and claims a random 10-character code in Firestore. Your timetable is packed into a compact text format (days as a bitmask in base 36, times in 5-minute steps) and deflate-compressed with the browser's own `CompressionStream`, so a whole week fits in a link short enough for a chat message.

When a friend opens your link, both phones add each other: a request goes into your Firestore **inbox**, and your phone picks it up and adds them back. After that, each phone listens to its friends' documents with real-time snapshots.

Google sign-in is optional and only moves your friend list between devices. A **backup code** lets you take back ownership of your timetable from a new phone: it's checked against a secret that no client can read.

### Security rules

Everything a phone writes is checked on the server in [`firestore.rules`](firestore.rules):

- Only the owner of a code can change its timetable or location. Ownership moves to a new device only with the backup code.
- Documents can be read only by someone who already knows the code. Listing a collection is denied, so nobody can browse other people's timetables or locations.
- Every field is validated for type and size: names up to 30 characters, profile photos only as small base64 JPEG/PNG/WebP, latitude and longitude in range, server timestamps only.
- Recovery secrets can never be read back, only compared during a claim.

### Which building is this?

The app downloads building outlines for campus from OpenStreetMap through the Overpass API **once**, and caches them for 30 days. Short codes come from each building's OSM `ref` tag. When a building has no tag, they're matched from its full name, for example "William G. Davis Computer Research Centre" → **DC**. A position is tested against each outline with ray casting after a bounding-box check. If it's outside every outline, the distance to the nearest edge decides whether it shows "near DC" (within 40 m) or nothing at all.

```js
function inPoly(lat, lng, p) {           // ray casting: count edge crossings
  let inside = false;
  for (let i = 0, j = p.length - 1; i < p.length; j = i++) {
    const [yi, xi] = p[i], [yj, xj] = p[j];
    if ((yi > lat) !== (yj > lat) && lng < (xj - xi) * (lat - yi) / (yj - yi) + xi) inside = !inside;
  }
  return inside;
}
```

### Location that respects batteries and privacy

The phone uploads a position only when it has moved 25 m or more (at most every 15 s), plus a heartbeat every 2 minutes while standing still. Turning sharing off deletes the stored location right away, and positions older than 3 hours drop off the map. Nearby alerts use **hysteresis**: an alert fires when a friend comes inside the radius, but it can only fire again after they've gone back out past 1.5× the radius, and never more than once an hour per friend. That way someone standing right at the edge doesn't set off an alert every minute.

### Reading a Quest screenshot

Quest's weekly view is a grid of coloured blocks, which OCR reads badly as one image. So the app first finds the day columns itself: it measures, for every pixel column, how much of it is coloured (saturated) and splits the image where coverage drops. Each column is cropped, scaled up, turned to black and white, and read on its own. Common OCR mistakes like `O`→`0` or `l`→`1` inside times are fixed, then course codes, components (`LEC`, `TUT`, `LAB`…), times and rooms are pulled out with regular expressions, and identical classes on different days are merged into one.

### Push notifications

When a friend posts a status, the app asks a small Cloudflare Worker to notify their friends. The worker holds the VAPID keys and the push subscriptions, and before it sends anything it checks Firestore itself to see who is really friends with whom. The worker runs separately and isn't in this repository.

### Offline and install

A service worker caches the app shell and always tries the network first, so updates show up immediately but the app still opens on a plane. With the Web App Manifest it installs to the home screen in standalone mode, and it follows the system's light or dark mode.

## Screens

<details>
<summary><b>Light mode</b></summary>
<br>
<p align="center"><img src="docs/img/light.jpg" width="100%" alt="Week grid and free-time tab in light mode"></p>
</details>

## Project structure

| Path | Contents |
| --- | --- |
| [`index.html`](index.html) | The whole app: HTML, CSS and JavaScript in one file |
| [`sw.js`](sw.js) | Service worker: offline cache and push notifications |
| [`manifest.webmanifest`](manifest.webmanifest) | Install name, colours and icons |
| [`firestore.rules`](firestore.rules) | Firestore security rules |
| [`docs/img/`](docs/img) | Images for this README |

## Running it

Serve the folder with any static server:

```bash
python3 -m http.server 8000   # then open http://localhost:8000/?demo
```

Location, notifications and install need HTTPS or `localhost`. To use your own backend, put your Firebase project in `FB_CONFIG`, deploy `firestore.rules`, and set `PUSH_URL` to your own Web Push worker.

## License

© 2026 Dogeon Nam. All rights reserved. The source is public so you can read it. MapLibre GL (BSD-3-Clause), Tesseract.js (Apache-2.0) and Firebase keep their own licenses. Map data © OpenStreetMap contributors, tiles by OpenFreeMap.
