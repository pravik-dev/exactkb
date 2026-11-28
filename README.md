# ExactKB
### Photos and signatures, ready for size-limited forms

[Open ExactKB](https://exactkb.in) · [Report an issue](https://github.com/pravik-dev/exactkb/issues)

ExactKB is a lightweight browser tool that compresses photos and signatures toward a chosen file-size limit. It is designed for students filling out exam, university and registration forms.

Image processing happens on your device using the browser's Canvas API. There is no image-upload backend, account requirement or build step.

## Features

- Photo presets: **20, 30 and 50 KB**.
- Signature presets: **10 and 20 KB**.
- Custom targets from **5 to 5,000 KB**.
- File picker and drag-and-drop upload.
- Original image preview, dimensions and file size.
- JPEG quality adjustment followed by proportional resizing when needed.
- Before/after size comparison and a downloadable JPG.
- Responsive dark interface and email-based feedback.

## How to use

1. Open the site and select a JPG, PNG or WebP image your browser can decode.
2. Choose a preset or enter a custom target.
3. Select the compression button.
4. Check the resulting file size **and dimensions**, then download the JPG.

The target is an upper size limit, not a promise of an exact byte count. If compression cannot meet it within the algorithm's limits, the interface offers the closest result with a warning. Always check the destination form's separate pixel-dimension requirements.

## Run locally

Clone the repository:

```bash
git clone https://github.com/pravik-dev/exactkb.git
cd exactkb
```

Open `index.html` directly, or serve the folder with Python:

```bash
python -m http.server 8000
```

Visit [localhost:8000](http://localhost:8000). On systems where Python is named `python3`, use that command instead. No npm dependencies or API keys are required.

## How compression works

1. Decode the image and reduce its longest side to at most 4,000 pixels.
2. Draw onto a white canvas so transparent areas become white in JPEG output.
3. Search JPEG quality between 0.4 and 1.0 for a result under the target.
4. If quality adjustment is insufficient, reduce dimensions proportionally and retry, for up to eight rounds.
5. Stop further dimension reduction if it would make the shorter side smaller than 120 pixels.

The application treats 1 KB as 1,024 bytes. It does not pad output to reach an exact size.

## Repository guide

| File | Purpose |
| --- | --- |
| [index.html](index.html) | Interface, metadata and feedback form |
| [resize.js](resize.js) | Image loading, compression and download |
| [style.css](style.css) | Layout, responsive styles and theme |
| [robots.txt](robots.txt) | Crawler configuration |
| [sitemap.xml](sitemap.xml) | Sitemap |

## Customization

The compression constants are near the top of `resize.js`:

| Setting | Default | Purpose |
| --- | ---: | --- |
| `MIN_QUALITY` | 0.4 | JPEG quality floor before resizing |
| `MAX_SIDE` | 4000 | Maximum initial longest side |
| `MIN_SIDE` | 120 | Stops further shrinking below this shorter side |
| `SEARCH_STEPS` | 6 | Quality-search iterations |

Theme colors are CSS variables in `style.css`. If changing the site domain, update metadata, sitemap and crawler configuration.

## Deployment

Publish the repository root on a static host. No build command is needed.

For GitHub Pages, select `main` and the root folder in the repository's Pages settings. Vercel, Netlify and Cloudflare Pages can also serve these static files.

## Limitations and privacy

- Output is always JPG; transparency is flattened onto white.
- Input decoding depends on browser support. Convert unsupported formats such as HEIC/HEIF before use.
- Small size targets can reduce readability and dimensions.
- Compression does not upload your image. Submitting feedback opens your email application with the text you entered.

## Feedback

Open a [GitHub issue](https://github.com/pravik-dev/exactkb/issues) with your browser, input format, target size and observed problem. Do not attach personal identity documents.

Built by [Vikash Kumar](https://github.com/pravik-dev).
