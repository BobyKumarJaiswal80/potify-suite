# Potify Suite

Four zero-login music web apps built with plain HTML, CSS, JavaScript, and the Web Audio API. No backend, no accounts, and no external libraries — open any page and start playing.

**Live Site:** [potify-suite.netlify.app](https://potify-suite.netlify.app)

## What's Inside

- **Potify Player (`potify.html`)** — Dark-mode music player with live search, seek bar, volume control, local MP3 loader, built-in Web Audio synth demo tracks, and custom playlists saved in browser `localStorage`.
- **Lo-Fi Focus Mixer (`lofi.html`)** — Multi-layer ambient sound mixer (rain, soft wind, campfire, café hum, and lo-fi chords) generated live in the browser, with presets and a built-in Pomodoro timer.
- **Beat Maker & Mini Piano (`beats.html`)** — 16-step drum sequencer with BPM control plus a playable 1-octave keyboard (mouse or laptop keys `A–K` and `W, E, T, Y, U`).
- **Mood Discovery Board (`mood.html`)** — Mood and tempo filter cards with quick trivia, instant chord previews, and legal official Spotify or privacy-enhanced YouTube embeds.

## Tech Stack

- HTML5, CSS3, Vanilla JavaScript
- Web Audio API (live synth, ambient noise layers, drums, and piano)
- Browser `localStorage` (playlist persistence)
- Netlify (live hosting)

## Folder Structure

```text
potify-suite/
├── index.html      # Landing hub linking all 4 apps
├── potify.html     # Music player + playlists
├── lofi.html       # Ambient sound mixer + Pomodoro timer
├── beats.html      # Drum sequencer + mini piano
├── mood.html       # Mood cards + official embeds
└── songs/          # Royalty-free MP3 tracks
```

## Run Locally

1. Download this repository (or extract the folder) and open it in VS Code.
2. Install the **Live Server** extension by Ritwick Dey.
3. Right-click `index.html` and select **Open with Live Server**.

## Audio Credits

Sample MP3 tracks bundled in `songs/` are by **Kevin MacLeod** ([incompetech.com](https://incompetech.com/)), licensed under Creative Commons: By Attribution 4.0 (CC-BY 4.0):

- *The Britons* — Kevin MacLeod
- *Starting Out Waltz Vivace* — Kevin MacLeod
- *Mesmerizing Galaxy Loop* — Kevin MacLeod

## Author

Built by **Boby Kumar Jaiswal**.
