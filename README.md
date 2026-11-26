# Aishani (Chikku) Birthday Website

A mobile-friendly, single-page birthday surprise made with plain HTML, CSS and JavaScript.

## Deploy to Vercel
1. Create a folder/repository containing `index.html` and `vercel.json`.
2. Push it to GitHub, or open Vercel and choose **Add New → Project** and import the repository.
3. Keep the Framework Preset as **Other**. No build command or output directory is needed.
4. Deploy. Vercel will give you a shareable URL.

You can also deploy with the Vercel CLI from this folder:
```bash
npx vercel
```

## Personalize before sharing
- Edit the birthday note and funny-stat cards in `index.html`.
- The photo tiles let you choose photos on the device viewing the page. Those selected photos are local to that browser session and are not uploaded. For photos to appear for everyone, replace the placeholder tiles with image files in the project and add `<img src="/photos/your-photo.jpg" alt="A memory">` inside each `.photo` tile.
- The music button plays an original little synthesized tune in the browser; it does not autoplay.
- Check the site on your phone after deploying and share the Vercel URL.

No dependencies or build step required.
Birthday surprise deployment trigger 🎂
