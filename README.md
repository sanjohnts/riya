# Riya Lawrence V. L · Business Development Officer, e-Mithram

A one-page website for people who want to open an e-Mithram franchise
(Janasevana Kendram / digital service centre) in Kerala.

## What's here

| Path | What it is |
| --- | --- |
| `riya-bdo-single-file.html` | The finished website as **one file** (brochure included). Double-click to open, or send it to anyone. |
| `my-react-app/` | The source code (React + Vite). Edit the site here. |
| `my-react-app/src/content.js` | **All the text on the site.** Change wording, phone number, services and FAQs here. |
| `my-react-app/public/` | The franchise brochure PDF (with Riya's number) and its cover image. |

## Adding Riya's photo

The site shows Riya's initials until a photo is added:

1. Put the photo in `my-react-app/public/`, e.g. `riya.jpg` (a square-ish portrait works best).
2. In `my-react-app/src/content.js`, set `photo: '/riya.jpg'`.
3. Run `npm run build:single`.

## Editing and rebuilding

```bash
cd my-react-app
npm install            # first time only
npm run dev            # live preview at http://localhost:5173
npm run build:single   # regenerates ../riya-bdo-single-file.html
```

After changing anything, run `npm run build:single` so the single-file version
stays up to date, then commit both.

## Hosting

The site deploys to Vercel from the `sanjohnts/riya` GitHub repo, and builds
correctly with either Vercel **Root Directory** setting:

- Root Directory left blank: Vercel uses `vercel.json` at the top of the repo
  (as on the Aneesha and Sanjohn sites).
- Root Directory set to `my-react-app`: Vercel uses `my-react-app/vercel.json`
  (as on the Joycy site).

Every push to `main` redeploys the site.
