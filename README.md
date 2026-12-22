# Holographic Audio Visualizer

<p align="center"> <img width="1920" height="1080" alt="Screenshot_2026-12-23_02-51-43" src="https://github.com/user-attachments/assets/802edb1d-90e5-409a-9452-4eec47968e57" /> </p>

A browser based audio visualizer that turns music into a reactive 3D wireframe surface. It supports both built in demo tracks and locally uploaded audio files. Inspired from that one pokemon movie I watched as a kid :b it had like a holographic plane grid tht was used to map terrains using elevated height on certain points on the grid :D

[LIVE DEMO](https://adonutartist.github.io/Audio-Visualizer/)

## Tech Stack

- **HTML** Page structure and audio controls.
- **CSS** Layout and styling.
- **JavaScript** Audio analysis and visualizer logic.
- **Three.js** 3D scene, camera, geometry and rendering.
- **Web Audio API** Audio playback analysis through an AnalyserNode.

## How It Works

1. Audio is played through an HTML audio element.
2. The Web Audio API analyses the audio and provides frequency data.
3. The frequency data is mapped onto the grid, with different areas responding to different frequency values.
4. Sine waves are combined to create overlapping radial and directional ripples.
5. The grid vertices gradually interpolate towards their target heights to keep movement smooth.
6. Vertex colours are calculated from their height, blending between purple, cyan, blue and red.

## Main Formulas

**Radial distance**

Calculates how far each grid vertex is from the centre:

`r = sqrt(dx² + dz²) / sqrt(0.5)`

**Wave generation**

Combines radial and directional sine waves:

`wave = sin(r × 35 - time × 4) + 0.3 × sin(dx × 18 + dz × 13 - time × 2.5)`

**Height calculation**

`height = amplitude × wave × 3.5`

**Smooth interpolation**

`currentHeight += (targetHeight - currentHeight) × 0.065`

The interpolation prevents abrupt changes between frames.

## Features

- Real time audio reactive 3D wireframe.
- Built in demo tracks.
- Support for uploading local audio files.
- Smooth height and colour transitions.
- Mouse controlled horizontal rotation.
- Responsive rendering on window resize.

## Music Credits

- **Demo Track 1:** Original music composed by me.
- **Demo Track 2:** My own take on *Black Knife* by Toby Fox.
- **Demo Track 3:** Artist and original source not known. This track is not my creation. It is included as a demonstration because its varied frequencies, changing intensity and timing produce particularly noticeable differences in the visualizer aka best for showcasing my audio visualizer
