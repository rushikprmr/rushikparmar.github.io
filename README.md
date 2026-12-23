# BEFORE THE FRAME — Rushik Parmar

Single-page portfolio prototype. Open `index.html` locally or publish this folder with GitHub Pages.

## Media included
- 10 supplied MP4s are connected to their matching brand / entertainment project cards.
- 10 matching supplied thumbnails are connected.
- 5 AI project thumbnails are included. The uploaded ZIP did not contain their MP4 files, so those cards are image-only until the AI films are supplied.
- The Sports section uses a Wankhede Stadium panorama by G. Patkar, sourced from Wikimedia Commons under CC BY-SA 3.0. Source: https://commons.wikimedia.org/wiki/File:Wankhede_Panoramic_ICC_WCF.jpg

## Important hosting note
The 10 MP4s are included for local preview and proofing. GitHub Pages is static hosting, not a video streaming CDN. For a public launch, keep the website and its code on GitHub Pages and move the MP4 files to a dedicated video host / object storage with direct MP4 or HLS playback URLs. Then update each project's `data-video` path in `index.html` to the hosted media URL. This keeps playback embedded on the page and avoids sending visitors to YouTube or Vimeo portfolio pages.

## Project assets
- `assets/videos/` — MP4s supplied in `Rushi Videos.zip`
- `assets/thumbnails/` — supplied stills and AI project images
