# Favicon integration

Use `favicon.svg` in modern browsers and `favicon.ico` as fallback. The icon retains the original mark, including the small square. At 16 px that detail is subpixel and softer; use SVG or 32 px where supported. No geometry was altered.

```html
<link rel="icon" type="image/svg+xml" href="/favicon.svg">
<link rel="icon" sizes="any" href="/favicon.ico">
<link rel="apple-touch-icon" href="/apple-touch-icon.png">
```

The Apple icon uses the white symbol on solid raspberry for a reliable filled background.
