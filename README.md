

## Deploy Guide (Vercel)

1. Unzip the project and `cd` into the folder.
2. Run `npm install`.
3. Create a `.env.local` file with your Firebase keys (see `.env.example`).
4. (Optional) If you want real Pexels images, run the `scripts/fetch_pexels.js` script locally with your PEXELS_KEY in `.env.local`.
5. `npm run build` then `npx vercel --prod` or connect the folder to Vercel and deploy.

Notes:
- Barcode scanning uses the browser `BarcodeDetector` API when available. For older browsers/devices include QuaggaJS (CDN) in `_document.js` or use a mobile device camera and manual barcode lookup.
- Sound files are placeholders in `/public/sounds/`. Replace them with real mp3 files (correct.mp3, wrong.mp3, applause.mp3, ding.mp3, sizzle.mp3, scan.mp3).

If you want, I can run through the Vercel deploy step-by-step with you — tell me when you're ready.
