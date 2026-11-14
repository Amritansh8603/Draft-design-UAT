# Dealership 3D report builder: Vercel deploy

This is a static site: one file, `index.html`. It needs no server, no build step and no API key.
The 2D plan is read, the 3D model is built and the PDF is made inside the visitor's browser,
so the client's drawings never leave their computer.

## Deploy (about 5 minutes)

**Option A: Vercel website (no tools)**
1. Put this folder in a new GitHub repository.
2. In Vercel: Add New > Project > import the repository. Framework preset: Other. Leave build and output settings empty.
3. Deploy. Share the `.vercel.app` link.

**Option B: Vercel CLI**
1. `npm i -g vercel`
2. In this folder run `vercel` (first time, answer the prompts), then `vercel --prod`.

## Notes
- The page loads Three.js, jsPDF and JSTS from public CDNs (jsdelivr, cdnjs) and fonts from Google Fonts.
  The visitor needs internet access. To run fully offline, download those files into the folder and change the script tags.
- To use your own domain or a password, set that in the Vercel project settings.
- The Claude API is not needed: nothing here calls an AI model.
