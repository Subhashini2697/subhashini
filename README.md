# Subhashini S — Personal Portfolio

A responsive personal portfolio website built with plain HTML, CSS, and vanilla JavaScript.

## Project files

All files are kept directly in the project root. There are no asset or image subfolders.

- `index.html` — portfolio page
- `style.css` — responsive styling
- `main.js` — mobile navigation interaction
- `profile-photo.webp` — supplied profile photo
- `resume.pdf` — supplied original resume PDF

## Run locally

Open `index.html` in a browser, or start a local static server from this directory:

```bash
python -m http.server 8000
```

Then visit <http://localhost:8000>.

## Resume

Both resume buttons link to `./resume.pdf`. The original supplied PDF is included in the project root.

## Deployment

For Vercel, import this project and keep the project root as the root directory. No build command or framework preset is required; serve the static files directly.
