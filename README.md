# ICASIS 2027 Website

Official website of **ICASIS 2027**, the International Conference on AI-powered Systems for Innovation and
Sustainability, hosted by BV Raju Institute of Technology, 30-31 March 2027. Live at **https://icasis.in**.

## Pages
- **Home**: conference overview, countdown, tracks, committee, dates and venue map
- **Speakers**: invited speakers
- **Registration**: attendee registration
- **Submit Paper**: paper submission information
- **Travel**: venue and travel details

## Tech
Plain HTML, CSS and JavaScript with no build step. The navigation is shared through `navbar.html`, each page
has its own stylesheet, and `responsive.css` handles tablet and mobile layouts. Hosted on Vercel and deployed
automatically from the `main` branch.

## Run locally
```bash
python -m http.server 8000
# open http://localhost:8000
```

## Performance work
The first version shipped about **11.4 MB** of images and took about 19 seconds to show its main content on a
throttled mobile connection. Optimizing the images and loading brought it to about **1 MB**.

| | Before | After |
|---|---|---|
| Page weight | 11.4 MB | 1.05 MB |
| Lighthouse performance | 55 | 73 |
| Lighthouse accessibility | 77 | 94 |
| Lighthouse SEO | 75 | 100 |
| Largest Contentful Paint | 19.4 s | 6.0 s |

Lighthouse, mobile profile with simulated throttling, measured on the live site on 22 Dec 2026.

What changed:
- Resized the heaviest photos and converted them to WebP (for example one banner went from 8.5 MB to 215 KB).
  The original files are kept in `images/`.
- Lazy-loaded images below the fold and the Google Maps embed.
- Added a meta description, canonical and Open Graph tags, image alt text, a title on the map embed, and
  accessible names on the carousel buttons.

The glass-blur and shadow effects were left as they are to keep the design unchanged, and they are the main
remaining cost in Lighthouse's throttled test.

## Author
Built by S. Hemanth Reddy.
