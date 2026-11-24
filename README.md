# Ishwor Adhikari — Terminal / Hacker Portfolio

Updated static portfolio using HTML, Tailwind CSS (CDN), and vanilla JavaScript.

## Preview locally
From this folder, run:

```bash
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy to Cloudflare Pages
1. Push this folder to a GitHub repository.
2. Connect the repository in Cloudflare Pages.
3. Leave the build command empty.
4. Set the build output directory to `/` (repository root).
5. Add your `.com.np` domain under **Custom domains** and follow Cloudflare's DNS instructions.

## Customize
- Main portrait: `assets/ishwor-profile.jpg`
- Additional photos: `assets/ishwor-yellow.jpg`, `assets/ishwor-monochrome.jpg`
- Project names, descriptions, and links: edit `index.html`.
- The project action buttons lead to the supplied APKPure pages or GitHub repository. Those pages let visitors inspect the project and find the available download; this site does not host APK files.
- The phone number was not added because the supplied phone field contained a YouTube URL rather than a phone number.
- Tailwind CDN and Google Fonts need an internet connection.

## Current focus shown on the site
- Finish the Nexora project.
- Focus on kernel development.
- Explore Nepal-focused multiplayer games.
