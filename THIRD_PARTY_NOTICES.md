# Third-party notices

## electronicminer / gesture-Christmas_tree-3d_with_photo

Source: https://github.com/electronicminer/gesture-Christmas_tree-3d_with_photo
Copyright (c) 2025 Pan Wang. MIT license, full text: `electronicminer-MIT.txt`.
Modified portions: normalized hand-size gesture rules and dual tree/scatter target layout, rewritten in `src/gestures.js` and `src/scene.js`. Original UI, external visitor widgets, music and image assets are not redistributed.

## Three.js 0.181.2

https://github.com/mrdoob/three.js
MIT license: `three-MIT.txt`. Includes the Three.js addons used for controls, RoomEnvironment and postprocessing.

## MediaPipe Tasks Vision

Package: @mediapipe/tasks-vision 0.10.22-rc.20250304
https://github.com/google-ai-edge/mediapipe
Apache-2.0 license: `mediapipe-Apache-2.0.txt` (official repository license includes additional notices).
The WebAssembly files in public/wasm come from this exact installed package.
Hand Landmarker task bundle: https://storage.googleapis.com/mediapipe-models/hand_landmarker/hand_landmarker/float16/1/hand_landmarker.task
Official model documentation: https://developers.google.com/edge/mediapipe/solutions/vision/hand_landmarker
The model is bundled unchanged for browser-local inference; do not describe it as an AURUM-trained model.

## Build tools

Vite and transitive dependencies retain their package licenses in node_modules. package-lock.json pins the installed dependency graph. Production output preserves bundler legal comments.

## Original assets

Three small winter illustrations are drawn at runtime by this project's canvas code. No private photos or third-party music are bundled. Imported media remains the user's responsibility and stays in browser storage.

## HEIC support

Unmodified heic-to 1.6.7 (LGPL-3.0), separately replaceable module heic-to-1.6.7.js. License: heic-to-LGPL.txt and GPL-3.0.txt. Source and build scripts: https://registry.npmjs.org/heic-to/-/heic-to-1.6.7.tgz and https://github.com/hoppergee/heic-to . Includes libheif https://github.com/strukturag/libheif .
