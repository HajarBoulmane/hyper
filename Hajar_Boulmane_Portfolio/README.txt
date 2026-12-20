# Hajar Boulmane — Digital Portfolio

This is a static website. It is ready to deploy on Vercel or Netlify.

## 1. Add your three videos
Copy your MP4 recordings into the `assets` folder and use these exact filenames:

- `intro.mp4` — short introduction (also appears on the homepage)
- `profile.mp4` — CV, education, skills and experience
- `projects.mp4` — projects demonstration

The homepage intro player and Video 01 use the same `intro.mp4`.

## 2. Add your profile photo (optional but recommended)
1. Copy a portrait photo into `assets/` and name it `profile.jpg`.
2. Open `index.html`.
3. Find `<!-- Replace the HB circle... -->`.
4. Uncomment the `<img class="profile-photo"...>` line and remove or comment out `<div class="avatar"...>`.

Use a square or portrait photo. The page crops it into a circle.

## 3. Update your CV
Replace `assets/Hajar_Boulmane_CV.pdf` with your latest CV, keeping the same filename.

## 4. Preview locally
Open `index.html` in a browser. For a local development server, you can use VS Code Live Server.

## 5. Deploy to Vercel
- Go to https://vercel.com/
- Add New → Project
- Import this folder from a GitHub repository, or use Vercel's CLI.
- Framework Preset: Other
- Build Command: leave empty
- Output Directory: `.`
- Deploy

No build command or environment variables are required.

## 6. Deploy to Netlify
- Go to https://app.netlify.com/drop
- Drag and drop the whole `Hajar_Boulmane_Portfolio` folder (or upload the ZIP contents).
- Netlify will publish the static site.

## Important
The video players are already placed. They will show the poster until you add the corresponding MP4 files. Do not upload very large raw videos if possible; compress them to a web-friendly MP4 (H.264, 720p or 1080p).
