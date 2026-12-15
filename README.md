# Solar Odyssey

**[Play the game online](https://xiongmeng-ship-it.github.io/solar-odyssey/)**

A cinematic 3D solar-system exploration game. Depart Earth orbit, pilot your spacecraft, and scan all eight planets. All in-game text is English.

The new twin-engine spacecraft flies through a deeper star field with layered clouds, detailed planetary surfaces, and a brighter atmosphere around Earth. The follow camera pulls in near obstacles, and assisted cruise guides you over or under Saturn's rings.

## Play

Open the game link in a current desktop browser with WebGL enabled. Select **Launch Mission**, then press **F** to scan Earth. Pick another destination and press **C** for assisted cruise.

| Key | Action |
| --- | --- |
| W / S | Accelerate / brake |
| A / D | Turn left / right |
| Up / Down | Pitch |
| Shift | Boost |
| Tab | Next destination |
| C | Toggle cruise |
| F | Scan / view discovery |
| Escape | Pause |

Progress is saved in the current browser. No account or installation is required to play. Distances and planet sizes are adjusted for gameplay.

## Downloads

- [Offline game package](solar-odyssey-offline.zip): download the raw ZIP, extract it, and open **Solar Odyssey.html** in your browser. Includes a Chinese quick-start guide.
- [Complete source project](solar-odyssey-source.zip): includes editable TypeScript source, procedural textures, tests, build configuration, and the offline build script. Extract it, then run `npm install` and `npm run dev`.

## Hosting

This repository's `index.html` is the complete standalone production game. All scripts, styles, and procedural artwork are embedded. GitHub Pages serves it from the root of the `main` branch.

The source project supports `npm test`, `npm run build`, and `npm run build:offline`. To update this hosted edition, rebuild the offline HTML and replace `index.html`.

The game includes 12 behavioral tests covering flight, scan progress, save recovery, camera clearance, collision protection, and all 56 directed interplanetary cruise routes. No external image or model services are used.
