# Portrait Matte

Frame a centered portrait crop in landscape footage using a black matte with a transparent opening. The browser tool works offline. It generates the matte on your device, with no upload, sign-in or external dependencies.

[Download the 1920 × 1080 guide](portrait-matte-1920x1080.png) · [Standalone matte builder (HTML)](index.html)

## Use the guide

Download the PNG. In Final Cut Pro for Mac, open the **View** pop-up menu at the upper-right of the viewer, then choose **Choose Custom Overlay > Add Custom Overlay** and select the PNG. Show or hide the overlay while framing your shot. The preview illustration appears only in the builder. For other frame sizes, open the HTML file in a browser, enter your landscape dimensions and download the PNG.

See [Apple’s guide to viewer overlays](https://support.apple.com/en-asia/guide/final-cut-pro/verded6d49d7/mac). The image’s alpha channel and geometry were checked independently. Native Final Cut Pro import remains untested.

For custom logo or caption regions, the [separate Screenshot Guide](https://github.com/haarp888/bold-mindset-design-samples/releases/tag/portrait-matte-v1) is available by email for CA$9 per editor.

## Pixel geometry

The provided PNG has square pixels. Each of its 1,080 rows contains 656 opaque black pixels, 608 fully transparent pixels and another 656 opaque black pixels. With the first column numbered 0, the clear area spans columns 656 through 1263 inclusive. There are no semi-transparent pixels.

At 1,080 pixels tall, an exact 9:16 opening would be 607.5 pixels wide. The default keeps the full height and uses the nearest integer width that permits equal whole-pixel mattes on both sides. That yields 608 × 1080, half a pixel wider than the ideal opening, centered exactly. For a mathematically exact ratio, choose **Exact 9:16** in the builder. On the same canvas it produces a 594 × 1056 opening, with 663 pixels on either side and 12 pixels above and below.

Original, AI-assisted tool and artwork by Bold Mindset. You may use the included and generated mattes in personal and commercial editing projects, including client work.
