# @opdicom/core

## 0.2.0

### Minor Changes

- b95e7f0: Multi-frame DICOM support and plain PNG/JPEG loading.

  - Multi-frame files (e.g. ultrasound / angiography cine loops) expand into one
    imageId per frame, so cine and scroll play the embedded frames.
  - Plain web images (PNG/JPEG/…) are wrapped into an RGB DICOM in the browser and
    rendered through the normal pipeline; `loadFiles` auto-detects DICOM vs image.
