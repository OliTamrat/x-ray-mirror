# Third-party notices

X-ray Mirror includes or uses the following work by others. Each remains the property of its authors and is used under the license named here.

## BodyParts3D anatomy models

- BodyParts3D, © The Database Center for Life Science (DBCLS), licensed under CC Attribution-Share Alike 2.1 Japan: https://creativecommons.org/licenses/by-sa/2.1/jp/deed.en
- Changes made here: the meshes were selected, simplified, rescaled and aligned to the tracking models, then packed into `src/mesh_data.js`, `src/body_data.js` and `index.html`. The parts used are listed in `src/parts_used.txt` and `src/body_parts_used.txt`.
- These derived meshes are shared under the same CC BY-SA 2.1 Japan license. The app shows this credit on screen.
- Source: https://lifesciencedb.jp/bp3d/

## three.js 0.160.0

- Copyright © 2010-2023 three.js authors.
- License: MIT, full text in [`vendor/three.LICENSE`](vendor/three.LICENSE).
- Location: `vendor/three.module.min.js`, unmodified.
- Source: https://threejs.org/

## MediaPipe Tasks Vision 0.10.14

- Copyright The MediaPipe Authors (Google LLC).
- License: Apache License 2.0, full text in [`vendor/tasks-vision/LICENSE`](vendor/tasks-vision/LICENSE).
- Location: `vendor/tasks-vision/`, unmodified copies of the published package files.
- Source: https://github.com/google-ai-edge/mediapipe

## Typefaces

- Bricolage Grotesque: Copyright 2022 The Bricolage Grotesque Project Authors.
- IBM Plex Sans and IBM Plex Mono: Copyright © 2017 IBM Corp., with Reserved Font Name "Plex".
- License: SIL Open Font License 1.1, full text in [`vendor/fonts/LICENSE.txt`](vendor/fonts/LICENSE.txt).
- Location: `vendor/fonts/`, unmodified Latin subsets from Fontsource.

## Tracking models (downloaded at runtime, not in this repository)

The MediaPipe model files are fetched from Google's MediaPipe model storage when the app first starts. They are not stored or redistributed here; their terms are set out on Google's MediaPipe model cards.

## Clinical rules in the Assess tab

The Ottawa Ankle Rules, the Ottawa Knee Rule and the two-level Wells score for DVT are published clinical decision rules. The Assess tab restates their criteria in plain language and credits its sources in `README.md`.
