# Artwork 4 — Photometric 3D Model & Metric Depth Maps

**Live Interactive 3D Viewer (GitHub Pages):** https://jungle198935.github.io/artwork4-3d/

**3D Artwork Series:** [Artwork 3](https://jungle198935.github.io/artwork3-3d/) · [Artwork 4](https://jungle198935.github.io/artwork4-3d/) · [Artwork 5](https://jungle198935.github.io/artwork5-3d/)

Reconstructed from **6 aligned moving-light shots** using Photometric Stereo and Screened Poisson surface integration (`art3d`).

## Reconstruction Metrics
- **Physical Dimensions:** `153.6 × 219.7 mm` (`6.05" × 8.65"`)
- **Max Ink Relief:** `4.00 mm`
- **3D Mesh:** `24,804` vertices, `47,724` triangles (glTF 2.0 `.glb` in real physical meters)
- **Depth & Normal Maps:** `720 × 1030` PNG (`0` = `0.0 mm` paper plane, `255` = `4.00 mm` peak relief)

## Files
- [`index.html`](index.html) — Live GitHub Pages interactive WebGL 3D viewer & depth-map studio
- [`artwork4_metric.glb`](artwork4_metric.glb) — Metric glTF 2.0 3D model with PBR baseColor, normal, and metallicRoughness maps
- [`artwork4_3d.html`](artwork4_3d.html) — Self-contained offline WebGL 3D viewer
- [`artwork4_depth_map.png`](artwork4_depth_map.png) — Linear grayscale metric height/depth map (`720 × 1030`)
- [`artwork4_depth_colormap.png`](artwork4_depth_colormap.png) — Perceptual Inferno colorized elevation map (`720 × 1030`)
- [`artwork4_normal_map.png`](artwork4_normal_map.png) — Tangent-space RGB normal map (`720 × 1030`)
- [`artwork4_qc.jpg`](artwork4_qc.jpg) — 4-panel Photometric Stereo QC verification strip
