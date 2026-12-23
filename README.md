# Ananda Siva S — Personal Portfolio

A responsive, accessible personal portfolio built with plain HTML, CSS and vanilla JavaScript. The visual direction takes inspiration from the supplied isometric-room portfolio: a calm periwinkle / blue-gray palette, workspace illustration, and clickable section markers.

## Project files

All project files are kept directly in this folder (no `images/`, `assets/`, or source subfolders):

- `index.html` — portfolio content and structure
- `style.css` — layout, responsive styling and isometric workspace illustration
- `main.js` — mobile navigation and interactive workspace markers
- `profile.webp` — supplied portrait photo
- `resume.pdf` — supplied resume PDF

## Run locally

Open `index.html` in a browser, or run a local server from this folder:

```bash
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Resume

The resume links use the relative path `./resume.pdf` and download the included PDF.

## Deployment

For Vercel, import this folder as a static site and set the project root to the folder containing `index.html`. No build command or output directory is required; serve the project root. Keep `resume.pdf` at the root so `/resume.pdf` is served as a PDF.

## Content

Portfolio facts are based on the supplied resume. The illustrated robot and workspace are decorative CSS artwork; they are not additional project claims.
