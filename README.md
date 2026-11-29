# helicopter.3D

# Helicopter 3D Model

An interactive 3D helicopter that runs in the browser, with labelled parts. It has a red and white livery, a four-blade main rotor, a tail rotor, landing skids and a glazed cockpit. The built-in model is made in code from basic shapes using three.js.

## Live demo

Add your GitHub Pages link here, for example `https://YOUR-USERNAME.github.io/helicopter-3d/`.

## Features

- Drag to orbit, and use the Zoom in and Zoom out buttons.
- Perspective, front, side, top and rear views.
- Part labels for the rotor blades, hub and mast, engine cowl, windshield, chin window, side windows, cabin, tail boom, vertical fin, lower fin, horizontal stabilizer, tail rotor, landing skids and skid cross tubes.
- Rotors can be switched on or off.
- STL export of the built-in model, which opens in Tinkercad, Blender or a slicer.
- Support for your own model: use the **Load .glb model** button, or place a file named `helicopter.glb` next to `index.html` and it loads automatically. Use **Built-in model** to switch back.

## How to run

Open `index.html` in a browser. The page loads three.js from a CDN, so an internet connection is needed.

To publish it, create a public GitHub repository, upload these files, then go to Settings, Pages, and deploy from the `main` branch at the root folder.

## Files

- `index.html` the whole project: page, model, labels and controls
- `README.md` this document
- `helicopter.glb` optional, your own model file

## How the built-in model is made

- The fuselage is a smooth lathe surface. The red roof and side swoosh are painted onto it with a generated texture.
- The tail boom, fins, stabilizer, rotors and skids are made from tubes, boxes and extruded shapes.
- Paint and glass use reflective materials with a generated sky for reflections.
- Part labels are projected from 3D points to the screen and spaced so they do not overlap.

## Limitations

- The built-in model is simplified. Details such as door seams, vents, cockpit interior and rotor linkages are not modelled.
- Part labels only fit the built-in model, so they switch off when a loaded model is shown.

## Ideas for next steps

- Add a flight mode with controls and physics.
- Add a cockpit interior and rotor linkages.
- Replace the built-in shapes with a sculpted model file.

## Built with

JavaScript and [three.js](https://threejs.org).
