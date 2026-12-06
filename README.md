# Piyano

![Piyano logo](logos/piyano.png)

**Good songs. Long songs. Cool effects. Imitate songs.**

Piyano is a piano bot that writes and plays its own music, right in your browser.

| Mode | Slogan | What it does |
|---|---|---|
| ![](logos/piyano.png) **Piyano** | Good songs. | Writes a brand-new song every time you press Compose, then plays it. Pick a mood, a length and a speed, or describe the song you want. |
| ![](logos/piyano-xl.png) **Piyano XL** | Long songs. | Plays music for 5 minutes up to 2 hours, or forever. It keeps writing new parts while it plays, so it never repeats. |
| ![](logos/piyano-sfx.png) **Piyano SFX** | Cool effects. | Sound effects made only with piano keys: explosions, thunder, Westminster chimes, OH MY GOD!, HUH? and more. You can also type any sound. |
| ![](logos/piyano-imitator.png) **Piyano Imitator** | Imitate songs. | Give it a song file (MP3, WAV, M4A, MIDI…) and it tries its best to play it back on piano. |

## Features

- Every song is composed on the spot: chords, a catchy theme, a bridge, a finale and an ending.
- Falling-notes view on a full 88-key keyboard, and you can play along with your mouse or keyboard.
- Download any song as an **MP3**, or as a **MIDI** file to edit in a music app.
- A "How this works" page for every mode.
- No server and no sign-up. Song files given to the Imitator never leave your computer.

## Run it

Piyano is a single file: `index.html`. Open it in a web browser and it works.

### Put it online with GitHub Pages

1. Upload `index.html` (and the `logos` folder for the README) to your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Branch**, pick `main` and the `/ (root)` folder, then press **Save**.
4. After a minute your Piyano is live at `https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/`.

## Notes

- The piano sound is made with code (Web Audio), not recordings.
- MP3 downloads use the [lamejs](https://github.com/zhuker/lamejs) encoder, loaded from cdnjs when you press Download.
- The Imitator works best on solo piano or simple songs. Busy songs with drums and singing are hard, so try *Piano cover* for those.
