# Super Iconic — Interactive Adobe CS3 Mosaic Viewer

An interactive WebGL spring-physics viewer for Charis Tsevis's *Super Iconic* portrait of Steve Jobs composed of Adobe Creative Suite 3 icons.

**Live Viewer:** https://jnackgit.github.io/super-iconic/

## Features
- **Quadtree Mosaic Segmentation:** 3,893 individual Adobe CS3 icon tiles parsed across 4 quadtree scales (`64px`, `32px`, `16px`, and `8px` detail tiles), plus the artist's signature.
- **Conformal Spring-Lens Rollover:** Elastic radial magnification under the pointer with damped spring physics and subtle velocity wake.
- **Authentic Super-Resolved CS3 Icons:** 46 authentic Adobe CS3 icons fused directly from sub-pixel-shifted instances within `SUPER_ICONIC.jpg`, silhouette-masked to RGBA, and rendered with a 16-tap Catmull-Rom bicubic shader when blown up.
- **Full-Display Expansion:** Click any icon to burst surrounding tiles radially outward and smoothly zoom the icon full screen; click anywhere (or press `Esc`) to spring back into the portrait. Use `←` / `→` while expanded to step through unique icons, or press `G` to inspect the quadtree grid.
