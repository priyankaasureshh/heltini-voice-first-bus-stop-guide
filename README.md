 
# Heltini (ಹೇಳ್ತೀನಿ) – "I'll tell you"

A voice-first guide for people riding BMTC city buses in Bangalore who don't know which stop to get down at. Scan a QR poster inside the bus, say where you are going, and Heltini tells you each stop, warns you two stops early and says **"Get down now!"**. No login, no app download, no backend.

**Live link:** https://priyankaasureshh.github.io/heltini-voice-first-bus-stop-guide/  ·
**Demo video:** _add your YouTube link here_

## Who it is for
Newcomers who can't read Kannada, riders too shy to ask the conductor, and older riders who know only old stop names. Works in English, Kannada and Hindi.

## What it does
- Bus number box (e.g. `500-D`) with the route and its stops; reverse direction; tap a stop to choose it
- Say your destination; Heltini repeats it back (Yes/No), then guides you stop by stop
- Fuzzy matching with old names and spellings (Majestic = Kempegowda Bus Station), Hindi speech converted to Latin letters before matching
- "Which one?" question when several stops fit; nearest stop on this bus when the place isn't a stop
- Alerts: 2 stops left, flashing full-screen "Get down now!" with vibration, missed-stop message
- Ask anytime: stops left, next stop, where am I, minutes left, repeat, "does this bus go to X?"
- Demo mode ("Simulate ride", the default) and GPS mode (checks the next 3 stops, auto-detects direction, keeps the screen on)
- Clear errors: no speech heard, mic blocked, offline, no Kannada/Hindi voice; typing and tapping always work
- "Rider insights": anonymous charts and a 👍/👎 accuracy score stored only in the browser

## Run it
No build step and **no secret keys**: it is one static file.
```bash
python -m http.server 8000      # then open http://localhost:8000 in Chrome
```
The microphone only works on `https://` pages or `localhost`, and not inside a preview frame.

## Put it online (free live link)
1. Create a public GitHub repo and upload `index.html`, `README.md` and the `data/` folder.
2. Repo **Settings → Pages → Deploy from a branch → main / (root)**.
3. Open the link GitHub shows, in Chrome on your phone, and allow the microphone.
A link ending in `#500-D` opens that bus (use one QR code per bus).

## Data and credits
Routes and stops come from the **unofficial** BMTC GTFS dataset [Vonter/bmtc-gtfs](https://github.com/Vonter/bmtc-gtfs), which is scraped from the Namma BMTC 2.0 app. Its author warns that the source has inaccurate data, so stop names, order and timings can be wrong. It is licensed under the ODC Open Database License (ODbL): keep this credit, and share any database derived from it under the same licence (`data/bmtc-data.json` is such a derivative).
The data is also embedded in `index.html` inside `<script id="stops">`; replace that block (same format as `data/bmtc-data.json`) to use other routes.

## Known limits
- Not yet tested on a real moving bus; GPS can drift in the city centre
- Voice input needs Chrome with internet (audio goes to the browser's speech service); Safari/iPhone support varies
- Voice stops when the phone locks, and Kannada/Hindi speech needs voices installed on the phone
- Kannada and Hindi sentences have not yet been reviewed by native speakers

## Privacy
No accounts and no server. Insights stay in your browser's localStorage. Google Fonts (Nunito) is loaded from Google.

## Licence
Code: MIT (see `LICENSE`). Data: ODbL as above.
=======

>>>>>>> 607aa9c55fee0eb571656606614ac192fbd812e6
