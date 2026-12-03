# SlideSense

Automated microscopy, local image analysis and specialist review.

SlideSense is an independent medical technology R&D initiative in Bangladesh. The proposed platform combines prepared-slide handling, barcode identification, optical acquisition, on-device computer vision and offline-first records for specialist review.

The intended commercial model is institutional hardware sales with recurring software and support services. This repository website describes the project, not a validated medical device. Instrument imagery is concept artwork; clinical use requires engineering, clinical and regulatory validation.

## Team

- **Junaeed Ahmed** — Inventor, Project Leader, Lead Developer and Repository Owner
- **Md. Minhajul Islam Rifat** — Mobile & Desktop Application Developer
- **Mahi Ibne Alif Islam** — Data & Database System Developer
- **Mubtasim Mukit Leon** — Veterinary Advisor & Research Contributor

## Website

https://junaeed365.github.io/SlideSense/

Copy all files in this package to the existing repository root, keeping the existing LICENSE and any unrelated project files. GitHub Pages: Settings → Pages → Deploy from a branch → main / (root). No build or dependencies required. Preview locally with `python3 -m http.server 8000`.

## Configuration

Edit `config.js` to change the repository, portfolio, license and contact URLs, supply a YouTube video URL/ID, or add actual team photographs. Optional empty fields are supported. The website has static fallback links and remains readable if the configuration script is missing or invalid. Video is loaded only after clicking Play. For photos, use local relative paths or HTTPS URLs.

## Appearance and motion

The header offers Clinical Light, Graphite Black and Blue-Violet. Theme preferences are saved in the browser. The blurred photographic backdrop combines a continuous 16-second alternating camera drift, a slow moving light wash, and independent scroll-linked parallax. The full-width photographic section also responds to scrolling. All three themes have separately tuned contrast. Two dedicated SVG background layers (`assets/ambient-contours.svg` and `assets/ambient-wavefront.svg`) display moving optical interference contours and expanding optical wavefronts over the photographic backdrop. The background SVG geometry is embedded in the HTML to avoid external SVG loading issues; the two separate SVG source files can also be opened directly and animate on their own. The contour highlight travels along a vector path; both layers animate continuously and move independently with scroll. The header motion control pauses the SVG animations as well as the photographic animations. Reduced-motion preferences disable the movement. The workflow uses four selectable explanatory plates, not animated connectors. Motion can be paused or resumed using the header or workflow control, and the site respects reduced-motion preferences.

All assets are included locally. `assets/optical-field.svg` is a reusable explanatory drawing, not a mechanical blueprint or a real biological sample. Product imagery is concept artwork. The existing LICENSE is not included or modified.

## Updating from an older release

Replace `index.html`, `README.md`, `config.js` and the matching files inside `assets/`. Keep any unrelated project files and your existing LICENSE. `assets/process.svg` is obsolete and may be removed. If you have since added a video or team photos, copy those values into the new `config.js` before committing. Hard refresh after GitHub Pages deploys.
