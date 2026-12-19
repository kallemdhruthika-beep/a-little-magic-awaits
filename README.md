# A Little Magic Awaits

A React + TypeScript + Vite birthday-surprise experience with animated scenes, a 3D cake, hidden surprises, and optional creator-supplied photo and music.

## Requirements

- Node.js 22 or a compatible current Node.js release
- npm

## Install and run

```bash
npm install
npm run dev
```

## Check and build

```bash
npm run lint
npm run build
npm run preview
```

## Add your own media (optional)

Place these files in `public/assets/`:

- `madam-photo.jpg` — portrait displayed in the photo reveal.
- `birthday-song.mp3` — optional song for the photo reveal.
- `cake-song.mp3` — optional custom song for the cake scene.

If these optional audio files are not present, the app uses its built-in fallback music. You can also use the hidden Creator Setup panel: open the site with `?setup=1`, or tap the site title three times.

The bundled decorative images are in `src/assets/images/`.

## Notes

The current frontend does not require a Gemini API key. See `CHECK_REPORT.md` for the source and asset review notes and verification limitations.
