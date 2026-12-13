# Image Compressor & Resizer

A free, open-source browser-based image compression and resizing tool developed by **Am Developer**.

**Website:** [Open Image Compressor](https://amdeveloper.site/projects/image-compressor.html)

## Features

- JPEG, PNG and WebP input; JPEG and WebP output.
- Adjustable quality from 10% to 100%.
- Custom maximum width and height, with proportional resizing (subject to whole-pixel rounding) and no upscaling.
- Original and compressed image previews.
- Original/output file sizes, percentage reduction and output dimensions.
- Download, reset, validation and stale-result protection.
- Responsive blue-and-white design, Am Developer branding and SEO metadata.
- Browser Canvas API; no external JavaScript libraries, backend or build step.

## Usage

1. Open `image-compressor.html` in a modern browser.
2. Select a supported local image.
3. Adjust quality, maximum dimensions and output format.
4. Click **Compress Image**, compare the previews and download the result.

## Limits and behavior

Input files must be non-empty, have a supported MIME type and be no larger than 30 MiB. Source dimensions are checked after decoding (40 megapixels maximum); the check cannot prevent all memory use during decoding. Output is capped at 16 megapixels and 8192 pixels per side. The default bounding box is 1600 × 1600 pixels and quality is 75%.

JPEG output uses white for transparent pixels; WebP can retain transparency where supported. Animated input is converted to a still frame. Canvas re-encoding may discard metadata and alter colors. Output size and encoder support depend on the browser. Compression is not guaranteed to reduce size; a negative reduction indicates a larger output.

## Privacy

Image data is processed locally and is not sent to a server by this tool. The original file is not overwritten. Object URLs are revoked when results are cleared. The brand logo is retrieved from Am Developer's website.

## Testing

With Node.js 18 or newer:

```bash
node --test tests/image.test.cjs
```

The tests extract the dimension, size-reduction and byte-formatting functions from the standalone HTML. Real image decoding, encoding and download functionality require browser integration testing.

## Deployment

Upload `image-compressor.html` to `public_html/projects/`. No common index page is required.

## License

MIT — see [LICENSE](LICENSE). Am Developer branding is not granted under the code license.
