# FitnessNexus Viewer

A static page that opens [FitnessNexus](https://github.com/ehudsuryano) exercise packages and
exercise links in any browser, including on an iPhone, without the app.

**Live:** https://ehudsuryano.github.io/fitnessnexus-viewer/

## Nothing is uploaded

- **Packages (.zip):** the file you pick is read by this page inside your browser. The ZIP index is
  parsed in JavaScript, and each photo or video is a slice of your own file, so nothing is sent
  anywhere and large videos never have to be copied into memory.
- **Exercise links (`#t1.…`):** the exercise's text is inside the link's `#fragment`. Browsers
  never send the fragment to the server, so GitHub Pages never sees it.
- **Program links (`#d1.<Drive file id>`):** the app's "Send by Drive link" opens here as a page.
  The package is read through the Google Drive API, straight from the coach's Drive into the
  browser: first its index and text, then each photo or video when it is looked at. It is never
  cached, so the page always shows the version uploaded last.
- **Links to a package** (`?open=<url>`, GitHub/Dropbox/any host that allows cross-site reads):
  read the same way, only the ranges being looked at.

The Google API key in `app.js` is the one the JutsuNexus web app and viewer use. It is public by
design: Google accepts it only from `ehudsuryano.github.io` (and localhost for testing) and only for
the Drive API.

An open package is shown in Hebrew to a Hebrew browser (the `HE` table in `app.js`).
After changing `app.js` or `style.css`, raise the `?v=` in `index.html`.

## Files

| File | What it is |
| --- | --- |
| `index.html`, `style.css`, `app.js` | The viewer. No build step, no framework. |
| `pako_inflate.min.js` | [pako](https://github.com/nodeca/pako) 2.1.0 inflate (MIT/Zlib), for DEFLATE entries and exercise links. |

Forked from jutsunexus-viewer; packages and links are interchangeable with JutsuNexus.
The exercise-link format must stay identical to `src/utils/techniqueLink.ts` in the app:
JSON with short keys → raw DEFLATE → base64url, prefixed `t1.`.
