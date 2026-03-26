# @madzadev/audio-player

A lightweight, customizable React audio player component with playlist, tags filter, search, playback controls, and theming. Works in React and Next.js apps; includes a source-playground in `example/` and a published `dist` package.

![Audio Player Demo](https://i.imgur.com/qVX68ve.gif)

## ✅ Live demo

- https://audioplayer.madza.dev

## 🚀 Requirements

- Node.js 18+ (engines field requires >=18)
- React 18+
- Vite 5+ (for local dev `npm run dev`)

## 📦 Install

```bash
npm install @madzadev/audio-player
# or
yarn add @madzadev/audio-player
```

## 🧪 Quick usage

```jsx
import React from "react";
import Player from "@madzadev/audio-player";
import "@madzadev/audio-player/dist/index.css";

const tracks = [
  { url: "https://audioplayer.madza.dev/Madza-Chords_of_Life.mp3", title: "Madza - Chords of Life", tags: ["house"] },
  { url: "https://audioplayer.madza.dev/Madza-Late_Night_Drive.mp3", title: "Madza - Late Night Drive", tags: ["dnb"] },
  { url: "https://audioplayer.madza.dev/Madza-Persistence.mp3", title: "Madza - Persistence", tags: ["dubstep"] },
];

const App = () => <Player trackList={tracks} />;

export default App;
```

## ⚙️ Component props

- `trackList` (array, required)
  - `url`: string (required)
  - `title`: string (required)
  - `tags`: string[] (required)
- `includeTags` (boolean, default: `true`)
- `includeSearch` (boolean, default: `true`)
- `showPlaylist` (boolean, default: `true`)
- `sortTracks` (boolean, default: `true`)
- `autoPlayNextTrack` (boolean, default: `true`)
- `customColorScheme` (object, default: `{}`)

## 🎨 Custom color scheme

The player uses CSS variables defined in `src/index.css`. You can override them by passing `customColorScheme`:

```js
const colors = {
  tagsBackground: "#3e32e4",
  tagsText: "#ffffff",
  tagsBackgroundHoverActive: "#6e65f1",
  tagsTextHoverActive: "#ffffff",
  searchBackground: "#18191f",
  searchText: "#ffffff",
  searchPlaceHolder: "#575a77",
  playerBackground: "#18191f",
  titleColor: "#ffffff",
  timeColor: "#ffffff",
  progressSlider: "#3e32e4",
  progressUsed: "#ffffff",
  progressLeft: "#151616",
  bufferLoaded: "#1f212b",
  volumeSlider: "#3e32e4",
  volumeUsed: "#ffffff",
  volumeLeft: "#151616",
  playlistBackground: "#18191f",
  playlistText: "#575a77",
  playlistBackgroundHoverActive: "#18191f",
  playlistTextHoverActive: "#ffffff",
};

<Player trackList={tracks} customColorScheme={colors} />
```

## 🧠 Behavior notes

- `loop` toggles re-play of current track.
- `shuffle` randomizes next order through playlist.
- `filter` and query combine; only visible playlist items are used for `previous` / `next`.
- `progress` slider updates `currentTime`; seeks only into buffered ranges.
- `autoPlayNextTrack` controls if next starts automatically after track end.

## 🏗️ Local development

```bash
npm install
npm run dev
```

Open `http://localhost:5173`.

## 📦 Build and preview

```bash
npm run build
npm run preview
```

## 🧹 Lint

```bash
npm run lint
```

## 📄 Package info

- `main`: `./dist/audio-player.umd.cjs`
- `module`: `./dist/audio-player.js`
- `exports` includes `./dist/index.css` mapped to `./dist/style.css`

## 🧩 Example folder

Use `example/` as a practical React demo with the same player.

## 🛡️ License

MIT

---

Maintained by Madza (hi@madza.dev). GitHub: https://github.com/madzadev/audio-player

