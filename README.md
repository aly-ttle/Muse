# Muse: a Birthday Mini Web

A small, single-page birthday surprise. Everything lives in one file, `index.html`, with no frameworks and no build step.

## What's inside

- **Bouquet**: an animated pink lily bouquet drawn in glowing ASCII, with a replay button and sparkles.
- **Puzzle**: a sliding cake puzzle with a move counter, timer, hint and auto-solve. Solving it unlocks the final message.
- **Music Room**: a playable electric guitar (tap the frets or press A S D F G H), distortion toggle, chord strums, and a button for each artist.
- **Book of Poems**: a book with a cover and 10 original poems.
- **Final Message**: a letter that unlocks after the puzzle and types out slowly.

## Folder structure

```
Muse/
  index.html
  README.md
  music/
    Olivia Rodrigo - teenage dream (Official Lyric Video).mp3
    Billie Eilish - Halley’s Comet (Official Lyric Video).mp3
    Evanescence - Bring Me To Life (Official HD Music Video).mp3
```

The `music` folder is optional. Without it, each artist button plays its YouTube link instead.

## Run it on your computer

Double-clicking `index.html` works for everything except YouTube, which can show "Error 153" when a page is opened from a file. To test YouTube locally, start a small server in the project folder:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Change the music

Open `index.html` and find the `ARTISTS` list in the Music Room script. Each artist has four parts:

```js
['Name', 'YouTube link', 'Spotify artist ID', 'music/file-name.mp3']
```

- An mp3 in the `music` folder plays first.
- If the mp3 is missing, the YouTube link plays.
- If both are empty, the Spotify player shows.

File names must match exactly, including capital letters.

## Other things to edit

- **Poems**: the `POEMS` list in the script.
- **Final letter**: the `LETTER` text, and the `FROM` line for the sign-off.
- **Title and subtitle**: the `<h1>` and `.sub` text near the top of the page.

## Deploy

### Vercel

1. Push this folder to a GitHub repository.
2. On vercel.com, choose **Add New → Project** and import the repository.
3. Framework Preset: **Other**. Leave the build command and output directory empty.
4. Click **Deploy**. Vercel gives you a link to share.

### GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. After a minute, your page is live at `https://<username>.github.io/<repository>/`.

## Notes

- Keep the repository **private** (Vercel can deploy private repos) if the surprise should stay secret. Public repos and links can be found by others.
- Uploading mp3 files of songs you don't own to a **public** repository can break copyright rules. For a public repo, use the YouTube links and leave the `music` folder out.
- The Spotify and YouTube players need an internet connection.
