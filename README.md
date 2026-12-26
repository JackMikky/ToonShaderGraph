# ToonShaderGraph

A Unity URP Toon Shader demo built with Shader Graph (`Assets/ToonShader.shadergraph`).

## Requirements

- **Unity**: `2022.3.62f3` (URP `14.0.12`)
- **Required Package**: `com.unity.inputsystem` (Input System enabled in `ProjectSettings`)

## Project Structure

- `Assets/ToonShader.shadergraph` — Toon shader implemented in Shader Graph
- `Assets/Scenes/SampleScene.unity` — Main demo scene
- `Assets/Materials/` — Sample materials (`ToonHuman`, `ToonShader`, `ToonCube`, `Palen`)
- `Assets/Scripts/`
  - `FreeFlyCamera.cs` — Free-fly camera controller using `UnityEngine.InputSystem`
  - `LightFunction.cs` — Toggles light orientation between a fixed angle and following the main camera
  - `UI_Animator.cs` — Drives UI panel show/hide animations on pointer enter/exit
- `Assets/Animation/` — Character idle and UI panel animation controllers/clips

## Shader Technical Overview

`Assets/ToonShader.shadergraph` adapts the cel-shading pipeline from [Roystan's Unity Toon Shader](https://roystan.net/articles/toon-shader/) to URP Shader Graph:

1. **Directional Lighting & Cel-Shading**: Samples main directional light data via a `MainLightData` Custom Function node, computes the `N · L` dot product (`Normal Vector` · light direction), and passes it through `Smoothstep` to quantize lighting into crisp lit/shadow bands.
2. **Ambient Lighting**: Adds an `AmbientColor` term so shadowed surfaces retain controllable fill light instead of crushing to pure black.
3. **Specular Reflections**: Combines `View Direction`, surface normal, and light direction with `Power` (`Glossness`) and `Smoothstep` to produce hard-edged stylized specular highlights.
4. **Rim Lighting**: Uses `Fresnel Effect` (`View Direction` vs. `Normal Vector`) and `Smoothstep` to highlight mesh silhouettes against the background.
5. **Outline & Base Color**: Blends `BaseColor` with the shaded lighting terms and supports outline styling (`OutLineWidth`, `OulLineColor`).

## FreeFlyCamera Controls

- **Toggle Free Camera**: `ESC` (locks/unlocks cursor)
- **Move**: `W` / `A` / `S` / `D` or Arrow keys
- **Up / Down**: `Left Ctrl` / `C`
- **Look**: Mouse movement
- **Boost Speed**: Hold `Left Shift` (adjust boost speed with **Mouse Scroll Wheel**)

## Character Model

The character model is hosted on Google Drive:
[Charactor Model](https://drive.google.com/drive/folders/13N9MHVC4QH2NaS6MKWR1070YDpJc5lsD?usp=sharing)
