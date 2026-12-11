# thamlimpu-pilot01
Thalimpu website work.

## 3D product showcase

`showcase/index.html` is a single-file three.js page (no build step). It shows the five launch powders (chilli, turmeric, coriander, jeera, garam masala) as amber glass jars, SS 304 steel jars and paper refill pouches. Drag to turn, scroll to zoom, tap a pack to select it, open the hinged gasket lids, turn packs to read the back.

Preview in a Codespace: `npx serve .` (or `python3 -m http.server`) and open `/showcase/`. three.js loads from jsDelivr, pinned to 0.170.0.

## Website

`index.html` is the Thalimpu website: one file, no build step. It opens with a live 3D tadka (brass ladle over a diya, mustard seeds popping, chillies, turmeric and curry leaves turning round it) and has the 3D spice shelf built in (`#spices`), plus lab testing, the dabba, festival packs, restaurant enquiries and the story. three.js 0.170.0 loads from jsDelivr. Serve the repo (`npx serve .`) and open `/`. `website/` now redirects to the home page; `showcase/` still works on its own.

## Brand

`brand/` holds the refined logo as outlined SVGs (letters converted to paths, safe for print and the Class 30 device-mark filing): red and cream lockups, the mark on its own in red, cream-on-red and single colour. `brand/brand-sheet.html` shows them with small-size tests and the motto options.
