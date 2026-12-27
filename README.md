# Heaven Persephone: portfolio site (export)

Plain static site. No build step, no server code, no accounts.

    index.html       the whole site (page, styles, scripts and all copy)
    assets/          every image and video, as normal compressed files
    fonts/           Lora, Imperial Script, DM Sans, Chango, Montserrat (self-hosted)
    vendor/          three.min.js (3D library, self-hosted)

## Put it online
Upload the whole folder (keep the structure) to any static host:
Netlify (drag and drop the folder), Vercel, Cloudflare Pages, GitHub Pages, or normal web hosting.
Everything is referenced with relative paths, so it works in a sub-folder too.

## Preview on your computer
Open `index.html` in a browser, or for the most accurate result run a tiny local server in this folder:
`python3 -m http.server` then visit http://localhost:8000

## Things to fill in before launch (top of the script in index.html)
- `CONFIG.linkedin`: still empty, so the LinkedIn icon is inactive until you add your profile URL. Email and Instagram are already set.
- `TESTIMONIALS`: add new ones at the end of the list.
- `PROJECTS`: project names, descriptions, tags and case-study copy.
