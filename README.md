# Riya Lawrence V. L · Business Development Officer, e-Mithram

A one-page website for people who want to open an e-Mithram franchise
(Janasevana Kendram / digital service centre) in Kerala.

## What's here

| Path | What it is |
| --- | --- |
| `riya-bdo-single-file.html` | The finished website as **one file** (photo and brochure included). Double-click to open, or send it to anyone. |
| `my-react-app/` | The source code (React + Vite). Edit the site here. |
| `my-react-app/src/content.js` | **All the text on the site.** Change wording, phone number, services and FAQs here. |
| `my-react-app/public/` | Riya's photo, the franchise brochure PDF (with her number) and its cover image. |

## Changing Riya's photo

Replace `my-react-app/public/riya.jpg` with a square head-and-shoulders photo
(640 × 640 works well), then run `npm run build:single`.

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
