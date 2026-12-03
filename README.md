# Bulk Image Optimizer

A static browser-based batch image editor designed for GitHub Pages.

## Features
- Batch import by file picker or drag and drop
- One-image live preview that updates while changing adjustments
- Brightness, contrast, saturation, hue rotation and blur
- Resize by percentage and optional maximum width/height
- Aspect-ratio preservation
- Convert to PNG, JPEG or WebP
- Output quality control
- Process selected images in a batch
- Individual downloads and ZIP export
- Presets: Reset, Vivid, Muted and Black & White
- Browser-local image processing; images are not uploaded

## Deploy
Upload `index.html` to a GitHub repository and enable GitHub Pages in Settings → Pages.

## Dependencies
Canvas APIs handle image editing. JSZip is loaded from cdnjs for ZIP downloads. No application backend is required.
