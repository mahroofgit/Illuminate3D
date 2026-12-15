# Illuminate3D

A browser-based designer for 3D-printable lampshades and their fittings. Shape the shade, layer surface patterns, pick how it connects to the light, and export watertight STL files ready for the slicer.

**Live app:** https://mahroofgit.github.io/Illuminate3D/

## Features

- **Freeform shape** – drag a silhouette profile, set height, width, oval, wall thickness, polygon sides with corner rounding, and twist (linear / ease / wave). Profile smoothing for soft curves.
- **Surface patterns** (stackable) – vertical ribs, spiral ribs, horizontal rings, wavy rings, diamonds, bubbles, organic noise, deep hollow pleats that swell and sway, each with depth and sharpness, fading out near the connector.
- **Connectors**
  - *Socket ring* – clamps straight onto an E27, E14, B22, M10 nipple or custom holder (spokes or solid disc). *Scalloped spoke edges* rounds the openings so flat spokes flare into the hub and band.
    *Raise ring* lifts the hub up inside the shade, held by upright ribs (Spokes) or a 45° funnel (Solid disc), both support-free, so the socket is hidden from the side; the hub always reaches past the holder body Ø.
  - *Vase mode* (socket ring or no connection) – the shade exports as its plain outer form for the slicer's spiral vase mode; a separate *Vase adapter* (socket ring + collar + lip, printed normally) glues inside its bottom. With *Deep pleats* the adapter is a round ring and band that meet the folds' inner edges and reach out under them. The preview shows both parts together.
  - *Twist-lock* – bayonet collar on the shade with 45° chamfered lugs and an optional click detent; locks into a separate part:
    - **Table base** with an **enclosed LED puck** pocket, a **PCB LED puck** seat (push a bare LED board up edgewise through a slot, turn it flat; straight slot for a low base or a finger funnel), or a bulb-socket mount with a holder cavity.
    - **Socket adapter** for pendants.
  - Optional **bottom cover** (twist-lock with a wedge that locks it tight, or a snap-in bar), **puck riser** and a **diffuser** inside the shade over the puck (support-free cone, or flat with slicer supports; optional centre vent hole).
- **Shape › Base** – set the table base’s size and give it the shade’s cross-section and patterns (lined up with the locked shade) or its own sides and twist; the lock, cavity, cover and vents inside are never touched.
- **Lean** (Shape › Shade) – bend the shade over to one side like a nodding flower, its rim tilting with it; the bottom, twist lock and base are unchanged and it still prints upright.
- **Legs** (Shape › Base) – stand the base on 3–6 splayed legs that plug into angled sockets in its underside. The base still prints flat; each leg prints standing on its wide end, or the sockets take wooden dowels of the same Ø.
- **Shade skirt** – an outer shell carries the shade’s outline down over a neck on the base, so shade and base read as one form; it prints from the bed without supports.
- **Light-source presets** – one click applies a whole puck/slot/diffuser/cable/cover setup (built-in *3mm LED Puck*), and you can save your own.
- **Print checks** – overhangs above your limit shown in red, printer bed fit, puck/collar fit, bulb clearance; size and filament weight per part plus the assembled total.
- **Export** (app bar menu) – each part as its own STL, or **Print plate**: shade, base, cover and legs laid out together on your printer's bed, oriented for printing, in one STL.
- **Projects** – New / Open / Save / Save as (⌘S, ⌘O), undo / redo (⌘Z, ⇧⌘Z), with thumbnails, stored in the browser; export and import `.json` files to back up or move designs.
- Collapsible setting groups.
- Viewer with a solid section view (turnable around the axis), exploded view, lamp-on preview, and toggles to show or hide the shade, base and hardware.

## Printing tips

Print the shade connector-end down, supports off, 0.2 mm layers, 3 walls, 0% infill. Bases print upright. Start the twist-lock at 0.3 mm clearance (0.4 mm for PETG). Measure your holder and puck with calipers — the built-in sizes are typical values. Use LED bulbs only.

## Install as an app

Illuminate3D is a Progressive Web App: install it once and it gets its own icon and window, and works offline.

- **Mac – Safari** (macOS Sonoma or later): open the live app, then **File → Add to Dock**.
- **Mac – Chrome / Edge**: click the install icon at the right end of the address bar (or **⋮ → Cast, save and share → Install page as app**).
- **iPhone / iPad**: Safari → Share → **Add to Home Screen**.

The installed app checks for updates whenever you are online and opens from its offline cache otherwise.

## Running locally

The app is a single `index.html` with its libraries in `vendor/`, so it works offline. Browsers won't load modules from `file://`, so serve the folder:

```bash
python3 -m http.server 8000
```

then open http://localhost:8000.

## Built with

- [three.js](https://threejs.org) r180 – 3D preview (MIT)
- [Manifold](https://github.com/elalish/manifold) 3.5.1 – watertight CSG for the connectors and export (Apache-2.0)

Licenses for both are included in `vendor/`.
